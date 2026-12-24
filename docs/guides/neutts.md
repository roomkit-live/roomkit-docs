# NeuTTS Mini 1

Use `roomkit_providers.tts.neutts` for speech synthesis with the local
Neuphonic runtime. The Python binding calls the Rust provider in process.
It streams mono PCM16 at 24 kHz or returns a complete WAV clip.

## Prepare the model

Install the optional runtime, review [the model terms](https://huggingface.co/neuphonic/neutts-mini-1)
and accept them with the account that will download the weights. With the
Hugging Face CLI authenticated, run the following once.

```sh
python -m pip install "roomkit-providers[neutts]>=0.13.0"
hf download neuphonic/neutts-mini-1 --exclude "japanese/*" \
  --revision 0d00c58515ae2063ef41a9781a64005a0bab6ed0
```

Omit `--exclude` to use Japanese. The provider reads the pinned revision
from the local cache. Set `model` to a prepared directory to work with a
different cache layout.

## Choose a voice

```python
from importlib.util import find_spec

from roomkit_providers.tts.neutts import NeuTTSConfig, NeuTTSProvider

library = find_spec("neutts").submodule_search_locations[0]
tts = NeuTTSProvider(NeuTTSConfig(library=library, language="fr", voice="camille"))
```

Pass `tts` to `VoiceChannel`. In an async application, call `await tts.warmup()`
before opening the microphone to detect missing files. Use
`await tts.list_voices(language="fr")` to list French voices and
`await tts.close()` after use. The French example in
`roomkit-examples/python/voice/tts/voice_neutts.py` accepts
`NEUTTS_LIBRARY`, `NEUTTS_MODEL`, `NEUTTS_VOICE` and `NEUTTS_VOICES`.

## Migrate from Nano or Air

Mini needs its own weights. Remove `backbone_repo`, `codec_repo`, `device`
and `streaming_pre_buffer`. Unsupported settings raise a validation error.
The SDK no longer exports `NeuTTSVoiceConfig` or `get_neutts_voice_config`.
To use a custom voice, prepare an authorized Mini voice file (`.mtv`) and
its `voices.json` transcript, then pass the directory as `voices`.
The [provider guide](https://github.com/roomkit-live/roomkit-providers/tree/main/crates/roomkit-providers-neutts#languages-and-voices)
describes the directory layout. Existing WAV references and Nano/Air
checkpoints remain untouched.
