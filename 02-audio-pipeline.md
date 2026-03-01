# 2. Audio Pipeline

The OpenAI Realtime API requires bidirectional audio streaming over WebSocket — you send raw PCM16 bytes from the microphone, and you receive raw PCM16 bytes of the agent's voice response. Getting this right requires careful attention to format, threading, and latency.

## Audio Format Requirements

The Realtime API mandates:
- **Sample rate:** 24,000 Hz
- **Format:** PCM16 (16-bit signed integers)
- **Channels:** Mono (1 channel)

These are non-negotiable. Mismatched formats produce silence or noise.

## Chunk Size: Why 100ms

At 24 kHz with 16-bit samples, 100ms = 2,400 samples = 4,800 bytes. This is the chunk size for both input and output:

```python
self.chunk_size = int(sample_rate * 100 / 1000)  # 2400 samples at 24kHz
```

100ms is a good balance — small enough for low latency, large enough to avoid excessive context switching between the audio thread and the async event loop.

## Audio Input: Microphone → Queue → WebSocket

`AudioInput` uses `sounddevice.InputStream` with a callback that runs in a background thread:

```python
class AudioInput:
    def __init__(self, sample_rate=24000):
        self.sample_rate = sample_rate
        self.chunk_size = int(sample_rate * 100 / 1000)
        self._queue = asyncio.Queue()
        self.muted = False  # Echo suppression flag

    def _callback(self, indata, frames, time_info, status):
        if self.muted:
            return  # Drop audio while agent is speaking
        self._queue.put_nowait(indata.tobytes())

    def start(self):
        self._stream = sd.InputStream(
            samplerate=self.sample_rate,
            channels=1,
            dtype="int16",        # PCM16 directly from hardware
            blocksize=self.chunk_size,
            callback=self._callback,
        )
        self._stream.start()

    async def get_chunk(self) -> bytes:
        return await self._queue.get()
```

The key design decisions:
- **`dtype="int16"`** captures PCM16 directly — no conversion needed before sending to the Realtime API
- **`asyncio.Queue`** bridges the audio thread and the async event loop
- **`muted` flag** is the echo suppression mechanism (see below)

## Audio Output: WebSocket → Ring Buffer → Speaker

The output side is more complex. Using `sd.play()` per chunk creates audible gaps between chunks. Instead, we run a **continuous `sd.OutputStream`** that pulls samples from a thread-safe ring buffer:

```python
class AudioOutput:
    def __init__(self, sample_rate=24000):
        self._buffer = _AudioBuffer()  # Thread-safe ring buffer
        self._stream = None

    def enqueue_bytes(self, raw_pcm: bytes):
        pcm = np.frombuffer(raw_pcm, dtype=np.int16)
        samples = pcm.astype(np.float32) / 32768.0  # PCM16 → float32 [-1.0, 1.0]
        self._buffer.write(samples)

    def _callback(self, outdata, frames, time_info, status):
        samples = self._buffer.read(frames)
        if len(samples) < frames:
            outdata[:len(samples), 0] = samples
            outdata[len(samples):, 0] = 0.0  # Silence for missing frames
        else:
            outdata[:, 0] = samples
```

**Why float32 for output?** `sounddevice` OutputStream with `dtype="float32"` expects samples in the [-1.0, 1.0] range. The Realtime API sends PCM16 (int16), so we divide by 32768.0 on enqueue.

## The Ring Buffer

Thread safety is critical — the audio callback runs in a separate thread from the async event loop that receives WebSocket data:

```python
class _AudioBuffer:
    def __init__(self):
        self._lock = threading.Lock()
        self._chunks = collections.deque()
        self._offset = 0  # Read position within first chunk

    def write(self, samples: np.ndarray):
        with self._lock:
            self._chunks.append(samples)

    def read(self, n: int) -> np.ndarray:
        out_parts = []
        remaining = n
        with self._lock:
            while remaining > 0 and self._chunks:
                chunk = self._chunks[0]
                avail = len(chunk) - self._offset
                take = min(avail, remaining)
                out_parts.append(chunk[self._offset : self._offset + take])
                self._offset += take
                remaining -= take
                if self._offset >= len(chunk):
                    self._chunks.popleft()
                    self._offset = 0
        return np.concatenate(out_parts) if out_parts else np.array([], dtype=np.float32)
```

The buffer supports partial reads across chunk boundaries — the audio callback may request 2400 samples, but the buffer might have a 1800-sample chunk followed by a 2400-sample chunk. The `read()` method handles this seamlessly.

## Echo Suppression

Without echo suppression, the speaker output feeds back into the microphone, creating a loop where the AI hears itself and responds to its own voice. The solution is simple:

```
Agent speaking → audio_input.muted = True  → mic data dropped
Agent stops   → audio_input.muted = False → mic data flows again
```

In the session event handler:
- On `"audio"` event: set `muted = True`
- On `"audio_end"` event: set `muted = False`
- On `"audio_interrupted"` event: clear the output buffer, set `muted = False`

## Playback Tracking for Interruptions

When the user interrupts the agent mid-speech, the Realtime API needs to know exactly how many bytes were actually played (not just enqueued). This enables accurate transcript truncation:

```python
# AudioOutput notifies the session of played bytes
def _callback(self, outdata, frames, time_info, status):
    samples = self._buffer.read(frames)
    outdata[:, 0] = samples
    if self._on_play_bytes and len(samples) > 0:
        pcm16 = (samples * 32768.0).astype(np.int16)  # Convert back to PCM16
        self._on_play_bytes(pcm16.tobytes())
```

The session feeds these bytes to `RealtimePlaybackTracker` from the Agents SDK, which reports accurate playback position on interruption.

**Next: [Realtime Session →](03-realtime-session.md)**
