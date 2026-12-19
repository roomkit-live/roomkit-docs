# WavFileRecorder

A debug audio recorder that writes pipeline audio to `.wav` files on disk using Python's stdlib `wave` module. Zero external dependencies.

Use it to inspect exactly what the audio pipeline sees — useful for verifying AEC effectiveness, denoiser quality, AGC levels, or diagnosing audio issues in general.

## Quick start

```python
from roomkit.voice.pipeline import AudioPipelineConfig, WavFileRecorder
from roomkit.voice.pipeline.recorder import RecordingConfig

config = AudioPipelineConfig(
    recorder=WavFileRecorder(),
    recording_config=RecordingConfig(
        storage="./recordings",
        storage_encrypted_at_rest=True,
    ),
    # ... other providers (vad, denoiser, etc.)
)
```

Recording starts automatically when a voice session becomes active and stops when the session ends. Output files appear in the `storage` directory as `{session_id}_{timestamp}.wav`.

## Channel modes

Configure via `RecordingConfig.channels`:

| Mode | Output | Description |
|---|---|---|
| `MIXED` (default) | Single mono `.wav` | Inbound and outbound summed into one channel, clamped to the sample range. |
| `SEPARATE` | Two files: `*_inbound.wav`, `*_outbound.wav` | Each direction in its own file. Best for comparing mic vs speaker audio side by side. |
| `STEREO` | Single stereo `.wav` | Inbound on the left channel, outbound on the right. Open in any audio editor and solo L/R to inspect each direction. |
| `ALL` | Three files: `*_inbound.wav`, `*_outbound.wav`, `*_mixed.wav` | Each direction in its own file, and the two summed as in `MIXED`. |

```python
from roomkit.voice.pipeline.recorder import RecordingChannelMode, RecordingConfig

# Stereo: inbound=left, outbound=right
config = RecordingConfig(
    storage="./recordings",
    storage_encrypted_at_rest=True,
    channels=RecordingChannelMode.STEREO,
)

# Separate files per direction
config = RecordingConfig(
    storage="./recordings",
    storage_encrypted_at_rest=True,
    channels=RecordingChannelMode.SEPARATE,
)
```

## Recording modes

Configure via `RecordingConfig.mode`:

| Mode | Behavior |
|---|---|
| `BOTH` (default) | Record both inbound (mic) and outbound (TTS/speaker) audio. |
| `INBOUND_ONLY` | Record only inbound audio. Outbound taps are ignored. |
| `OUTBOUND_ONLY` | Record only outbound audio. Inbound taps are ignored. |

```python
from roomkit.voice.pipeline.recorder import RecordingConfig, RecordingMode

# Only capture what the mic picks up
config = RecordingConfig(
    storage="./recordings",
    storage_encrypted_at_rest=True,
    mode=RecordingMode.INBOUND_ONLY,
)
```

## Recording trigger

`RecordingTrigger.ALWAYS` is the only supported trigger. The recorder taps run before VAD in the pipeline, so speech boundaries are not available at recording time. If `SPEECH_ONLY` is configured, the recorder logs a warning and falls back to `ALWAYS`.

## Output directory

- If `RecordingConfig.storage` is set, files are written there (directories created automatically).
- If `storage` is empty, files go to the system temp directory (`tempfile.gettempdir()`).
- A `storage` containing `..`, or a URL (`s3://…`), raises `ValueError` when the recording starts: nothing is written, and the files are never moved to another directory (RFC §12.3.7). `storage` is a local directory; a URL used to be read as a relative path.

## File naming

Files are named `{session_id}_{timestamp}.wav` where timestamp is `YYYYMMDDTHHMMSS` in UTC.

In `SEPARATE` mode, two files are created: `{session_id}_{timestamp}_inbound.wav` and `{session_id}_{timestamp}_outbound.wav`.

## Encryption at rest

`WavFileRecorder` fails closed unless you configure a cipher or explicitly
declare that its target storage is encrypted. RFC §17.6 makes encryption at
rest a requirement for stored audio; the framework owns *when* it happens, you
own *how*:

```python
from roomkit.voice.pipeline import RecordingConfig, RecordingEncryption


class MyEncryption(RecordingEncryption):
    @property
    def name(self) -> str:
        return "aes-gcm"

    def encrypt_file(self, path: str) -> str:
        # Encrypt in place or write alongside, then remove the plaintext.
        # Return the path of the encrypted artifact.
        ...


config = RecordingConfig(storage="./recordings", encryption=MyEncryption())
```

If filesystem, volume or object-store encryption protects the target from the
first write, declare that deployment guarantee explicitly:

```python
config = RecordingConfig(
    storage="/mnt/encrypted/recordings",
    storage_encrypted_at_rest=True,
)
```

Setting `storage_encrypted_at_rest=True` is an assertion by the application;
RoomKit cannot inspect volume or object-store policy. Without either setting,
`WavFileRecorder.start()` raises `ValueError` before creating a file.

The recorder calls `encrypt_file()` once a file is complete, and
`RecordingResult.urls` then names the encrypted artifacts, with
`metadata["encryption"]` set to the provider's `name`.

No default cipher ships, deliberately: a default key is not encryption. Which
algorithm, where the key lives and how it rotates are decisions the framework
cannot make for you.

Two properties worth designing around:

- **A file that cannot be encrypted is deleted**, not returned in the clear. If
  the cipher raises, the failure is logged and the plaintext removed — a caller
  who asked for encryption at rest is never handed an unencrypted recording.
- **A finalisation cipher has a plaintext window.** Audio is written as it arrives and encrypted
  at finalisation, so the file exists unencrypted on the recorder's storage for
  the duration of the call. If that window is unacceptable, record to an
  encrypted volume, or implement `AudioRecorder` directly with a streaming
  cipher.

## How mixing works

The taps run on the realtime frame path, so they only queue each frame. The recorder's writer thread, shared by all its recordings, does all the disk work. A full queue drops a frame rather than slow the call down, and the drops are counted and logged.

- **SEPARATE**: each direction is written to its own `.wav` file as its frames arrive.
- **MIXED**, **STEREO** and **ALL**: each direction is spooled to a raw PCM file on disk as its frames arrive, so memory stays flat however long the call runs.

`stop()` waits behind the session's frames still queued, so the files it reports are complete. It waits up to 10 seconds: past that (a wedged disk), it returns a result without files rather than block. For the spooled modes it then reads the two spool files back, deletes them, and:

- **MIXED**: pads the shorter direction with silence to the length of the longer one, then sums the two sample by sample, clamped to the sample range, into a mono signal;
- **STEREO**: pads the shorter direction the same way, then interleaves them, inbound on the left and outbound on the right;
- **ALL**: writes each direction to its own file at its own length, and their sum, padded as in `MIXED`, to `*_mixed.wav`.

`duration_seconds` is the length of the longer direction, its silences included.

### Pauses and alignment

Both directions share one timeline. Each frame is placed on it where it starts playing, which each direction reads from its tap in its own way:

- **An inbound frame** is tapped once it has been captured: it started its own duration before its tap.
- **An outbound frame** (a TTS chunk, a speech-to-speech provider's audio) is tapped as it is synthesized or received, before it plays: it starts at its tap, or when the audio written before it ends, if that is later.

The recording starts where its first frame starts, whichever direction it came from. Then, per direction:

- **A direction starting later starts after silence.** If the agent's first answer starts playing 1 s into the call, its track starts with 1 s of silence, so it lines up with the caller's audio of that moment, in every mode.
- **A pause is written as silence.** When a frame starts more than 30 ms after the point its direction's audio already reaches, the difference is written as silence before it. Under 30 ms is taken as jitter, and no silence is written: a 20 ms inbound frame tapped 45 ms after that point starts 25 ms after it.
- **Audio written ahead of real time is not followed by extra silence.** A burst of inbound frames after a network stall, or a synthesis that runs ahead of its playback, reaches past the time of its last tap. The next frame is measured from where that audio ends, not from the last tap.

The tap times come from the machine's clock, and the audio's own pace can drift from it:

- **A source slower than the clock adds no silence.** Each frame starts a little late, within the 30 ms, and the timeline follows it.
- **A source faster than the clock builds a lead**, which is kept without a bound. A later pause shorter than that lead is written as no silence: 0.5% fast over 10 minutes is a 3 s lead. A bound would cut a synthesis that is legitimately ahead of its playback instead.

## Pipeline position

The recorder taps are positioned early in the pipeline:

- **Inbound tap**: after resampling, before AEC/AGC/denoiser/VAD. You hear the raw mic signal (at pipeline sample rate).
- **Outbound tap**: after post-processors, before AEC reference feed. You hear the final TTS output.

## Debug taps

For deeper diagnostics, `PipelineDebugTaps` captures audio at every pipeline stage boundary into separate WAV files. Unlike the recorder (which captures the signal at a single point), debug taps let you compare the signal before and after each transformation — useful for verifying that AEC, AGC, or denoiser stages are working correctly.

```python
from roomkit.voice.pipeline import AudioPipelineConfig, PipelineDebugTaps

config = AudioPipelineConfig(
    debug_taps=PipelineDebugTaps(output_dir="./debug_audio/"),
    # ... other providers
)
```

Output files are numbered by pipeline order:

```
debug_audio/
  {session_id}_01_raw.wav           # after resampler, before processing
  {session_id}_02_post_aec.wav
  {session_id}_03_post_agc.wav
  {session_id}_04_post_denoiser.wav
  {session_id}_05_post_vad_speech_001.wav  # accumulated speech segments
  {session_id}_06_outbound_raw.wav         # before post-processors
  {session_id}_07_outbound_final.wav       # after post-processors
```

### Selecting stages

By default all stages are captured. To capture only specific stages:

```python
PipelineDebugTaps(
    output_dir="./debug_audio/",
    stages=["raw", "post_denoiser", "post_vad_speech"],
)
```

Valid stage names: `raw`, `post_aec`, `post_agc`, `post_denoiser`, `post_vad_speech`, `outbound_raw`, `outbound_final`.

An `output_dir` with a `..` component raises `ValueError`, and the taps are never written elsewhere (RFC §12.3.15).

### Recorder vs debug taps

| | WavFileRecorder | PipelineDebugTaps |
|---|---|---|
| Purpose | Capture full session audio | Compare signal at each stage |
| Output | 1-2 files per session | Up to 7+ files per session |
| Inbound/outbound | Configurable (both, inbound, outbound) | All stages captured |
| Channel modes | Mixed, separate, stereo | One file per stage |
| Production use | Yes | Development/debugging only |

Both can be used simultaneously. The recorder taps run at a fixed pipeline position, while debug taps are wired at each stage boundary.

## Example

See [`roomkit-examples/python/voice/audio/wav_recorder.py`](https://github.com/roomkit-live/roomkit-examples/blob/main/python/voice/audio/wav_recorder.py) for a complete runnable example using mock providers.
