# RoomKit for Rust

Use the [Rust SDK](https://github.com/roomkit-live/roomkit-rs/tree/v0.4.0)
to run a room in a Tokio application. This guide targets **0.4.0** and
**Rust 1.92 or newer**. You can try a text conversation, a call and a
conference locally without a model account, a camera or a microphone.

## Run a conversation

```sh
git clone https://github.com/roomkit-live/roomkit-examples.git
cd roomkit-examples/rust
cargo run --locked --example echo_room
```

The customer sends a simulated SMS. An echo agent replies in the room.
The example verifies the stored events and checks what the customer
received. To see how a hook can change or block a message before delivery,
run `cargo run --locked --example hook_moderation` in the same directory.

## Start an application

Run `cargo new --edition 2024 first-room` and open `first-room/Cargo.toml`.
Replace the empty dependencies section with the following.

```toml
[dependencies]
roomkit = { git = "https://github.com/roomkit-live/roomkit-rs", tag = "v0.4.0" }
tokio = { version = "1", features = ["macros", "rt"] }
```

Replace `src/main.rs` with this program.

```rust
use roomkit::model::{ChannelId, ChannelType, InboundMessage, TextContent};
use roomkit::testing::{EchoAgent, EchoAgentOptions, RecordingTransport};
use roomkit::{ProcessInboundOptions, RoomKit};

#[tokio::main(flavor = "current_thread")]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let kit = RoomKit::new(Default::default());
    let sms = RecordingTransport::new(ChannelId::new("sms")?, ChannelType::SMS, Default::default());
    let agent = EchoAgent::new(ChannelId::new("agent")?, "Echo: ", EchoAgentOptions { quote: true });
    kit.register_channel(sms.clone())?;
    kit.register_channel(agent.clone())?;

    let room = kit.create_room(Default::default()).await?;
    kit.attach_channel(&room.id, sms.channel_id(), Default::default()).await?;
    kit.attach_channel(&room.id, agent.channel_id(), Default::default()).await?;

    let message = InboundMessage::new(
        sms.channel_id().clone(), "+15551234567", TextContent::new("Hello"),
    );
    let options = ProcessInboundOptions {
        room_id: Some(room.id.clone()),
        ..Default::default()
    };
    kit.process_inbound(message, options).await?;
    assert_eq!(sms.texts(), ["Echo: Hello"]);
    println!("{}", sms.texts()[0]);
    kit.close().await?;
    Ok(())
}
```

Run `cargo run` in `first-room`. The program prints `Echo: Hello`.
`register_channel` makes a channel available to the application.
`attach_channel` connects that channel to one room. The explicit room ID
in `ProcessInboundOptions` selects the destination even if another room
shares the same transport. The final assertion checks the outbound message.

## Choose a media path

Run these examples from `roomkit-examples/rust/`. Each one uses local fixtures.

| Goal | Command | What changes in a real application |
| --- | --- | --- |
| Exchange live audio with a model | `cargo run --locked --example realtime_mock` | Provide a realtime transport and a speech-to-speech model. |
| Detect a spoken utterance | `cargo run --locked --example realtime_capture` | Supply microphone frames and choose an audio pipeline. |
| Record a conversation | `cargo run --locked --example room_recording` | Supply a recorder and configure consent and storage. |
| Bring a bot into a meeting | `cargo run --locked --example conference_quickstart` | Connect a conference service and return each access credential privately. |
| Process pixels before delivery | `cargo run --locked --example video_pipeline` | Attach a camera backend, then add transforms and filters. |
| Join a call with optional video | `cargo run --locked --example audio_video` | Bind the voice session and video track for the same participant. |

For a voice assistant with separate speech recognition, reasoning and
synthesis, use `VoiceChannel` with a voice backend, STT and TTS. For a model
that consumes and produces audio directly, use
`roomkit_realtime::RealtimeVoiceChannel`. Both support `join` and `leave`.

Conference audio can follow two paths at once. A shared model hears the
mix. Per-track recognition retains who said what. Choose a single sender
for bot audio, either the realtime model or a speech synthesizer.

A video media tap sees the output of the pipeline. For example, put an
object detector before a censor filter and a watermark after it. The
watermark remains visible on black frames. A missed detection can still
leave a frame visible. Give each room its own subtitle filter and select
that room's transcripts with `room_id`.

## Add a provider

The SDK repository contains the runtime, in-memory store, contracts and test
doubles. [roomkit-providers](https://github.com/roomkit-live/roomkit-providers)
contains model clients, device access, codecs, rendering, SQLite, PostgreSQL,
Redis and OpenTelemetry.

Keep the first example's room history in a SQLite file by changing its
dependencies to the following compatible pair.

```toml
[dependencies]
roomkit = { git = "https://github.com/roomkit-live/roomkit-rs", rev = "94387b80aa5d3118400e2b6ce460ac549dc89955" }
roomkit-providers-sqlite = { git = "https://github.com/roomkit-live/roomkit-providers", rev = "f8391ffd5e098cd06f3f454d34bafbe39c197e62" }
tokio = { version = "1", features = ["macros", "rt"] }
```

Replace the line that creates `kit` in `main`.

```rust
let store = roomkit_providers_sqlite::SqliteStore::new(
    roomkit_providers_sqlite::SqliteStoreOptions {
        path: "first-room.sqlite".into(),
    },
);
let kit = RoomKit::new(roomkit::RoomKitOptions::with_store(store));
```

Run `cargo run` again. The reply stays the same and the store creates
`first-room.sqlite` in the working directory. The provider's
[SQLite example](https://github.com/roomkit-live/roomkit-providers/blob/f8391ffd5e098cd06f3f454d34bafbe39c197e62/crates/roomkit-providers-sqlite/examples/room_on_sqlite.rs)
shows how to reopen the same conversation by room ID.

When upgrading either repository, check the dependency graph.

1. Choose a revision of the provider repository and open its root
   [Cargo.toml](https://github.com/roomkit-live/roomkit-providers/blob/main/Cargo.toml).
2. Copy the engine's exact Git URL and `rev` into every direct RoomKit SDK
   dependency. Replace the `tag` from the standalone example. Pin provider
   crates to the provider repository's own revision.
3. Run `cargo tree -d`. If two copies of `roomkit` appear, compare the Git
   references. Cargo can treat two spellings of the same source as distinct
   types. Commit the application's `Cargo.lock`.

Provider features may raise the minimum Rust version or need system libraries.
Check the selected crate's README before building for a device.

## Coming from Python

| Python | Rust |
| --- | --- |
| `RoomKit()` | `RoomKit::new(Default::default())` |
| `await kit.create_room()` | `kit.create_room(Default::default()).await?` |
| Keyword arguments | An options struct, often with `..Default::default()` |
| `AIChannel` | `roomkit_ai::AiChannel` |
| `VoiceChannel` and `VideoChannel` | `roomkit::VoiceChannel` and `roomkit::VideoChannel` |
| Exceptions | A `Result` and the `?` operator to propagate errors |

The two SDKs share a [specification](https://github.com/roomkit-live/roomkit-specs)
and conformance scenarios. Check the
[API mapping](https://github.com/roomkit-live/roomkit-rs/blob/v0.4.0/api/PYTHON_API.md)
for language-specific forms. Provider availability differs between SDKs.

To browse the Rust API locally, run
`cargo doc --locked --workspace --no-deps --open` in the checkout.
For changes to stores, tool results and event data, see the
[0.3 to 0.4 migration guide](https://github.com/roomkit-live/roomkit-rs/blob/v0.4.0/CHANGELOG.md#upgrading-from-030).
