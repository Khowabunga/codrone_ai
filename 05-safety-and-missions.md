# 5. Safety & Missions

Voice-controlled hardware needs guardrails. An AI might hallucinate a command that sends the drone into a wall at full speed. The safety middleware validates every command against current telemetry before it reaches the drone.

## Command Queue: Serialized Execution

All commands flow through `CommandQueue`, which serializes drone access with an `asyncio.Lock` and runs safety checks before dispatch:

```python
class CommandQueue:
    def __init__(self, controller, safety, mission_loader=None):
        self.controller = controller
        self.safety = safety
        self._lock = asyncio.Lock()

    async def execute(self, command: str, args: dict, drone_state: dict) -> dict:
        # 1. Safety check
        result = self.safety.check_command(command, args, drone_state)
        if result.blocked:
            return {"status": "blocked", "reason": result.reason}
        if result.requires_confirmation:
            return {"status": "requires_confirmation", "reason": result.reason}

        # 2. Serialize and dispatch
        async with self._lock:
            dispatch_result = await self._dispatch(command, args)
        return dispatch_result
```

The lock ensures only one command executes at a time — critical since the drone can't process simultaneous flight commands.

## SafetyCheck: Pre-Flight Rules

The safety layer uses a rule-based system:

```python
ALWAYS_ALLOWED = {"emergency_stop", "land", "get_status", "get_distance",
                  "get_temperature", "led_off"}
FLIGHT_COMMANDS = {"takeoff", "move", "move_3d", "rotate", "flip", "hover",
                   "circle", "spiral", "square"}

class SafetyCheck:
    def check_command(self, command, args, drone_state) -> SafetyResult:
        # Rule 1: Safety commands always pass
        if command in ALWAYS_ALLOWED:
            return SafetyResult.ok()

        battery = drone_state.get("battery", 0)

        # Rule 2: Flight needs minimum battery (default: 15%)
        if command in FLIGHT_COMMANDS:
            if battery < self._cfg["min_battery_flight"]:
                return SafetyResult.block(f"Battery too low ({battery}%)")

        # Rule 3: Flips need 50% battery AND confirmation
        if command == "flip":
            if battery < self._cfg["min_battery_flip"]:
                return SafetyResult.block(f"Battery too low for flip ({battery}%)")
            return SafetyResult.confirm(f"Flip at {battery}% battery -- confirm?")

        # Rule 4: Distance and speed caps
        if command in ("move", "move_3d"):
            if args.get("distance_cm", 0) > self._cfg["max_move_distance_cm"]:
                return SafetyResult.block("Distance too large")
            if args.get("speed", 0) > self._cfg["max_speed_ms"]:
                return SafetyResult.block("Speed too high")

        return SafetyResult.ok()
```

`SafetyResult` is a frozen dataclass with three factory methods: `ok()`, `confirm(reason)`, and `block(reason)`. The three-state design lets the AI explain to the user why a command was blocked or ask for confirmation.

## Safety Configuration

All thresholds are configurable in `config.yaml`:

```yaml
safety:
  min_battery_flight: 15    # Minimum % for any flight command
  min_battery_flip: 50      # Minimum % for acrobatics
  warn_battery: 30          # Alert threshold (sensor poller)
  max_height_cm: 150        # Altitude ceiling
  min_height_cm: 20         # Minimum safe height
  max_move_distance_cm: 300 # Max single movement (3 meters)
  max_speed_ms: 1.5         # Max speed in m/s
  obstacle_warn_cm: 50      # Front obstacle alert distance
```

## YAML Mission System

Missions are reusable flight sequences defined in YAML:

```yaml
# missions/room_orbit.yaml
name: Room Orbit
description: Orbits the center of the room in a circular path
steps:
  - action: takeoff
  - action: hover
    duration: 2
  - action: circle
    speed: 50
    direction: left
  - action: hover
    duration: 1
  - action: land
```

`MissionLoader` discovers all YAML files in the `missions/` directory and parses them:

```python
class MissionLoader:
    def __init__(self, missions_dir="missions"):
        self.missions_dir = Path(missions_dir)

    def list_missions(self) -> list[dict]:
        return [{"name": m["name"], "description": m.get("description", "")}
                for m in self._load_all()]

    def get_mission(self, name, overrides=None) -> Mission | None:
        # Find by name, apply parameter overrides, return Mission dataclass
        ...
```

The `Mission` dataclass holds `name`, `description`, `steps` (list of dicts), and `params` (extra YAML keys available for override).

## Mission Execution

Missions execute step-by-step through the same `CommandQueue.execute()` path, which means every step gets safety-checked:

```python
async def execute_mission(self, name, overrides, drone_state):
    mission = self.mission_loader.get_mission(name, overrides)
    for step in mission.steps:
        if self._mission_abort:
            return {"status": "aborted", "mission": name}
        action = step.pop("action")
        result = await self.execute(action, step, drone_state)
        if result["status"] != "success":
            return {"status": "aborted", "mission": name}
    return {"status": "completed", "mission": name}
```

Missions can be aborted mid-flight by calling `abort_mission()`, which sets a flag checked before each step.

**Next: [Putting It Together →](06-putting-it-together.md)**
