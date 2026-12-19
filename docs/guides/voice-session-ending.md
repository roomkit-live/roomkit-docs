# Ending a Call

A call opened by voice has no natural end. The person walks away, and the
provider's connection stays open and billed. `SessionEnding` has the channel end
such a session by itself:

```python
from roomkit import RealtimeVoiceChannel
from roomkit.voice import SessionEnding

channel = RealtimeVoiceChannel(
    "voice",
    provider=provider,
    transport=transport,
    session_ending=SessionEnding(silence_seconds=20, max_duration_seconds=900),
)
```

`VoiceChannel` takes the same option. Without it, a channel ends no session by
itself.

| Condition | Ends the session |
|---|---|
| `silence_seconds` | once nobody has spoken for this long |
| `unanswered_seconds` | once the assistant has neither spoken nor worked for this long, though speech is heard |
| `max_duration_seconds` | this long after it started, whatever is happening |

Silence is counted from the end of the last words heard or played. It is not
counted while:

- the assistant prepares or says an answer;
- a tool, a reasoning delegation or a task delegated from the room runs;
- the person is heard speaking;
- the session is paused, or its provider reconnects.

A backend that the provider hosts (`HostedReasoning`) works out of RoomKit's
sight between its tool calls: only the start of its work counts. Give it a
`silence_seconds` longer than it takes to answer.

Set `unanswered_seconds` where a song or a television can be heard: its words
would otherwise hold the call open. It also ends the call of a person who
speaks for longer than this without an answer, so leave it out for dictation.

These delays are the call's, not the room's. The room's own timers
(`inactive_after_seconds`) pause a conversation that can stay open for days.

## Let the model hang up

Give the model a tool that calls `hang_up()`:

```python
async def handle_tool(name: str, arguments: dict) -> str:
    for session in channel.get_room_sessions(room_id):
        await channel.hang_up(session)
    return "Say goodbye in a few words. The call ends after that."
```

`hang_up()` returns at once, so the model reads the result and says goodbye. The
session ends with its voice: one second later at the earliest, `within` seconds
(5 by default) at the latest, or when the person speaks again.

`end_session()`, and `kit.leave()` for either channel, end a session at once.

## Know why a call ended

`voice_session_ended` carries a `reason` when the framework ended the session:
`silence`, `unanswered`, `max_duration` or `hang_up`. `session.end_reason` gives
the same value. There is none when the person, the transport or your code ended
it.

```python
@kit.on("voice_session_ended")
async def on_ended(event) -> None:
    print(event.data.get("reason", "ended by someone"))
```

## Example

`roomkit-examples/python/voice/assistants/voice_session_ending.py` runs both endings on the mock provider, with
no key and no microphone.
