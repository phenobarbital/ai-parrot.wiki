# parrot.core.events.lifecycle.events

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/core/events/lifecycle/events/__init__.py)

Re-exports for all concrete lifecycle event classes.

FEAT-176 — Lifecycle Events System.

Import any event class from this package for convenience:

    from parrot.core.events.lifecycle.events import BeforeInvokeEvent

SubscriberErrorEvent lives in meta.py (not here) because it is a
meta-level event emitted by the registry, not by domain code.

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.AfterClientCallEvent`](ref:parrot.core.events.lifecycle.events.client).

## Alias `AfterInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.invoke.AfterInvokeEvent`](ref:parrot.core.events.lifecycle.events.invoke).

## Alias `AfterToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.tool.AfterToolCallEvent`](ref:parrot.core.events.lifecycle.events.tool).

## Alias `AgentConfiguredEvent`

Re-exported from [`parrot.core.events.lifecycle.events.agent.AgentConfiguredEvent`](ref:parrot.core.events.lifecycle.events.agent).

## Alias `AgentInitializedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.agent.AgentInitializedEvent`](ref:parrot.core.events.lifecycle.events.agent).

## Alias `AgentStatusChangedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.agent.AgentStatusChangedEvent`](ref:parrot.core.events.lifecycle.events.agent).

## Alias `BeforeClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.BeforeClientCallEvent`](ref:parrot.core.events.lifecycle.events.client).

## Alias `BeforeInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.invoke.BeforeInvokeEvent`](ref:parrot.core.events.lifecycle.events.invoke).

## Alias `BeforeToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.tool.BeforeToolCallEvent`](ref:parrot.core.events.lifecycle.events.tool).

## Alias `CapabilityCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.capability.CapabilityCallEvent`](ref:parrot.core.events.lifecycle.events.capability).

## Alias `ClientCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.ClientCallFailedEvent`](ref:parrot.core.events.lifecycle.events.client).

## Alias `ClientRoundEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.ClientRoundEvent`](ref:parrot.core.events.lifecycle.events.client).

## Alias `ClientStreamChunkEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.ClientStreamChunkEvent`](ref:parrot.core.events.lifecycle.events.client).

## Alias `FlowCompletedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.FlowCompletedEvent`](ref:parrot.core.events.lifecycle.events.flow).

## Alias `FlowStartedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.FlowStartedEvent`](ref:parrot.core.events.lifecycle.events.flow).

## Alias `InvokeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.invoke.InvokeFailedEvent`](ref:parrot.core.events.lifecycle.events.invoke).

## Alias `MessageAddedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.message.MessageAddedEvent`](ref:parrot.core.events.lifecycle.events.message).

## Alias `NodeCompletedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.NodeCompletedEvent`](ref:parrot.core.events.lifecycle.events.flow).

## Alias `NodeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.NodeFailedEvent`](ref:parrot.core.events.lifecycle.events.flow).

## Alias `NodeSkippedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.NodeSkippedEvent`](ref:parrot.core.events.lifecycle.events.flow).

## Alias `NodeStartedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.flow.NodeStartedEvent`](ref:parrot.core.events.lifecycle.events.flow).

## Alias `PromptCacheAppliedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.PromptCacheAppliedEvent`](ref:parrot.core.events.lifecycle.events.client).

## Alias `PromptCacheSkippedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.client.PromptCacheSkippedEvent`](ref:parrot.core.events.lifecycle.events.client).

## Alias `Stage2CompactionNeededEvent`

Re-exported from [`parrot.core.events.lifecycle.events.memory.Stage2CompactionNeededEvent`](ref:parrot.core.events.lifecycle.events.memory).

## Alias `ToolCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.tool.ToolCallFailedEvent`](ref:parrot.core.events.lifecycle.events.tool).

## Alias `ToolManagerReadyEvent`

Re-exported from [`parrot.core.events.lifecycle.events.agent.ToolManagerReadyEvent`](ref:parrot.core.events.lifecycle.events.agent).
