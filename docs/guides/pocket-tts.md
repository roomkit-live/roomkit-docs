# Pocket TTS

Run Kyutai and Gradium's Pocket TTS locally on CPU. Rust loads the exported
model in the Python process through Sherpa-ONNX 2.0.4. Output is mono PCM16
at 24 kHz.

## Prepare a voice

Install the optional native runtime.

```bash
python -m pip install 'roomkit-providers[pocket-tts]>=0.13.0'
```

Download and extract a trusted [Pocket export](https://huggingface.co/Duf-1/pocket-tts-sherpa-onnx).
Choose the language and quantization at download time. Keep the graphs,
tokenizer tables and reference files together. The French INT8 export
includes `estelle` and `fabien`. Check the export and voice licenses before use.

Set `POCKET_MODEL_DIR` to the folder **containing** `pocket.json`.
The provider reads the files locally and never downloads missing weights.

```bash
export POCKET_MODEL_DIR="$HOME/.cache/roomkit/models/pocket-french-int8/pocket-french-int8"
test -f "$POCKET_MODEL_DIR/pocket.json"
```

## Use a prepared voice

```python
import asyncio
import os

from roomkit_providers.tts.pocket import PocketTTSConfig, PocketTTSProvider


async def main():
    cfg = PocketTTSConfig.from_directory(os.environ["POCKET_MODEL_DIR"], "estelle")
    tts = PocketTTSProvider(cfg)
    try:
        await tts.warmup()
        clip = await tts.synthesize("Bonjour !", voice="fabien")
        print(clip.mime_type)
    finally:
        await tts.close()


asyncio.run(main())
```

Use `synthesize_stream` for PCM or pass the provider to your voice channel.
The model processes one request at a time. Closing the stream stops delivery
and cancels inference at the next native callback.

## Migrate from the SDK

Replace `from roomkit.voice.tts import PocketTTSConfig, PocketTTSProvider`
with the import above. The old path issues a migration warning.
Replace `language=`, `quantize=`, `device=` and `voices=` with
`directory=` and `voice=`. This CPU provider accepts only names from
the manifest. A WAV path, a remote voice URL or a PyTorch checkpoint cannot
be passed as a voice. Choose a prepared export first.

## A local French assistant

From [roomkit-examples/python](https://github.com/roomkit-live/roomkit-examples/tree/main/python),
prepare the VAD and STT models and start the assistant.

```bash
uv run python -m roomkit_providers.local_models download ten-vad zipformer-fr-kroko-2025-08-06
POCKET_VOICE=estelle uv run --extra local-audio --extra webrtc-aec --extra llamacpp \
    --extra sherpa-onnx --extra pocket-tts --extra smart-turn \
    python -m voice.assistants.voice_local_pocket_fr
```

The chat model may download on first run. See the
[assistant example](https://github.com/roomkit-live/roomkit-examples/blob/main/python/voice/assistants/voice_local_pocket_fr.py)
for the optional turn detector and local LLM settings.
