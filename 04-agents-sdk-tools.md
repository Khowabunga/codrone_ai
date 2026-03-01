# 4. Agents SDK Tools

The OpenAI Agents SDK provides the `@function_tool` decorator that turns Python functions into tools the Realtime API agent can call. When the agent decides a tool is needed (based on the conversation), the SDK automatically invokes your function and sends the result back to the API.

## AppContext: Shared Runtime State

All tools need access to the same runtime dependencies — the command queue, sensor poller, mission loader, and logger. These are bundled into a dataclass:

```python
from dataclasses import dataclass
from agents import RunContextWrapper, function_tool
from agents.realtime import RealtimeAgent

@dataclass
class AppContext:
    command_queue: CommandQueue
    sensor_poller: SensorPoller
    mission_loader: MissionLoader
    logger: SessionLogger
```

This `AppContext` is passed to `RealtimeRunner.run(context=app_context)` and becomes available in every tool function via `ctx.context`.

## The @function_tool Pattern

Each tool is an async function decorated with `@function_tool`. The first parameter must be `ctx: RunContextWrapper[AppContext]`:

```python
@function_tool
async def takeoff(ctx: RunContextWrapper[AppContext]) -> str:
    """Launch the drone into the air from a grounded state."""
    return await _exec(ctx, "takeoff", {})
```

The docstring becomes the tool description that the AI sees. The return type must be `str` — we return JSON-serialized dicts.

## The _exec() Dispatch Helper

Every tool that controls the drone goes through the same pattern: read current sensor state → run through the command queue (which does safety checks) → return the result as JSON:

```python
async def _exec(ctx: RunContextWrapper[AppContext], command: str, args: dict) -> str:
    drone_state = ctx.context.sensor_poller.last_state
    result = await ctx.context.command_queue.execute(command, args, drone_state)
    return json.dumps(result)
```

This single helper is shared by 17 of the 20 tools. The exceptions are `list_missions` (reads directly from the loader), `execute_mission` (uses a different queue method), and `abort_mission` (sets a flag).

## Tool with Parameters

The Agents SDK infers parameter schemas from type annotations:

```python
@function_tool
async def move(
    ctx: RunContextWrapper[AppContext],
    direction: str,           # "forward", "backward", "left", "right"
    distance_cm: float,       # Distance in centimeters
    speed: float = 1.0,       # Default speed
) -> str:
    """Move the drone in a cardinal direction (forward/backward/left/right).
    Convert feet to centimeters (1 ft = 30.48 cm) before calling.
    """
    return await _exec(
        ctx, "move", {"direction": direction, "distance_cm": distance_cm, "speed": speed}
    )
```

The docstring tip about unit conversion is important — it tells the AI to convert "move forward 2 feet" to `distance_cm=60.96` before calling.

## All 20 Tools

| Category | Tools | Description |
|----------|-------|-------------|
| **Flight Control** | `takeoff`, `land`, `emergency_stop`, `hover` | Basic flight operations |
| **Movement** | `move`, `move_3d`, `rotate` | Directional movement and rotation |
| **Sequences** | `flip`, `circle`, `spiral`, `square` | Pre-programmed flight patterns |
| **LED & Effects** | `set_led`, `led_off`, `play_sound` | Visual and audio feedback |
| **Sensors** | `get_status`, `get_distance`, `get_temperature` | Telemetry and diagnostics |
| **Missions** | `list_missions`, `execute_mission`, `abort_mission` | YAML mission management |

## Creating the Agent

All tools are collected into a list and passed to `RealtimeAgent`:

```python
ALL_TOOLS = [
    takeoff, land, emergency_stop, hover,
    move, move_3d, rotate,
    flip, circle, spiral, square,
    set_led, led_off, play_sound,
    get_status, get_distance, get_temperature,
    list_missions, execute_mission, abort_mission,
]

def create_jarvis_agent() -> RealtimeAgent:
    return RealtimeAgent(
        name="TARS",
        instructions=SYSTEM_PROMPT,
        tools=ALL_TOOLS,
    )
```

## System Prompt Design

The system prompt is critical for voice UX. Key design choices:

**Personality over politeness:** The prompt explicitly forbids assistant-like phrases ("sure", "absolutely", "let me help") and establishes a TARS-from-Interstellar personality. This makes the voice interaction feel natural rather than robotic.

**Three-beat response pattern:**
1. **Instant acknowledgment** — spoken before tool execution ("On it, powering up.")
2. **Tool execution** — happens silently
3. **Completion confirmation** — spoken after ("And we're airborne. Try not to crash me into anything.")

This pattern is essential for voice UX — without the instant acknowledgment, there's an awkward silence while the drone executes the command.

**Compound commands:** The prompt instructs the agent to execute multi-step commands in sequence. "Take off, move forward 2 feet, rotate 90 degrees" becomes three sequential tool calls.

**Unit conversion:** The prompt tells the agent to convert imperial to metric (1 ft = 30.48 cm) before calling movement tools. The tool docstrings reinforce this.

**Safety behavior:** Emergency words ("stop", "halt", "emergency") trigger `emergency_stop` immediately. Low battery triggers an auto-land with personality.

**Next: [Safety & Missions →](05-safety-and-missions.md)**
