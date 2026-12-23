# Orchestration

Multi-agent orchestration for complex conversational workflows. See the [Multi-Agent Orchestration guide](../guides/orchestration.md) for usage examples.

## Strategies

::: roomkit.orchestration.Orchestration

::: roomkit.orchestration.strategies.Pipeline

::: roomkit.orchestration.strategies.Swarm

::: roomkit.orchestration.strategies.supervisor.Supervisor

::: roomkit.orchestration.strategies.Loop

::: roomkit.orchestration.strategies.discussion.Discussion

## Discussion's speak queue

::: roomkit.orchestration.SpeakQueue

::: roomkit.orchestration.SpeakQueueChange

::: roomkit.orchestration.SpeakQueueEvent

## Discussion's dispatch policy

::: roomkit.orchestration.DispatchPolicy

::: roomkit.orchestration.DispatchTurn

::: roomkit.orchestration.DispatchCandidate

::: roomkit.orchestration.DispatchDecision

::: roomkit.orchestration.DispatchDecisionEvent

::: roomkit.orchestration.ClassifierDispatchPolicy

::: roomkit.orchestration.MockDispatchPolicy

## Agents

::: roomkit.Agent

::: roomkit.orchestration.ConversationRouter

::: roomkit.orchestration.RoutingRule

::: roomkit.orchestration.RoutingConditions

## Conversation State

::: roomkit.orchestration.ConversationState

::: roomkit.orchestration.ConversationPhase

::: roomkit.orchestration.PhaseTransition

::: roomkit.orchestration.get_conversation_state

::: roomkit.orchestration.set_conversation_state

::: roomkit.orchestration.save_conversation_state

## Pipeline

::: roomkit.orchestration.ConversationPipeline

::: roomkit.orchestration.PipelineStage

## Handoff

::: roomkit.orchestration.HANDOFF_TOOL

::: roomkit.orchestration.build_handoff_tool

::: roomkit.orchestration.HandoffHandler

::: roomkit.orchestration.HandoffRequest

::: roomkit.orchestration.HandoffResult

::: roomkit.orchestration.HandoffMemoryProvider

::: roomkit.orchestration.setup_handoff

## Structured results

Delegated workers can hand their result back through the `submit_result` tool
instead of a free-text message scraped from the room — a forced, parseable
handoff. See [Structured results](../guides/agent-delegation.md#structured-results)
in the Agent Delegation guide. Enabled per call via
`kit.delegate(require_structured_result=True)`, and used internally by the
supervised sequential flow.

`kit.delegate(result_tool=...)` forces another tool than `submit_result`, by
passing a `ResultTool`: the supervised flow's verdict comes back through
`submit_verdict` this way. The capture is scoped to the child room, so two
delegations to the same agent at once never read each other's result.

::: roomkit.orchestration.ResultTool

::: roomkit.orchestration.MissingResult

::: roomkit.orchestration.SUBMIT_RESULT

## Status bus

See the [status bus guide](../guides/status-bus.md) for sharing events across processes.

::: roomkit.orchestration.StatusBus

::: roomkit.orchestration.StatusBackend

::: roomkit.orchestration.InMemoryStatusBackend

::: roomkit_providers.orchestration.RedisStatusBackend
