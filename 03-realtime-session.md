# 3. Realtime Session

The `RealtimeSession` class is the core orchestrator — it connects to OpenAI's Realtime API over WebSocket, streams audio bidirectionally, and routes events (tool calls, transcripts, interruptions) to the appropriate handlers.

## OpenAI Realtime API Overview

The Realtime API is a persistent WebSocket connection that supports:
- **Bidirectional audio streaming** — send mic audio, receive voice responses
- **Automatic function calling** — the API decides when to call your tools based on the conversation
- **Voice Activity Detection (VAD)** — the API detects when the user starts/stops speaking
- **Interruption handling** — the user can interrupt the agent mid-sentence

We use the **Agents SDK** (`openai-agents`) to manage this connection, which provides `RealtimeRunner` and `RealtimeSession` abstractions that handle the WebSocket protocol.

## Connecting with RealtimeRunner

The Agents SDK's `RealtimeRunner` manages the WebSocket lifecycle:

```python
from agents.realtime import RealtimeRunner

runner = RealtimeRunner(starting_agent=self.agent)

async with await runner.run(
    context=self.app_context,     # Your AppContext dataclass
    model_config=model_config,    # Model settings dict
) as session:
    # session is now a live WebSocket connection
    async for event in session:
        await self._handle_event(event)
```

The `context` parameter is your custom dataclass — it's passed to every `@function_tool` call via `ctx.context`. The `model_config` dict configures the model, voice, and audio settings.

## Model Configuration

```python
def _build_model_config(self) -> dict:
    model_settings = {
        "model_name": "gpt-realtime-2025-08-28",
        "voice": "marin",
        "modalities": ["audio"],
        "input_audio_format": "pcm16",
        "output_audio_format": "pcm16",
        "input_audio_transcription": {
            "model": "gpt-4o-mini-transcribe",
        },
        "input_audio_noise_reduction": {
            "type": "near_field",   # Optimized for close-range mic
        },
        "turn_detection": {
            "type": "semantic_vad",
            "eagerness": "low",       # Wait for natural pauses
            "create_response": True,   # Auto-generate response after speech ends
            "interrupt_response": True, # Allow user to interrupt agent
        },
    }

    return {
        "playback_tracker": self._playback_tracker,
        "initial_model_settings": model_settings,
    }
```

Key settings explained:
- **`semantic_vad`** with **`eagerness: low`** — uses semantic understanding to detect when the user is done speaking, rather than just silence detection. "Low" eagerness means it waits longer, which prevents cutting off mid-sentence. This is important for drone commands that may include pauses ("move forward... three feet").
- **`near_field` noise reduction** — optimized for microphones close to the speaker (laptop mic, headset), reduces ambient noise.
- **`gpt-4o-mini-transcribe`** — a lightweight model for transcribing the user's speech input. Used for logging, not for the agent's reasoning.
- **`playback_tracker`** — `RealtimePlaybackTracker` instance that tracks which audio bytes were actually played, for accurate interruption handling.

## Streaming Audio to the API

A dedicated coroutine continuously reads from the audio input queue and sends to the session:

```python
async def _stream_audio(self, session):
    while self._running:
        try:
            chunk = await asyncio.wait_for(
                self.audio_input.get_chunk(), timeout=1.0
            )
            if chunk and len(chunk) > 0:
                await session.send_audio(chunk)
        except asyncio.TimeoutError:
            continue  # No audio available, keep waiting
```

The 1-second timeout prevents hanging forever if the mic stops producing data. This runs as a background `asyncio.create_task()` alongside the event loop.

## Handling Events

The session yields events in a stream. Each event has a `type` field:

```python
async def _handle_event(self, event):
    if event.type == "audio":
        # Agent is speaking — mute mic, enqueue audio for playback
        self.audio_input.muted = True
        self.audio_output.enqueue_bytes(event.audio.data)

    elif event.type == "audio_end":
        # Agent finished speaking — unmute mic
        self.audio_input.muted = False

    elif event.type == "audio_interrupted":
        # User interrupted — clear playback buffer, unmute mic
        self._playback_tracker.on_interrupted()
        self.audio_output.clear()
        self.audio_input.muted = False

    elif event.type == "tool_start":
        self.logger.log("tool_start", {"tool": event.tool.name, "arguments": event.arguments})

    elif event.type == "tool_end":
        self.logger.log("tool_end", {"tool": event.tool.name, "output": str(event.output)})

    elif event.type == "history_added":
        # Extract transcripts for logging
        item = event.item
        if hasattr(item, "role") and hasattr(item, "content"):
            for content in item.content:
                if hasattr(content, "transcript") and content.transcript:
                    self.logger.log(
                        "voice_input" if item.role == "user" else "voice_output",
                        {"transcript": content.transcript},
                    )
```

Note that **tool execution is automatic** — the Agents SDK calls your `@function_tool` functions when the API requests it. You don't need to manually dispatch tool calls. The `tool_start` and `tool_end` events are purely for logging/UI purposes.

## Playback Tracking

The `RealtimePlaybackTracker` (from the Agents SDK) needs to know which audio bytes were actually played to the speaker, not just which were enqueued. This is wired through the AudioOutput callback:

```python
self.audio_output.set_playback_callback(self._on_audio_played)

def _on_audio_played(self, pcm_bytes: bytes):
    if self._current_item_id:
        self._playback_tracker.on_play_bytes(
            self._current_item_id,
            self._current_content_index,
            pcm_bytes,
        )
```

The `_current_item_id` and `_current_content_index` are set from each `"audio"` event and identify which response chunk is currently playing.

## Session Lifecycle

```
run() called
  → RealtimeRunner.run() opens WebSocket
    → Start audio input/output streams
    → Create _stream_audio() task
    → Enter event loop: async for event in session
    → On stop() or error: cancel audio task, stop streams, log session_ended
```

Cleanup is handled in a `finally` block, ensuring audio streams are stopped and the session is logged even on unexpected errors.

**Next: [Agents SDK Tools →](04-agents-sdk-tools.md)**
