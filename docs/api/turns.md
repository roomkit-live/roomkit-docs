# Turn Execution

Every turn of an intelligence channel runs through a turn backend (RFC
§10.6).

## Backend and Executor

::: roomkit.TurnBackend

::: roomkit.InMemoryTurnBackend

::: roomkit.DistributedTurnBackend

::: roomkit_providers.turns.RedisTurnBackend

::: roomkit.TurnExecutor

::: roomkit.TurnClient

::: roomkit.TurnTimeouts

::: roomkit.TurnLink

::: roomkit.ExecutorLink

## Channels held by their declaration

::: roomkit.ChannelDeclaration

::: roomkit.AgentIdentity

::: roomkit.DeclaredChannel

## Owner-served tools

::: roomkit.OwnerTools

::: roomkit.OwnerTool

## Reaching the room from a turn

::: roomkit.TurnHost

::: roomkit.current_turn_host

::: roomkit.RoomOwner

::: roomkit.RoomCall

::: roomkit.RoomPublication

::: roomkit.CommittedEvent

## Messages

::: roomkit.TurnRequest

::: roomkit.PreviousTurn

## Channel control

::: roomkit.RoomAttached

::: roomkit.RoomDetached

::: roomkit.ChannelCall

::: roomkit.ChannelResult

## Errors

::: roomkit.TurnLinkError

::: roomkit.RemoteTurnError

## Across processes: the two ports

::: roomkit.TurnBroker

::: roomkit.TurnInbox

::: roomkit.InboxEntry

::: roomkit.BrokerMessage

::: roomkit.TurnRegistry

::: roomkit.BeatWriter

::: roomkit.Beat

::: roomkit.RegistryView

::: roomkit.Beats

::: roomkit.InMemoryTurnBroker

::: roomkit.InMemoryTurnRegistry

::: roomkit.testing.check_turn_broker

::: roomkit.testing.check_turn_registry
