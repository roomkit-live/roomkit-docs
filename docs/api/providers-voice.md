# Voice Providers

## Voice Backend

::: roomkit.voice.VoiceBackend

::: roomkit.voice.PlaybackErrors

::: roomkit.voice.VoiceCapability

::: roomkit.voice.VoiceSession

::: roomkit.voice.VoiceSessionState

::: roomkit.voice.SessionEnding

::: roomkit.voice.SessionEndReason

::: roomkit.voice.AudioChunk

::: roomkit.voice.TranscriptionResult

::: roomkit.voice.SpeakerSegment

## Local audio devices

Install `roomkit-providers[local-audio]>=0.16.0` on the device host.
See [shared microphone capture](capture.md) for a source that keeps listening
between sessions and [the migration guide](../guides/migrating-providers.md#local-microphone-and-speakers)
for the old import paths.

::: roomkit_providers.local_audio.LocalAudioBackend

## STT (Speech-to-Text)

See [recognition modes and live previews](../guides/stt-tts-providers.md#live-previews-with-a-batch-stt-provider)
for the default selection rules and when to override them.

::: roomkit.voice.stt.STTMode

::: roomkit.voice.stt.StreamingSTTAdapter

::: roomkit.voice.stt.StreamingSTTConfig

::: roomkit.voice.stt.STTProvider

::: roomkit.voice.stt.TranscriptCursor

::: roomkit.voice.DuplexTurn

::: roomkit.voice.DuplexPlayback

::: roomkit.voice.stt.DiarizationSession

::: roomkit.voice.stt.MockSTTProvider

::: roomkit.voice.STTLanguageLock

### Sherpa-ONNX STT

::: roomkit_providers.stt.sherpa_onnx.SherpaOnnxSTTProvider

::: roomkit_providers.stt.sherpa_onnx.SherpaOnnxSTTConfig

#### Usage

```python
from roomkit_providers.stt.sherpa_onnx import SherpaOnnxSTTConfig, SherpaOnnxSTTProvider

# Transducer model (streaming + batch)
stt = SherpaOnnxSTTProvider(SherpaOnnxSTTConfig(
    mode="transducer",
    tokens="path/to/tokens.txt",
    encoder="path/to/encoder.onnx",
    decoder="path/to/decoder.onnx",
    joiner="path/to/joiner.onnx",
))

# Whisper model (batch only)
stt = SherpaOnnxSTTProvider(SherpaOnnxSTTConfig(
    mode="whisper",
    tokens="path/to/tokens.txt",
    encoder="path/to/encoder.onnx",
    decoder="path/to/decoder.onnx",
    language="en",
))
```

For CPU recognition, install `python -m pip install "roomkit-providers[sherpa-onnx]>=0.11.0"`.

### Gemini STT (Google, batch)

Install `roomkit-providers>=0.12.0`. The module
`roomkit_providers.stt.gemini` exports `GeminiSTTConfig`, `GeminiSTTProvider`,
`GeminiTranscript`, `GeminiTranscriptSegment` and `GeminiTranscriptWord`.
For live captions use `GeminiTranscribeConfig` and `GeminiTranscribeProvider`
from that module. See the [migration guide](../guides/migrating-providers.md#gemini-speech-recognition).

#### Usage

```python
from roomkit_providers.stt.gemini import GeminiSTTConfig, GeminiSTTProvider

stt = GeminiSTTProvider(GeminiSTTConfig(api_key="your-gemini-api-key"))

transcript = await stt.transcribe_recording("meeting.wav")
for turn in transcript.segments:
    print(f"[{turn.start}-{turn.end}] {turn.speaker}: {turn.text}")
```

Batch only: the model takes a complete recording and answers in seconds, so this
fits meetings, voicemail and imported files rather than live turn-taking. Pass
`model="gemini-3.5-transcribe"` for Google's dedicated recogniser and its
word-level timing in `transcript.words` — see
the [STT & TTS Providers guide](../guides/stt-tts-providers.md#gemini-cloud-api-batch-only).

Install with: `pip install roomkit[gemini]`

### Meta Muse Voice Transcribe STT (streaming + batch)

Install with `python -m pip install 'roomkit-providers>=0.8.0'`.

::: roomkit_providers.stt.meta.MetaSttProvider

::: roomkit_providers.stt.meta.MetaSttConfig

::: roomkit_providers.stt.STTError

#### Usage

```python
import os
from collections.abc import AsyncIterator

from roomkit.voice import AudioChunk
from roomkit_providers.stt.meta import MetaSttConfig, MetaSttProvider

async def captions(audio: AsyncIterator[AudioChunk]) -> None:
    config = MetaSttConfig(api_key=os.environ["META_API_KEY"], mode="DIARIZATION")
    stt = MetaSttProvider(config)
    try:
        async for result in stt.transcribe_stream(audio):
            if result.is_final:
                print(result.speaker, result.text)
    finally:
        await stt.close()
```

Use `ENDPOINTING` for continuous recognition without speaker labels.
Use `PUSH_TO_TALK` when a pipeline VAD already delimits utterances.
See the [speech guide](../guides/stt-tts-providers.md#meta-muse-voice-transcribe-cloud-api-streaming-batch)
for the mode choice and limits.

### Microsoft MAI-Transcribe STT (streaming)

::: roomkit_providers.stt.azure_mai.AzureMAISTTProvider

::: roomkit_providers.stt.azure_mai.AzureMAISTTConfig

Catch `roomkit_providers.stt.STTError` for service failures.

#### Usage

```python
import os

from roomkit_providers.stt.azure_mai import AzureMAISTTConfig, AzureMAISTTProvider

# Behind a pipeline VAD: one final per utterance
stt = AzureMAISTTProvider(
    AzureMAISTTConfig(
        endpoint=os.environ["AZURE_MAI_ENDPOINT"],
        api_key=os.environ["AZURE_SPEECH_KEY"],
    )
)
```

See the [STT & TTS Providers guide](../guides/stt-tts-providers.md#microsoft-mai-transcribe-cloud-api-streaming)
for why it needs a pipeline VAD and the limits.

Install with `pip install "roomkit-providers>=0.12.0"`.

### Mistral Voxtral STT (streaming + batch)

::: roomkit_providers.stt.voxtral.VoxtralSTTProvider

::: roomkit_providers.stt.voxtral.VoxtralSTTConfig

::: roomkit_providers.stt.voxtral.VoxtralTurnDetection

::: roomkit_providers.stt.STTError

#### Usage

```python
from roomkit_providers.stt.voxtral import VoxtralSTTConfig, VoxtralSTTProvider

# No pipeline VAD: the model finds where each turn ends
stt = VoxtralSTTProvider(VoxtralSTTConfig(api_key="your-mistral-api-key"))

# Behind a pipeline VAD: one final per utterance
stt = VoxtralSTTProvider(VoxtralSTTConfig(api_key="...", turn_detection=None))

# A recording, on the most accurate model
stt = VoxtralSTTProvider(VoxtralSTTConfig(api_key="...", model="voxtral-small-transcribe-3-1"))
result = await stt.transcribe(audio_content)

# Who spoke: every final names its speaker (continuous mode, no turn detection)
stt = VoxtralSTTProvider(VoxtralSTTConfig(api_key="...", diarize=True, turn_detection=None))
```

See the [Voxtral guide](../guides/voxtral.md) for the turn timing and the latency.

Install with: `pip install roomkit[mistral-voice]`

### Qwen Audio STT (streaming + batch)

::: roomkit_providers.stt.qwen_audio.QwenAudioSTTProvider

::: roomkit_providers.stt.qwen_audio.QwenAudioSTTConfig

Install `roomkit-providers>=0.34.0`. Catch `roomkit_providers.stt.STTError` for
service failures. See the
[Qwen Audio section](../guides/stt-tts-providers.md#qwen-audio-cloud-api-streaming-batch)
for the languages with interim text and the settings for noise.

### Rime STT

::: roomkit_providers.stt.rime.RimeSTTProvider

::: roomkit_providers.stt.rime.RimeSTTConfig

Catch `roomkit_providers.stt.STTError` for service failures.

See the [Rime guide](../guides/rime.md) for utterance boundaries and language selection.

## TTS (Text-to-Speech)

::: roomkit.voice.tts.TTSProvider

See [Speaking a reply as text arrives](../guides/stt-tts-providers.md#speaking-a-reply-as-text-arrives)
for delivery modes, opt-in and the inline WAV contract.

::: roomkit.voice.tts.TTSMode

::: roomkit.voice.tts.StreamingTTSAdapter

::: roomkit.voice.tts.MockTTSProvider

### Voices and Dialogue

::: roomkit.voice.VoiceInfo

::: roomkit.voice.DialogueTurn

::: roomkit.voice.filter_voices

### Custom Voices

::: roomkit.voice.VoiceLibrary

::: roomkit.voice.CustomVoice

::: roomkit.voice.VoiceConsentError

### Conversation Context

::: roomkit.voice.tts.TTSContextLevel

::: roomkit.voice.tts.TTSContext

::: roomkit.voice.tts.ConversationTurn

::: roomkit.voice.tts.TTSContextConfig

### Vui Nano TTS

::: roomkit_providers.tts.vui.VuiTTSProvider

::: roomkit_providers.tts.vui.VuiTTSConfig

::: roomkit_providers.tts.vui.VuiVoice

Install with: `pip install roomkit-providers[vui]` (Python 3.12, CUDA GPU).

### Fluxions TTS (Hosted Vui)

::: roomkit_providers.tts.fluxions.FluxionsTTSProvider

::: roomkit_providers.tts.fluxions.FluxionsTTSConfig

Install `roomkit-providers>=0.13.0`.

### Azure Speech TTS (MAI-Voice)

::: roomkit_providers.tts.azure_speech.AzureSpeechTTSProvider

::: roomkit_providers.tts.azure_speech.AzureSpeechTTSConfig

Handle service errors with `roomkit.providers.ai.ProviderError`.

Install with: `pip install roomkit[azure-speech]`.

### Fish Audio TTS (Drama 3)

::: roomkit_providers.tts.fish_audio.FishAudioTTSProvider

::: roomkit_providers.tts.fish_audio.FishAudioTTSConfig


See the [STT & TTS Providers guide](../guides/stt-tts-providers.md#fish-audio-cloud-api-drama-3)
for expressive mode, the texts never sent and the measured limits.

Install with: `pip install roomkit[fish-audio]`.

### Pocket TTS

::: roomkit_providers.tts.pocket.PocketTTSProvider

::: roomkit_providers.tts.pocket.PocketTTSConfig

See [Pocket TTS](../guides/pocket-tts.md) for the optional runtime and CPU exports.

### Phonon TTS

::: roomkit_providers.tts.phonon.PhononTTSProvider

::: roomkit_providers.tts.phonon.PhononTTSConfig

See the [Phonon guide](../guides/phonon.md) for models, voice files and cache setup.

Install with `pip install "roomkit-providers>=0.12.0"` (CPU).

### Rime TTS (Coda and Mist v3)

::: roomkit_providers.tts.rime.RimeTTSProvider

::: roomkit_providers.tts.rime.RimeTTSConfig

Handle service errors with `roomkit.providers.ai.ProviderError`.

See the [Rime guide](../guides/rime.md) for streamed text input and the voice catalog.

### Voxtral Speech TTS (Mistral)

::: roomkit_providers.tts.voxtral.VoxtralTTSProvider

::: roomkit_providers.tts.voxtral.VoxtralTTSConfig

Handle service errors with `roomkit.providers.ai.ProviderError`.

See the [Voxtral guide](../guides/voxtral.md) for the voices and the tags.

Install with: `pip install roomkit[mistral-voice]`

### Sherpa-ONNX TTS

::: roomkit_providers.tts.sherpa_onnx.SherpaOnnxTTSProvider

::: roomkit_providers.tts.sherpa_onnx.SherpaOnnxTTSConfig

#### Usage

Download the English example voice once with `python -m roomkit_providers.local_models download kokoro-int8-multi-lang-v1_0`.

```python
from roomkit_providers.tts.sherpa_onnx import SherpaOnnxTTSConfig, SherpaOnnxTTSProvider

tts = SherpaOnnxTTSProvider(
    SherpaOnnxTTSConfig.from_local_model("kokoro-int8-multi-lang-v1_0", voice="af_heart")
)
```

Install with: `pip install "roomkit-providers[sherpa-onnx]>=0.14.0"`

### Grok TTS (xAI)

::: roomkit_providers.tts.grok.GrokTTSProvider

::: roomkit_providers.tts.grok.GrokTTSConfig

#### Usage

```python
from roomkit_providers.tts.grok import GrokTTSConfig, GrokTTSProvider

tts = GrokTTSProvider(GrokTTSConfig(
    api_key="your-xai-api-key",
    voice_id="eve",
    codec="pcm",
    sample_rate=24000,
))
```

Install `roomkit-providers>=0.13.0` for HTTP and WebSocket synthesis.

### Qwen Audio TTS

::: roomkit_providers.tts.qwen_audio.QwenAudioTTSProvider

::: roomkit_providers.tts.qwen_audio.QwenAudioTTSConfig

::: roomkit_providers.tts.qwen_audio_library.QwenVoiceLibrary

::: roomkit_providers.tts.qwen_audio_library.QwenVoiceLibraryConfig

Install `roomkit-providers>=0.34.0`. See the
[Qwen Audio TTS section](../guides/stt-tts-providers.md#qwen-audio-tts-cloud-api)
for the voices and the rules on cloning.

### Gradium TTS

::: roomkit_providers.tts.gradium.GradiumTTSProvider

::: roomkit_providers.tts.gradium.GradiumTTSConfig

::: roomkit_providers.tts.gradium.GradiumDialogueEvent

See the [Gradium radio show](../guides/gradium-dialogue.md) for complete scripts,
streaming lines, per-speaker tracks and timed words.

### Gemini TTS (Google)

::: roomkit_providers.tts.gemini.GeminiTTSProvider

::: roomkit_providers.tts.gemini.GeminiTTSConfig

::: roomkit_providers.tts.gemini_library.GeminiVoiceLibrary

::: roomkit_providers.tts.gemini_library.GeminiVoiceLibraryConfig

#### Usage

```python
from roomkit_providers.tts.gemini import GeminiTTSConfig, GeminiTTSProvider

tts = GeminiTTSProvider(GeminiTTSConfig(
    api_key="your-gemini-api-key",
    model="gemini-3.8-flash-tts",
    voice="Kore",
    style_prompt="calm and clear",                 # delivery guidance
))
```

`list_voices()` reads Google's catalog of about 2,000 voices, `synthesize_dialogue()`
voices two speakers in one clip, and `GeminiVoiceLibrary` designs and replicates
custom voices.

Time to first audio is measured in seconds, so this fits prompts and generated
audio messages rather than live turn-taking — see the
[STT & TTS Providers guide](../guides/stt-tts-providers.md#gemini-tts-cloud-api).

Install with: `pip install roomkit[gemini]`

## RTP Backend

::: roomkit_providers.voice.RTPVoiceBackend

Install with: `pip install roomkit-providers[rtp]`

## Mock Voice Backend

::: roomkit.voice.backends.MockVoiceBackend

::: roomkit.voice.backends.MockVoiceCall

## Voice Events

::: roomkit.voice.BargeInEvent

::: roomkit.voice.TTSCancelledEvent

::: roomkit.voice.PartialTranscriptionEvent

::: roomkit.voice.VADSilenceEvent

::: roomkit.voice.VADAudioLevelEvent

## Callback Types

| Callback | Signature |
|----------|-----------|
| `SpeechStartCallback` | `(VoiceSession) -> Any` |
| `SpeechEndCallback` | `(VoiceSession, bytes) -> Any` |
| `PartialTranscriptionCallback` | `(VoiceSession, str, float, bool) -> Any` |
| `VADSilenceCallback` | `(VoiceSession, int) -> Any` |
| `VADAudioLevelCallback` | `(VoiceSession, float, bool) -> Any` |
| `BargeInCallback` | `(VoiceSession) -> Any` |
