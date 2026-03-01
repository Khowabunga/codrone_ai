# 1. Drone Control Layer

The CoDrone EDU SDK (`codrone-edu`) communicates with the drone over Bluetooth Low Energy. Every SDK call is **synchronous and blocking** — a `drone.takeoff()` call doesn't return until the drone is airborne. Since the rest of our system is async (WebSocket, audio streams, sensor polling), we need a bridge.

## The Problem: Monkey-Patched asyncio.sleep

Importing `codrone_edu` has a side effect — it **monkey-patches `asyncio.sleep`** with its own version, which breaks WebSocket connections. The fix is a lazy import with immediate restoration:

```python
# Save the real asyncio.sleep BEFORE importing codrone_edu
_real_sleep = asyncio.sleep
from codrone_edu.drone import Drone as CoDroneClass
asyncio.sleep = _real_sleep  # Restore immediately
```

This must happen at runtime in `main()`, not at module level. If you import `codrone_edu` at the top of any file, your WebSocket connections to the Realtime API will silently fail.

## The Pattern: asyncio.to_thread()

Every blocking SDK call is wrapped in `asyncio.to_thread()`, which runs the synchronous function in a thread pool without blocking the event loop:

```python
class DroneController:
    def __init__(self, drone):
        self._drone = drone

    async def takeoff(self) -> dict:
        await asyncio.to_thread(self._drone.takeoff)
        return {"status": "ok", "message": "Takeoff complete"}

    async def move(self, direction: str, distance_cm: float, speed: float = 1.0) -> dict:
        method_name = self._MOVE_MAP[direction]  # "forward" → "move_forward"
        method = getattr(self._drone, method_name)
        await asyncio.to_thread(method, distance_cm, "cm", speed)
        return {"status": "ok", "message": f"Moved {direction} {distance_cm} cm"}
```

Every method returns a dict with `status` ("ok" or "error") and `message`. This standardized return format flows all the way up to the AI agent as JSON.

## Direction Mapping

The SDK uses method names like `move_forward()`, `move_backward()`. We map natural language directions:

```python
_MOVE_MAP = {
    "forward": "move_forward",
    "backward": "move_backward",
    "left": "move_left",
    "right": "move_right",
}
```

## 3D Movement and Unit Conversion

The SDK's `move_distance()` takes meters, but our API uses centimeters (more intuitive for indoor drones). The controller handles the conversion:

```python
async def move_3d(self, x_cm: float, y_cm: float, z_cm: float, speed: float = 1.0):
    await asyncio.to_thread(
        self._drone.move_distance,
        x_cm / 100, y_cm / 100, z_cm / 100,  # cm → meters
        speed,
    )
```

## Resilient Sensor Reading

Sensor reads are isolated — one failing sensor doesn't crash the entire status snapshot:

```python
async def _read_sensor(self, method_name: str, *args) -> Any:
    try:
        method = getattr(self._drone, method_name)
        value = await asyncio.to_thread(method, *args)
        return self._safe_val(value)  # Normalize enums to primitives
    except Exception:
        return None  # Graceful degradation

async def get_status(self) -> dict:
    battery = await self._read_sensor("get_battery")
    height = await self._read_sensor("get_height")
    # ... 15 more independent sensor reads
    return self._ok("Status retrieved", battery=battery, height_cm=height)  # + more fields
```

The `_safe_val()` helper converts SDK return values (which can be enums or custom objects) into JSON-safe primitives.

## Background Sensor Polling

`SensorPoller` runs a continuous background loop that reads all sensors and checks for alert conditions:

```python
class SensorPoller:
    def __init__(self, controller, warn_battery=30, obstacle_warn_cm=50):
        self.controller = controller
        self.last_state = {}  # Always-fresh state, read by tools

    async def run_loop(self, interval: float, alert_callback):
        while True:
            state = await self.poll_once()
            alerts = self.check_alerts(state)
            for alert in alerts:
                await alert_callback(alert)
            await asyncio.sleep(interval)  # Default: every 2 seconds
```

`last_state` is the key integration point — when any tool executes, it reads `sensor_poller.last_state` to get current telemetry for safety checks. Alerts fire for low battery (one-shot, resets when recovered) and obstacle proximity (continuous).

## MockDrone for Development

For development without hardware, `MockDrone` mirrors every SDK method with print statements and fake sensor values:

```python
class MockDrone:
    def takeoff(self):
        print("[MOCK] Takeoff")

    def get_battery(self):
        return 85  # Always healthy

    def get_front_range(self, unit="cm"):
        return 120  # No obstacles
    # ... every SDK method stubbed
```

Run with `python main.py --mock` to use it.

## CoDrone EDU SDK Methods Used

| Category | Methods |
|----------|---------|
| Connection | `pair()`, `close()` |
| Flight | `takeoff()`, `land()`, `emergency_stop()`, `hover(duration)` |
| Movement | `move_forward()`, `move_backward()`, `move_left()`, `move_right()`, `move_distance(x,y,z,speed)` |
| Rotation | `turn_left(degrees)`, `turn_right(degrees)` |
| Tricks | `flip(dir)`, `circle(speed, dir)`, `spiral(speed, sec, dir)`, `square(speed, sec, dir)` |
| LED/Buzzer | `set_drone_LED(r,g,b,brightness)`, `drone_LED_off()`, `drone_buzzer(hz, ms)` |
| Sensors | `get_battery()`, `get_height()`, `get_pos_x/y/z()`, `get_flight_state()`, `get_drone_temperature()`, `get_front_range()`, `get_bottom_range()`, `get_angle_x/y/z()`, `get_speed_x/y/z()`, `get_pressure()`, `get_trim_roll/pitch()` |

**Next: [Audio Pipeline →](02-audio-pipeline.md)**
