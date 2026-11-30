# Resampler

A pluggable audio resampler that converts between transport and internal pipeline formats. The pipeline uses it in two directions:

- **Inbound**: transport format (e.g. 48kHz stereo from WebRTC) to internal format (e.g. 16kHz mono for VAD/STT)
- **Outbound**: internal format back to transport format

## Quick start

```python
from roomkit.voice.pipeline import AudioPipelineConfig, AudioPipelineContract, AudioFormat

# Declare formats — the contract is the single source of truth
contract = AudioPipelineContract(
    transport_inbound_format=AudioFormat(sample_rate=48000, channels=2),
    transport_outbound_format=AudioFormat(sample_rate=48000, channels=2),
    internal_format=AudioFormat(sample_rate=16000, channels=1, sample_width=2),
)

config = AudioPipelineConfig(
    contract=contract,
    # ... other providers (vad, denoiser, etc.)
)
```

When `contract` is set but no explicit `resampler` is provided, the pipeline auto-creates a `SincResamplerProvider`, or a `LinearResamplerProvider` when NumPy is not installed (every voice extra ships it). No extra configuration needed for the common case.

## Built-in providers

### SincResamplerProvider

The default. A Kaiser-windowed sinc low-pass at the lower of the two rates, its -6 dB point at 88 % of that rate's Nyquist frequency: a downsampling removes what the target rate cannot carry instead of folding it back into the band, and an upsampling leaves no image above the source's band. Each stream keeps the inputs its kernel still reaches into, so a tone cut into 20 ms frames comes out as the tone converted whole: no click and no phase jump at a frame's edge.

```python
from roomkit.voice.pipeline.resampler import SincResamplerProvider

config = AudioPipelineConfig(
    resampler=SincResamplerProvider(),  # taps=16: the kernel's reach, in samples of the lower rate
    contract=contract,
)
```

Measured by `python -m benchmarks.media resample` in the roomkit repository (2026-11-29, i7-13700KF), 20 ms frames, one performance core, the median cost, against the thresholds RoomKit holds its default to (THD+N at most -50 dB, alias at most -40 dB, 50 µs per frame):

| Pair (Hz) | THD+N (dB) | Alias (dB) | Image (dB) | µs per frame |
|---|---:|---:|---:|---:|
| 8000 → 16000 | -97.6 | | -97.9 | 14 |
| 16000 → 8000 | -99.8 | -77.0 | | 13 |
| 24000 → 16000 | -97.6 | -69.1 | | 15 |
| 48000 → 16000 | -97.6 | -83.0 | | 16 |
| 16000 → 48000 | -93.5 | | -99.9 | 17 |
| 44100 → 16000 | -95.8 | -78.2 | | 31 |

What it costs:

- **A delay of the kernel's reach**, about 1 ms at 16 kHz and 2 ms at 8 kHz, not a frame: every frame gives as many samples as its duration holds at the target rate, from the first frame on. `flush()` gives the few samples the end of a stream's last frame still owes.
- **State per stream**, kept under the `stream` key and released by `reset(stream)` (see [The stream key](#the-stream-key)).
- **NumPy for speed.** Without it the same kernel runs in pure Python, 15 to 50 times slower (0.2 to 0.8 ms per frame), which is why the pipeline's default without NumPy is linear interpolation instead.

A kernel longer than 1024 taps (a downsampling of 32 to 1 or more at the default `taps`, less with more taps), or rates too close to coprime for a table of phases, is replaced by linear interpolation, with a warning.

Each frame keeps its `timestamp_ms`; its audio starts the kernel's delay before it.

Outbound, a stream is one producer's audio, not one session's. Each reply a `VoiceChannel` plays (a response, `say()`, `play()`) is a stream of its own, and so is the audio the bridge forwards to a session: two of them may reach a session at once, a `say()` cutting a reply on a backend that cannot stop it, or a reply over bridged audio, and each comes out as it would alone. The `forward` bridge is for two sessions: with three or more, the speakers it forwards to a listener share that listener's bridge stream. A reply's stream is dropped once it ends or a barge-in cuts it, so the next reply never opens with the end of the last one; the dropped end is the reply's last millisecond or two. The bridge's goes when fewer than two sessions are left bridged, and all of a session's when it ends. None of these keys is the session's own id, inbound's key, so a resampler you configure for both directions keeps a session's two directions apart. `AudioPipeline.process_outbound()` converts one stream per session: call it for one producer at a time.

### Outside the pipeline

The audio bridge, a conference's mix for its speech-to-speech provider and a realtime session's own conversions (a SIP call at 8 kHz to a 16 or 24 kHz model, and back) build the same default: the sinc with NumPy, linear interpolation without it (the realtime channel keeps the sinc's pure-Python path). None of them has a resampler setting.

- **The bridge** has a resampler of its own, a stream per speaker and listener, released when either leaves the bridge. A mixing bridge converts each frame once per listener, before the mix.
- **The conference mix** keeps one stream per room, released when the room goes.
- **A realtime session** has one stream each way. The outbound one is flushed at a response's end and reset by a barge-in.

Measured through each one's own code, 20 ms frames, one performance core, on the rates they meet:

| Place | Pairs (kHz) | THD+N (dB) | Alias (dB) | µs per frame |
|---|---|---:|---:|---:|
| Bridge | 48 ↔ 8, 48 ↔ 16, 16 ↔ 8, 24 ↔ 16 | -90 to -100 | -69 to -83 | 13 to 22 |
| Conference mix | 16, 8 or 48 → 24; 48 or 8 → 16 | -89 to -98 | -77 to -83 | 14 to 20 |
| Realtime session | 8 or 48 → 16 or 24; 24 → 8, 16 or 48 | -82 to -100 | -69 to -83 | 13 to 21 |

Linear interpolation, which they used before, left THD+N at -14 to -28 dB and an alias 1 to 4 dB down.

### NumpyResamplerProvider and LinearResamplerProvider

Linear interpolation, each frame on its own, with NumPy or in pure Python. No filter: a downsampling folds what lies above the target's Nyquist frequency back into the band almost unattenuated (alias -2 to -4 dB), and THD+N of a 1 kHz tone is -18 to -28 dB. `NumpyResamplerProvider` was the pipeline's default before the sinc, and costs 10 to 13 µs per frame; `LinearResamplerProvider` needs no dependency. Pass one explicitly to keep the old behaviour:

```python
from roomkit.voice.pipeline import AudioPipelineConfig, LinearResamplerProvider
from roomkit.voice.pipeline.resampler import NumpyResamplerProvider

config = AudioPipelineConfig(
    resampler=NumpyResamplerProvider(),  # or LinearResamplerProvider()
    contract=contract,
)
```

### MockResamplerProvider

Passes frames through unchanged and records all calls. Useful for testing.

```python
from roomkit.voice.pipeline.resampler import MockResamplerProvider

resampler = MockResamplerProvider()
# ... run pipeline ...
assert len(resampler.calls) == 1
assert resampler.calls[0].target_rate == 16000
```

## Custom providers

Implement `ResamplerProvider` to plug in a higher-quality algorithm:

```python
from roomkit.voice.pipeline.resampler import ResamplerProvider
from roomkit.voice import AudioFrame


class SoxrResamplerProvider(ResamplerProvider):
    """High-quality resampler using libsoxr."""

    @property
    def name(self) -> str:
        return "soxr"

    def resample(
        self,
        frame: AudioFrame,
        target_rate: int,
        target_channels: int,
        target_width: int,
        stream: str,
    ) -> AudioFrame:
        if (
            frame.sample_rate == target_rate
            and frame.channels == target_channels
            and frame.sample_width == target_width
        ):
            return frame
        # ... your soxr/libsamplerate/scipy implementation ...

    def reset(self, stream: str | None = None) -> None:
        """Drop buffered state — one stream's, or every stream's when None."""

    def close(self) -> None:
        """Release native resources."""
```

The `resample()` method receives target format parameters (not fixed at construction) because the pipeline calls it with different targets for inbound vs outbound.

### The stream key

The resampler is stage 1 of the inbound pipeline and is bound by the same
[stream identity contract](audio-pipeline-stages.md) as every other stage: one
provider instance serves many streams — a voice session per participant, a
conference lane per track — and anything it holds *between* frames must be kept
under the `stream` key it was given.

A stateless resampler ignores the argument. One that buffers a frame for
look-ahead context must not: keying that buffer on audio format alone hands one
speaker's audio to the next stream that asks, and in a conference that attributes
a participant's voice, and the transcript drawn from it, to someone else.

```python
class SoxrResamplerProvider(ResamplerProvider):
    def __init__(self) -> None:
        self._pending: dict[tuple[str, int, int], AudioFrame] = {}
        #                    ^^^ the stream leads the key

    def reset(self, stream: str | None = None) -> None:
        if stream is None:
            self._pending.clear()
            return
        for key in [k for k in self._pending if k[0] == stream]:
            del self._pending[key]
```

`AudioPipeline` passes the key itself and releases it through
`release_stream()`, so only code *implementing* a resampler is affected.
`tests/voice/pipeline/stream_conformance.py` ships a check you can run against
your own provider.

## Auto-default behavior

| `resampler` | `contract` | Behavior |
|---|---|---|
| not set | not set | No resampling. Frames pass through unchanged. |
| not set | set | Auto-creates `SincResamplerProvider`, or `LinearResamplerProvider` without NumPy. |
| set | set | Uses the explicit provider. |
| set | not set | Resampler is stored but inbound resampling is skipped (no target format). Outbound resampling is also skipped. |

## Pipeline position

- **Inbound**: first stage (before recorder tap, AEC, denoiser, VAD)
- **Outbound**: last stage (after post-processors, recorder tap, AEC reference feed)

## Lifecycle

`reset()` is keyed by stream, following the same pattern as all other stages. The pipeline calls it:

- for a voice session, at both ends of its life — `on_session_active()` clears any state left under that key before the session starts, and `on_session_ended()` releases it;
- for a voice session that has ended, again whenever work still reaches the stage for it: a frame that was in flight on an `inbound_dsp_threads` worker when the session ended, or a frame still played to the ended session. What that work rebuilt is released at once, from the thread that ran it (a DSP worker, or the sender's thread), so `reset()` may run off the event loop and concurrently with another `reset()` of the same stream;
- for a conference lane, at the end only: `release_stream()` when the track goes away. A lane is keyed by track id, which the SFU mints fresh, so there is nothing to clear on the way in;
- with no argument, from `AudioPipeline.reset()`, which drops every stream at once.

`close()` is called on pipeline shutdown.
