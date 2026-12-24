# Mistral Voxtral 3 Speech

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

The hosted [Voxtral 3.1 release](https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family/)
adds immediate flushing in realtime and voice references on recordings.
Install `roomkit-providers>=0.12.0` for recognition and 0.13.0 or later for synthesis. Mistral hosts both
endpoints and receives audio, hints and any voice samples you configure.

| Use | Model ID | Configuration field |
| --- | --- | --- |
| Files, default | `voxtral-mini-transcribe-3-1` | `VoxtralSTTConfig.model` |
| Files, Small | `voxtral-small-transcribe-3-1` | `VoxtralSTTConfig.model` |
| Live audio, default | `voxtral-mini-transcribe-realtime-3-1` | `VoxtralSTTConfig.realtime_model` |
| Synthesis | `voxtral-mini-tts-3` | `VoxtralTTSConfig.model` |

See the [migration guide](migrating-providers.md#voxtral-stt) to keep
the 3.0 models or update existing imports.

## Speech-to-text

```python
from roomkit_providers.stt.voxtral import VoxtralSTTConfig, VoxtralSTTProvider

stt = VoxtralSTTProvider(VoxtralSTTConfig(
    api_key="...",
    language="fr",                      # None: the model detects it; "fr-CA" is sent as "fr"
    context_bias=["Northwind", "Alder Creek Design"],  # names to spell right
))
```

Set `languages=["fr", "en"]` instead of `language` to narrow automatic
detection. The list takes two to five different language codes and excludes
`hi`, `ur`, `pa`, `mr` and `gu`. A per-call language overrides the list.

### Files

`transcribe()` uploads PCM chunks and frames as a WAV, and a data URI as
its embedded file. With an HTTP or HTTPS recording URL, Mistral fetches
the audio directly. Use only URLs you can share with Mistral.

### Live: two ways a stream ends

How a stream ends depends on the `VoiceChannel`, which the provider cannot see, so it
is configuration:

| `turn_detection` | Channel | Finals |
|------------------|---------|--------|
| `VoxtralTurnDetection()` (default) | No pipeline VAD (continuous mode) | One per turn the model ends; each turn's start fires the speech-start hooks, and its words, as they arrive, can cut the agent off |
| `None` | Behind a pipeline VAD | One per utterance, once the stream ends |

The wrong choice loses words: behind a VAD with turn detection on, the channel keeps
only the last turn of an utterance; without a VAD and with it off, no final comes
until the audio stops.

```python
from roomkit import VoiceChannel
from roomkit.voice.pipeline import AudioPipelineConfig

# The model finds the turns: no VAD in the pipeline
voice = VoiceChannel("voice", stt=stt, tts=tts, backend=backend,
                     pipeline=AudioPipelineConfig())
```

Partials carry the text so far: Voxtral's text is final as it arrives and only ever
grows. The documented input rates (8, 16, 22.05, 24, 44.1, 48 kHz) go through as
they are; any other is resampled to 16 kHz.

A partial can end inside a word: Voxtral Realtime 3 wrote "Ou" before "Ouais", "Je" before
"Je vois", "D" before "D'accord". A backchannel detector may therefore answer such a
partial `pending` ([Voice interruption](voice-interruption.md)): a genuine interruption whose
first words may open an acknowledgement then cuts one partial later, 0.06 to 0.35 s measured
on Voxtral.

### Turn detection and latency

The default model detects turns and the channel keeps one connection open.
`VoxtralTurnDetection.aggressive()` shortens the required silence. The 3.1
model accepts a streaming delay of 80 to 1200 ms in steps of 80, or 2400 ms.
The default is 480 ms.

While the microphone is open, the client sends `input_audio.flush_now`
on `turn.end` and includes late words until `transcription.flush_done`.
If the acknowledgement is delayed or the model uses 3.0, the client falls
back to `final_wait_ms`. By default this is the streaming delay plus 100 ms.
A new turn during that wait shortens it to at most 95% of the streaming
delay, measured from the previous turn's end. Ending the input sends
`input_audio.end` and drains the remaining text.

## Speaker labels

`diarize=True` labels who spoke, in a file and live: the provider reports
`supports_diarization`, and every final names its speaker in `segments`
(RFC §12.2.3) — Mistral's `speaker_1` arrives as `"1"`, so a `VoiceChannel` names
the voice "Speaker 1".

```python
stt = VoxtralSTTProvider(VoxtralSTTConfig(
    api_key="...",
    diarize=True,
    turn_detection=None,        # live, Voxtral labels speakers or detects turns, not both
    speaker_references={"Julie": julie_wav, "Sylvain": sylvain_wav},  # optional for files and live audio
))
```

- **File:** one segment per run of a speaker, with its start and end (the
  endpoint returns a sentence or so per segment; consecutive ones of one speaker
  are joined).
- **Live:** the session sends a few words at a time with their speaker and no
  turn events, so a turn ends when another voice starts, or after a pause
  without new words (`diarized_pause_ms`, 1.5 s by default). One person's words
  came up to 2 s apart in hesitant speech and a new speaker's 1.5 s after the
  last (measured), so a long hesitation can end someone's turn in two.
- **Channel:** a `VoiceChannel` carries the labels in continuous mode (no pipeline
  VAD), keeping one session across turns; behind a VAD it refuses the provider.
- **Speaker references** can identify up to eight people in files and live
  audio. Supply 3 to 15 seconds of speech for each name as WAV, MP3, FLAC
  or Opus bytes. A match is a prediction and may change during a conversation.
  The channel names a label "Speaker Julie"; an `ON_TRANSCRIPTION` hook that sets
  `sender_name` to the label makes it "Julie" (the diarization example does).

[`roomkit-examples/python/voice/stt/voice_voxtral_diarization.py`](https://github.com/roomkit-live/roomkit-examples/blob/main/python/voice/stt/voice_voxtral_diarization.py)
labels the voices around one microphone (`REFERENCES="Julie=julie.wav"`).

## Text-to-speech

```python
from roomkit_providers.tts.voxtral import VoxtralTTSConfig, VoxtralTTSProvider

tts = VoxtralTTSProvider(VoxtralTTSConfig(
    api_key="...",
    voice="voice_3137",      # Manon, French; default voice_478 (Sheila, US English)
    expressiveness=2.0,      # from 1.0; None keeps the service's default
))
```

Each text is rendered whole and streamed back as it renders (first audio about
0.4–0.5 s, measured). The audio is 24 kHz mono: the service sends 32-bit float
samples for `pcm` (not documented), which the provider converts to the 16-bit PCM
the voice path carries. `synthesize()` returns a 16-bit WAV. Mistral's realtime
speech model, which takes text while it is being written, was not served at launch,
so the channel splits a streamed reply into sentences for this provider.

### Voices

`VoxtralTTSProvider.available_voices()` lists the 36 Voxtral 3 presets offline, by
slug, with language and gender: English (US and UK), French (`voice_592` Marie,
`voice_3137` Manon, `voice_589` Lea, `voice_3141` Camille), and Arabic, Catalan,
German, Spanish, Hindi, Hungarian, Italian, Japanese, Korean, Dutch, Norwegian,
Polish, Portuguese, Romanian, Russian, Turkish, Ukrainian, Vietnamese and Chinese.
`await tts.list_voices()` asks the service: the same presets, Voxtral 2's
(`gb_jane_neutral`, `fr_marie_neutral`…, still accepted), and the voices saved in the
workspace, whose id is the UUID `voice` takes.

### Emotion and pace tags

Voxtral 3 voices follow inline tags in the text: `[emotion=happy]`, `[pace=slow]`,
`[pace=fast]`. A `StripBrackets` filter in front of the provider drops every
`[...]` unless told to keep it, so leave it out (or keep the tags) when the agent
writes them.

## Errors

Catch `roomkit_providers.stt.STTError` for recognition failures. Check
`status_code`, `code`, `error_type` and `retryable`. For synthesis, catch
`roomkit.providers.ai.ProviderError` and inspect `status_code` and `retryable`.

| Case | Answer |
|------|--------|
| Wrong API key | 401 (the realtime socket refuses the upgrade) |
| Realtime model the key cannot use | 403 with no body |
| Invalid streaming delay | Configuration raises `ValueError` before connecting |
| Unknown voice | 404 (non-retryable) |
| `expressiveness` below 1.0 | 422 (refused in the config) |

## Example

[`roomkit-examples/python/voice/stt/voice_voxtral.py`](https://github.com/roomkit-live/roomkit-examples/blob/main/python/voice/stt/voice_voxtral.py)
runs the agent on the local microphone: Voxtral hears you, Mistral Small answers,
Voxtral Speech speaks. It runs the faster turn settings, `aggressive()` with a
240 ms delay; `TURNS=default STREAMING_DELAY_MS=480` gives the service's defaults.
`VOICE=voice_3137 VOICE_LANGUAGE=fr` makes it French. The model adds emoji to its
answers despite the prompt: `tts_filter=StripEmoji()` drops them before Voxtral
Speech.

```bash
MISTRAL_API_KEY=... uv run --extra mistral-voice --extra mistral \
    --extra local-audio --extra webrtc-aec python -m voice.stt.voice_voxtral
```

## Not covered yet

- The eager end of a turn (`turn.eager_end`, `turn.resume`), which would let the
  agent prepare its answer early: RoomKit's STT contract has no such signal yet.
- Voice cloning and voice management, and `phoneme_hints`.
- Mistral's Voice Agents SDK, a whole hosted agent stack on LiveKit: the layer
  RoomKit itself provides.
