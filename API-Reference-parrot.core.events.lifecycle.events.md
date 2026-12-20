# parrot.core.events.lifecycle.events

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/core/events/lifecycle/events/__init__.py)

Re-exports for all concrete lifecycle event classes.

FEAT-176 — Lifecycle Events System.

Import any event class from this package for convenience:

    from parrot.core.events.lifecycle.events import BeforeInvokeEvent

SubscriberErrorEvent lives in meta.py (not here) because it is a
meta-level event emitted by the registry, not by domain code.

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.AfterClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events.client).

## Alias `AfterInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.invoke.AfterInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events.invoke).

## Alias `AfterToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.tool.AfterToolCallEvent`](API-Reference-parrot.core.events.lifecycle.events.tool).

## Alias `AgentConfiguredEvent`

Re-exported from [`parrot.core.events.lifecycle.events.agent.AgentConfiguredEvent`](API-Reference-parrot.core.events.lifecycle.events.agent).

## Alias `AgentInitializedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.agent.AgentInitializedEvent`](API-Reference-parrot.core.events.lifecycle.events.agent).

## Alias `AgentStatusChangedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.agent.AgentStatusChangedEvent`](API-Reference-parrot.core.events.lifecycle.events.agent).

## Alias `BeforeClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.BeforeClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events.client).

## Alias `BeforeInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.invoke.BeforeInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events.invoke).

## Alias `BeforeToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.tool.BeforeToolCallEvent`](API-Reference-parrot.core.events.lifecycle.events.tool).

## Alias `CapabilityCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.capability.CapabilityCallEvent`](API-Reference-parrot.core.events.lifecycle.events.capability).

## Alias `ClientCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.ClientCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events.client).

## Alias `ClientRoundEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.ClientRoundEvent`](API-Reference-parrot.core.events.lifecycle.events.client).

## Alias `ClientStreamChunkEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.ClientStreamChunkEvent`](API-Reference-parrot.core.events.lifecycle.events.client).

## Alias `FlowCompletedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.FlowCompletedEvent`](API-Reference-parrot.core.events.lifecycle.events.flow).

## Alias `FlowStartedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.FlowStartedEvent`](API-Reference-parrot.core.events.lifecycle.events.flow).

## Alias `InvokeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.invoke.InvokeFailedEvent`](API-Reference-parrot.core.events.lifecycle.events.invoke).

## Alias `MessageAddedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.message.MessageAddedEvent`](API-Reference-parrot.core.events.lifecycle.events.message).

## Alias `NodeCompletedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.NodeCompletedEvent`](API-Reference-parrot.core.events.lifecycle.events.flow).

## Alias `NodeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.NodeFailedEvent`](API-Reference-parrot.core.events.lifecycle.events.flow).

## Alias `NodeSkippedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.NodeSkippedEvent`](API-Reference-parrot.core.events.lifecycle.events.flow).

## Alias `NodeStartedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.NodeStartedEvent`](API-Reference-parrot.core.events.lifecycle.events.flow).

## Alias `PromptCacheAppliedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.PromptCacheAppliedEvent`](API-Reference-parrot.core.events.lifecycle.events.client).

## Alias `PromptCacheSkippedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.PromptCacheSkippedEvent`](API-Reference-parrot.core.events.lifecycle.events.client).

## Alias `Stage2CompactionNeededEvent`

Re-exported from [`parrot.core.events.lifecycle.events.memory.Stage2CompactionNeededEvent`](API-Reference-parrot.core.events.lifecycle.events.memory).

## Alias `ToolCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.tool.ToolCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events.tool).

## Alias `ToolManagerReadyEvent`

Re-exported from [`parrot.core.events.lifecycle.events.agent.ToolManagerReadyEvent`](API-Reference-parrot.core.events.lifecycle.events.agent).

## Alias `TurnPerformanceEvent`

Re-exported from [`parrot.core.events.lifecycle.events.invoke.TurnPerformanceEvent`](API-Reference-parrot.core.events.lifecycle.events.invoke).
