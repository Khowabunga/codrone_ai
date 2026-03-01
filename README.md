# Building a Voice-Controlled Drone with OpenAI Realtime API

A step-by-step guide to building a real-time voice-controlled drone system using OpenAI's Realtime API, the Agents SDK, and CoDrone EDU hardware.

You speak. The AI flies the drone. It talks back.

## Architecture

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│  Microphone  │────▶│   Audio Input     │────▶│  OpenAI Realtime API │
│             │     │  (PCM16 24kHz)   │     │  (WebSocket)         │
└─────────────┘     └──────────────────┘     └──────────┬──────────┘
                                                         │
                                                         ▼
┌─────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│   Speaker    │◀────│   Audio Output    │◀────│  Agents SDK          │
│             │     │  (Ring Buffer)   │     │  (Tool Execution)    │
└─────────────┘     └──────────────────┘     └──────────┬──────────┘
                                                         │
                                                         ▼
                                              ┌─────────────────────┐
                                              │  Safety Middleware    │
                                              │  (Pre-flight Checks) │
                                              └──────────┬──────────┘
                                                         │
                                                         ▼
                                              ┌─────────────────────┐
                                              │  DroneController     │
                                              │  (async → sync SDK)  │
                                              └──────────┬──────────┘
                                                         │
                                                         ▼
                                              ┌─────────────────────┐
                                              │  CoDrone EDU         │
                                              │  (BLE Hardware)      │
                                              └─────────────────────┘
```

## Data Flow

1. **User speaks** into microphone
2. **AudioInput** captures 100ms PCM16 chunks, queues them
3. **RealtimeSession** streams chunks to OpenAI via WebSocket
4. **Realtime API** transcribes speech, runs the TARS agent, decides which tools to call
5. **Agents SDK** executes `@function_tool` Python functions automatically
6. **CommandQueue** runs safety checks, then dispatches to DroneController
7. **DroneController** calls synchronous CoDrone SDK via `asyncio.to_thread()`
8. **Realtime API** generates a voice response from the tool results
9. **AudioOutput** streams the response through a ring buffer to the speaker
10. **User hears** the TARS AI confirm what happened

## Tech Stack

| Component | Library | Version | Purpose |
|-----------|---------|---------|---------|
| Realtime Voice | `openai[realtime]` | >= 1.60.0 | WebSocket connection to Realtime API |
| Agent Framework | `openai-agents` | >= 0.0.5 | `@function_tool`, `RealtimeAgent`, `RealtimeRunner` |
| Drone SDK | `codrone-edu` | >= 2.8 | BLE communication with CoDrone EDU hardware |
| Audio I/O | `sounddevice` | >= 0.5.0 | Real-time microphone capture and speaker playback |
| Audio Processing | `numpy` | >= 1.24.0 | PCM16 ↔ float32 conversion, ring buffer |
| Configuration | `pyyaml` | >= 6.0 | YAML config and mission files |
| Web Dashboard | `fastapi` + `uvicorn` | >= 0.115.0 | Optional real-time telemetry dashboard |

## Prerequisites

- Python 3.10+ (for modern async patterns and `X | Y` type hints)
- CoDrone EDU drone (or use `--mock` mode for development)
- OpenAI API key with Realtime API access
- Microphone and speakers/headphones
- macOS, Linux, or Windows with PortAudio installed

## Project Structure

```
├── main.py                     # Entry point, initialization, shutdown
├── config.yaml                 # Runtime configuration
├── config_loader.py            # YAML loader with deep-merge defaults
├── requirements.txt            # Dependencies
│
├── audio/
│   ├── input.py               # Microphone capture → async queue
│   └── output.py              # Ring buffer → continuous speaker playback
│
├── drone/
│   ├── controller.py          # Async wrapper for synchronous CoDrone SDK
│   ├── sensors.py             # Background sensor polling with alerts
│   ├── commands.py            # Command serialization + safety dispatch
│   └── safety.py              # Pre-flight validation rules
│
├── realtime/
│   ├── agent.py               # RealtimeAgent + 20 tool definitions + system prompt
│   └── session.py             # WebSocket session manager + event handler
│
├── missions/
│   ├── loader.py              # YAML mission discovery and parsing
│   └── room_orbit.yaml        # Example mission file
│
└── logging_/
    └── session_logger.py      # JSONL event logging
```

## Guide Sections

Read these in order — each builds on the previous:

1. **[Drone Control Layer](01-drone-control-layer.md)** — Wrapping the synchronous CoDrone SDK for async Python
2. **[Audio Pipeline](02-audio-pipeline.md)** — Real-time PCM16 audio capture and playback
3. **[Realtime Session](03-realtime-session.md)** — Connecting to OpenAI's Realtime API via the Agents SDK
4. **[Agents SDK Tools](04-agents-sdk-tools.md)** — Defining tools the AI can call to control the drone
5. **[Safety & Missions](05-safety-and-missions.md)** — Pre-flight checks and YAML mission execution
6. **[Putting It Together](06-putting-it-together.md)** — Wiring everything up in main.py
