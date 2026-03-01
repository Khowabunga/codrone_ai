# 6. Putting It Together

This is where all the layers connect. `main.py` is the entry point that initializes every component, wires them together, and runs the event loop.

## Initialization Sequence

The boot order matters — components depend on each other:

```python
async def main():
    # 1. Environment
    load_dotenv()                              # Load OPENAI_API_KEY from .env
    config = load_config("config.yaml")        # YAML config with deep-merge defaults

    # 2. Drone (with monkey-patch fix)
    if use_mock:
        raw_drone = MockDrone()
    else:
        _real_sleep = asyncio.sleep
        from codrone_edu.drone import Drone     # This monkey-patches asyncio.sleep
        asyncio.sleep = _real_sleep             # Restore it immediately
        raw_drone = Drone()

    # 3. Control layer
    controller = DroneController(raw_drone)
    safety = SafetyCheck(config["safety"])
    mission_loader = MissionLoader("missions")
    command_queue = CommandQueue(controller, safety, mission_loader)
    sensor_poller = SensorPoller(controller, warn_battery=30, obstacle_warn_cm=50)

    # 4. Agent layer
    app_context = AppContext(command_queue, sensor_poller, mission_loader, logger)
    agent = create_jarvis_agent()               # RealtimeAgent with 20 tools

    # 5. Audio layer
    audio_input = AudioInput(sample_rate=24000)
    audio_output = AudioOutput(sample_rate=24000)

    # 6. Session (connects everything)
    session = RealtimeSession(config, app_context, agent, audio_input, audio_output, logger)

    # 7. Background tasks
    sensor_task = asyncio.create_task(
        sensor_poller.run_loop(config["sensor_poll_interval_seconds"], alert_callback)
    )

    # 8. Run
    await session.run()
```

## Configuration System

Configuration uses a three-level hierarchy:

1. **Built-in defaults** — hardcoded in `config_loader.py`, always present
2. **config.yaml** — overrides defaults via deep merge
3. **CLI flags** — `--mock` and `--web` in `main.py`

The deep-merge ensures missing keys fall back to defaults:

```python
def _deep_merge(base: dict, overrides: dict) -> dict:
    merged = copy.deepcopy(base)
    for key, value in overrides.items():
        if key in merged and isinstance(merged[key], dict) and isinstance(value, dict):
            merged[key] = _deep_merge(merged[key], value)
        else:
            merged[key] = copy.deepcopy(value)
    return merged
```

## Running the Application

```bash
# Development (no drone hardware needed)
python main.py --mock

# Real drone
python main.py

# Real drone + web dashboard on port 8080
python main.py --web

# Mock drone + web dashboard
python main.py --mock --web
```

Environment setup:
```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Create .env file
echo "OPENAI_API_KEY=sk-your-key-here" > .env
```

## Graceful Shutdown

Ctrl+C triggers a clean shutdown sequence:

```python
try:
    await session.run()
except KeyboardInterrupt:
    pass
finally:
    await session.stop()           # Signal session to stop
    sensor_task.cancel()           # Stop sensor polling
    if not use_mock:
        await controller.disconnect()  # Close BLE connection
    logger.close()                 # Flush and close log file
```

The outer `__main__` block catches a second Ctrl+C for force exit:

```python
if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        sys.exit(1)
```

## Event Logging

`SessionLogger` writes every significant event to a JSONL file:

```python
class SessionLogger:
    def __init__(self, log_dir="logs"):
        os.makedirs(log_dir, exist_ok=True)
        timestamp = datetime.now(timezone.utc).strftime("%Y%m%d_%H%M%S")
        self._path = os.path.join(log_dir, f"session_{timestamp}.jsonl")

    def log(self, event_type: str, data: dict | None = None):
        record = {"ts": datetime.now(timezone.utc).isoformat(), "type": event_type}
        if data is not None:
            record["data"] = data
        self._file.write(json.dumps(record) + "\n")
        self._file.flush()  # Immediate flush for real-time monitoring
```

Event types logged: `session_started`, `session_ended`, `voice_input`, `voice_output`, `tool_start`, `tool_end`, `system_alert`, `audio_interrupted`, `api_error`, `guardrail_tripped`.

## Web Dashboard (Optional)

The `--web` flag starts a FastAPI server with three WebSocket channels:

- `/ws/telemetry` — sensor data streamed every second
- `/ws/events` — tool calls, transcripts, alerts
- `/ws/audio` — agent voice output for remote listening

The dashboard is wired by monkey-patching the session's `_handle_event()` to broadcast events:

```python
_orig_handle_event = session._handle_event

async def _patched_handle_event(event):
    await _orig_handle_event(event)       # Original handling
    if event.type == "tool_start":
        await broadcast_event({"type": "tool_start", "tool": event.tool.name})
    elif event.type == "audio":
        await broadcast_audio(event.audio.data)
```

## What You've Built

At this point, you have a fully functional voice-controlled drone system:

1. **Speak** a command into the microphone
2. The **Realtime API** transcribes, understands, and decides which tools to call
3. The **Agents SDK** executes your Python tool functions automatically
4. **Safety checks** validate the command against battery, distance, and speed limits
5. The **DroneController** sends the command to the CoDrone EDU over Bluetooth
6. The **Realtime API** generates a natural language response with personality
7. The **audio pipeline** plays it through the speaker with seamless streaming
8. The **sensor poller** continuously monitors the drone and alerts on low battery or obstacles

All of this happens in real-time, with sub-second latency from voice command to drone movement.
