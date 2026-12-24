# A two-host radio show with Gradium

Run Python examples from [`roomkit-examples/python/`](https://github.com/roomkit-live/roomkit-examples/tree/main/python).

[Radio Orbite](https://github.com/roomkit-live/roomkit-examples/blob/main/python/voice/assistants/radio_orbite.py)
is a short French radio play. Chloé hears a mysterious signal over Montréal.
Max thinks he knows who sent it. The hosts react to each other while the
same model voices both of them.

Gradium [Full-Duplex TTS](https://docs.gradium.ai/guides/full-duplex-tts)
takes text for two or three speakers. The application supplies every line,
including the listener's words. Microphone input, turn detection and reasoning
remain separate. A RoomKit `VoiceChannel` continues to speak in a single voice.
Use the resulting clip as audio content or feed the mix to an audio player.

## Run the show

From the Python RoomKit checkout, export `GRADIUM_API_KEY` in the environment.
Set `GRADIUM_REGION=eu` for the EU endpoint. The default is `us`.
Each command opens one Gradium session and writes to a new directory.

```sh
uv run --extra gradium python -m voice.assistants.radio_orbite
uv run --extra gradium python -m voice.assistants.radio_orbite --tracks --output studio
```

The first run produces `radio-orbite/mix.wav` and `words.json`. The second
writes one WAV per host with aligned silences. Play both tracks from time
zero. Two runs can sound different, so use the tracks from the same run
when mixing. Each word in the JSON file has a speaker and start and stop
times relative to that recording.

To improvise on a topic, start Ollama with a local model available and run
the following command. The example buffers incomplete lines, checks speaker
names and streams each line as soon as it is complete. The script goes to
Gradium, including text written by the local model.

```sh
uv run --extra gradium --extra ollama python -m voice.assistants.radio_orbite \
  --topic 'Pourquoi la neige craque sous nos pas ?' --model llama3.2 --output neige
```

## Make a clip

Install `roomkit-providers>=0.13.0` for your own application. Use a voice ID for every
speaker. A complete script numbers the speakers in order of first appearance.
Extra entries in the map are ignored. The example casts the French catalog
voices Chloé and Timothée as Chloé and Max. If a voice is unavailable for
the model, replace its ID with one from your Gradium catalog.

```python
import os
from roomkit import DialogueTurn
from roomkit_providers.tts.gradium import GradiumTTSConfig, GradiumTTSProvider

tts = GradiumTTSProvider(GradiumTTSConfig(
    api_key=os.environ["GRADIUM_API_KEY"], output_format="pcm",
    turn_gap=6, padding_bonus=-0.75,
))
voices = {"Chloé": "rIYDMY3dLccdauWA", "Max": "x7b22W95zSLZopBh"}
script = [
    DialogueTurn(speaker="Chloé", text="Tu entends le signal ?", style="whispering"),
    DialogueTurn(speaker="Max", text="Attends, je reconnais la mélodie !"),
]
clip = await tts.synthesize_dialogue(script, voices)
```

The clip is a mono PCM16 WAV data URL with duration and a transcript, one
line per turn. Dialogue selects `full-duplex-tts` for this request only.
The default rate is 16 kHz. Use `pcm` for 48 kHz. A `turn_gap` of 6 allows up
to six 80 ms steps between speakers. `padding_bonus` controls pauses inside
a turn and accepts -2 to 5. Styles use lowercase [Gradium emotion
names](https://docs.gradium.ai/guides/conversation-tags) such as `curious`.
An unsupported style fails. Inline directions in the text go to Gradium
unchanged. Treat them as part of the script when accepting external input.

## Start playback before the script ends

Check `tts.supports_dialogue_streaming` independently of
`tts.max_dialogue_speakers`. The latter reports clip support.
For a complete script, iterate `tts.synthesize_dialogue_stream(script, voices)`.
For incremental input, declare exactly two or three speakers before starting.
Speaker IDs follow sorted names in this case. Yield one complete line per
turn, keeping whole words and tags together.

```python
from contextlib import aclosing

async def lines():
    for turn in script:
        yield turn

async with aclosing(tts.synthesize_dialogue_stream_input(lines(), voices)) as mix:
    async for chunk in mix:
        if chunk.data:
            await player.write(chunk.data, chunk.sample_rate)  # application audio sink
        if chunk.is_final:
            break
```

Both streams produce a single mix, with one final marker on success.
Closing the stream cancels pending input and closes the socket. A bad late
line fails the session. A listener may already have heard earlier audio.
Use a bounded playback queue because generation can outpace playback.
[Gradium session limits](https://docs.gradium.ai/guides/limits#full-duplex-tts)
include the time spent waiting for more lines.

## Follow words or export individual tracks

Use `tts.dialogue_events(lines(), voices, separate_output_streams=True)` to
receive the tracks and words together. Leave the option off for mixed audio
and words. Each event has either `audio` (an `AudioChunk`) or `text` (one
word). Mixed audio has `speaker=None`. Words carry the actual speaker,
including reactions performed by the other host. Use `start_s` and `stop_s`
when available. The iterator ends after the server finishes the conversation.

The [Rust Gradium provider](https://github.com/roomkit-live/roomkit-providers/tree/main/crates/roomkit-providers-gradium)
offers the same methods through `TtsProvider` and its concrete
`GradiumTtsProvider::dialogue_events`. Its example runs with
`cargo run --locked -p roomkit-providers-gradium --example gradium_dialogue`.
