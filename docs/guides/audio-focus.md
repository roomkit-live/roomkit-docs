# Audio Focus

A local voice session shares the machine's speakers and microphone with every
other application on it: the music the person was listening to, a video, a
notification. They talk over it, the microphone hears it, and the agent is heard
under it. A phone solves this with a transient audio focus: during a call, the
other apps are lowered, and they come back when it ends. Desktop systems offer
no such service.

`AudioFocus` is that service. roomkit decides **when** the others are lowered
and brought back; a `DuckingProvider` lowers them on its platform.

Normative reference: RFC Section 12.13.

## The shape

```python
from roomkit.voice import AudioFocus, AudioFocusConfig
from roomkit_providers.local_audio import LocalAudioBackend

focus = AudioFocus(MyDucking(), AudioFocusConfig(level_db=-15.0, fade_ms=300))
transport = LocalAudioBackend(audio_focus=focus)
```

That is the whole integration for a session. The transport requests the focus
under the session's id before it starts capturing, so the others are already
lower when the person speaks, and abandons it when the session ends: at its
disconnect, when opening it failed, and at the transport's close. Voice Channel
sessions (`connect`) and realtime sessions (`accept`) alike. A transport built
without `audio_focus` lowers nothing, which is the default.

The configuration is checked when it is built: a level outside -60 to 0 dB or a
fade outside 0 to 5000 ms raises `ValueError`.

## Holders

The focus is held while one **holder** at least holds it, and a holder is just
a name: a session's id, `"wake-word"`, your application's. The first request
lowers the others; a request while it is held calls nothing; the abandon of the
last holder brings them back. A holder that requests twice still holds it once.

That count is what makes a wake word sound right. The person says the phrase
and goes straight on with the request, before the session's transport has
opened. Request the focus as the phrase is detected, and abandon it once the
session holds it:

```python
wake = await listener.listen()
await focus.request("wake-word")               # lowered as the phrase ends
try:
    session = await channel.start_session(
        room_id, participant_id, connection=None,
        metadata=wake.session_metadata(),
    )
finally:
    await focus.abandon("wake-word")          # the session holds it now
```

The two holders overlap, so the sound never comes back in between.

## Failures are the provider's

A ducking provider can fail: a permission the person never granted, a system
that offers no way to do it. That never fails a session:

- a failed lowering makes `request()` return `False` and sets `focus.error`; the
  session goes on at the others' own level. The focus does not try again while
  it is held, and once every holder has left, the next request tries again;
- a failed restoring fails no `abandon()`: `lowered` becomes false, `error` says
  why, and the next request lowers again.

The focus calls its provider one call at a time. A request or an abandon made
during a call takes effect once it has returned: if the last holder leaves while
the others are being lowered, they come back as soon as the lowering is done.
A request whose caller is cancelled leaves no hold.

`close()` drops every holder, brings the others back, then closes the provider.
The focus belongs to your application: the transport's close leaves it open.

## When not to hold it

A session in which the agent joins a call the person takes part in through
another application (a meeting app, a softphone) should not hold the focus:
lowering the others would lower the call.

## Writing a provider

```python
from roomkit.voice import DuckingProvider


class MyDucking(DuckingProvider):
    async def lower(self, level_db: float, fade_ms: int) -> None:
        ...  # lower every other application's output to level_db

    async def restore(self, fade_ms: int) -> None:
        ...  # bring them back to their own level

    async def close(self) -> None:
        ...  # optional: release what it holds
```

A provider must:

- never lower the process the focus runs in: that output is the agent's voice;
- bring back what it lowered when the process ends without `restore()` or
  `close()` (a crash, a kill), relying on what the platform releases with the
  process, or recording the change before lowering and undoing it as it is next
  built;
- raise from `lower()` before it changes any output when it cannot lower the
  others, never silencing what it cannot play back lowered.

It should keep the others lowered when the system's output device changes, and
never change how a device it plays through is set up: a headset stays in its
listening profile.

## Testing

`MockDuckingProvider` records each call, and fails where it is told to:

```python
from roomkit.voice import AudioFocus, MockDuckingProvider

provider = MockDuckingProvider()
focus = AudioFocus(provider)

assert await focus.request("session")
await focus.abandon("session")
assert provider.calls == [("lower", -15.0, 300), ("restore", 300)]

refusing = AudioFocus(MockDuckingProvider(fail_lower=True))
assert not await refusing.request("session")
assert refusing.error == "mock lowering refused"
```
