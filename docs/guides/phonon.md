# Phonon TTS Provider

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

[Phonon](https://huggingface.co/collections/gradium/phonon) streams mono
PCM16 at 24 kHz on the CPU. The Python wheel includes the Rust runtime.
The model and the voices stay on the machine.

## Prepare the French model

Install the wheel and the Hugging Face CLI. Check the
[model terms](https://huggingface.co/gradium/phonon-40m-fr) and use
`hf auth login` if access is required.

```bash
python -m pip install --upgrade "roomkit-providers>=0.12.0" huggingface-hub
hf download gradium/phonon-40m-fr config.json tokenizer.json model.q8.gguf default-voice.safetensors --revision 313e09abe39ebe470160d58b6e9adfd59a0f3e6a
```

The checkpoint includes a default voice. To use Coralie instead, also download
her voice file and the index from the same catalog revision.

```bash
hf download gradium/phonon-voices voices.jsonl voices/ZeSg853xFACESHHI.safetensors --revision 48cc4f312168a83651a71485b58640f09ad4bc36
```

## Quick start

```python
from roomkit_providers.tts.phonon import PhononTTSConfig, PhononTTSProvider

tts = PhononTTSProvider(PhononTTSConfig(model="phonon-40m-fr", language="fr"))
try:
    await tts.warmup()
    french = await tts.list_voices(language="fr")
    async for chunk in tts.synthesize_stream("Bonjour, comment puis-je vous aider ?"):
        ...  # Send each PCM16 chunk until chunk.is_final.
finally:
    await tts.close()
```

Call `await tts.synthesize(text)` for a WAV data URL. A voice channel in
automatic mode submits a sentence at a time and can interrupt playback.

## Models

The provider resolves these names in the local Hugging Face cache. Set
`HF_HUB_CACHE` to use another cache. For a different revision, pass a local
checkpoint directory with the tokenizer, configuration, weights and voice
files. The [provider reference](https://github.com/roomkit-live/roomkit-providers/tree/main/crates/roomkit-providers-phonon#prepare-local-files)
lists the models and their terms.

| Model | Language |
| --- | --- |
| `phonon-31m-en` (default) | English |
| `phonon-40m-fr` | French |
| `phonon-13.3m-en`, `phonon-6.8m-en`, `phonon-4.5m-en-9voices` | English |

## Configuration

| Field | Default | Meaning |
|-------|---------|---------|
| `model` | `None` | Cached model name or local directory. Defaults to Phonon 31M English |
| `language` | `"en"` | How numbers, dates and symbols are spelled out: `en`, `fr`, `de`, `es`, `pt`, or `none` to speak the text as written. Match the model's language |
| `voice` | `None` | Default voice: a catalog name (any case, accents optional), its voice id, or a key of `voices`; `None` uses the model's own voice |
| `catalog` | `None` | Local `voices.jsonl` or its directory. Defaults to the cached Gradium catalog |
| `voices` | `{}` | Voice files (`.safetensors`) by name, registered when the model loads |
| `quant` | `"q8"` | Weight format; `q8` is the fastest on a CPU, `None` loads full precision |
| `temperature` | `None` | Sampling temperature; `None` keeps the runtime's (0.3) |
| `duration_delta` | `None` | Speaking rate: negative is faster, positive slower (`-0.3`) |

### Voices

Use `voice="Coralie"` with the cached catalog above. A Studio export can
also be registered by name with `voices={"brand": "./brand.safetensors"}`.
Select it as the default with `voice="brand"`, or override it per utterance.
`list_voices()` reads locally available voices. A missing model or selected
voice produces a provider error during warmup.

## A local French assistant

Prepare TEN-VAD and the French Kroko recognizer in the same environment.
Run [the assistant](https://github.com/roomkit-live/roomkit-examples/blob/main/python/voice/audio/voice_local_phonon.py)
from `roomkit-examples/python`. The first llama.cpp run may download the chat
model and server.

```bash
uv run --locked --extra sherpa-onnx python -m roomkit_providers.local_models download ten-vad zipformer-fr-kroko-2025-08-06
uv run --locked --extra local-audio --extra webrtc-aec --extra llamacpp --extra sherpa-onnx --extra phonon python -m voice.audio.voice_local_phonon
```

Set `PHONON_VOICE=Coralie` when the optional voice files are present.
`PHONON_MODEL` and `PHONON_CATALOG` accept local paths.
`PHONON_SPEED=-0.2` speeds up speech. Remove `PHONON_THREADS` from old
commands. The provider manages its own worker threads.
