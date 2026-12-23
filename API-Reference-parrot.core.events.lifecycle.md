# parrot.core.events.lifecycle

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/core/events/lifecycle/__init__.py)

Lifecycle Events System — typed, frozen, observability-first events.

FEAT-176. Public API curation (TASK-1197).

FEAT-317: the lifecycle machinery (``TraceContext``, ``LifecycleEvent``,
``EventRegistry``, ``EventEmitterMixin``, etc.) was extracted to
``navigator_eventbus.lifecycle`` (FEAT-313). This module re-exports that
machinery alongside ai-parrot's own typed events (which stay local) and
built-in subscribers, preserving the public surface consumers rely on::

    from parrot.core.events.lifecycle import (
        EventRegistry, EventEmitterMixin, TraceContext,
        BeforeInvokeEvent, AfterInvokeEvent,
        scope,
    )

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AfterInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AfterToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterToolCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AgentConfiguredEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AgentConfiguredEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AgentInitializedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AgentInitializedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AgentStatusChangedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AgentStatusChangedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AsyncSubscriber`

Re-exported from `navigator_eventbus.lifecycle.registry.AsyncSubscriber`.

## Alias `BeforeClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeToolCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ClientCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ClientStreamChunkEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientStreamChunkEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `EventEmitterMixin`

Re-exported from `navigator_eventbus.lifecycle.mixin.EventEmitterMixin`.

## Alias `EventProvider`

Re-exported from `navigator_eventbus.lifecycle.provider.EventProvider`.

## Alias `EventRegistry`

Re-exported from `navigator_eventbus.lifecycle.registry.EventRegistry`.

## Alias `FlowCompletedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.FlowCompletedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `FlowStartedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.FlowStartedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `InvokeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.InvokeFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `LifecycleEvent`

Re-exported from `navigator_eventbus.lifecycle.base.LifecycleEvent`.

## Alias `LoggingSubscriber`

Re-exported from `navigator_eventbus.lifecycle.subscribers.logging.LoggingSubscriber`.

## Alias `MessageAddedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.MessageAddedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `NodeCompletedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.NodeCompletedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `NodeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.NodeFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `NodeSkippedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.NodeSkippedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `NodeStartedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.NodeStartedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `OpenTelemetrySubscriber`

Re-exported from [`parrot.core.events.lifecycle.subscribers.opentelemetry.OpenTelemetrySubscriber`](API-Reference-parrot.core.events.lifecycle.subscribers.opentelemetry).

## Alias `SubscriberErrorEvent`

Re-exported from `navigator_eventbus.lifecycle.meta.SubscriberErrorEvent`.

## Alias `TURN_SCOPE`

Re-exported from [`parrot.core.events.lifecycle.turn_scope.TURN_SCOPE`](API-Reference-parrot.core.events.lifecycle.turn_scope).

## Alias `ToolCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ToolCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ToolManagerReadyEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ToolManagerReadyEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `TraceContext`

Re-exported from `navigator_eventbus.lifecycle.trace.TraceContext`.

## Alias `WebhookSubscriber`

Re-exported from [`parrot.core.events.lifecycle.subscribers.webhook.WebhookSubscriber`](API-Reference-parrot.core.events.lifecycle.subscribers.webhook).

## Alias `get_global_registry`

Re-exported from `navigator_eventbus.lifecycle.global_registry.get_global_registry`.

## Alias `in_turn_scope`

Re-exported from [`parrot.core.events.lifecycle.turn_scope.in_turn_scope`](API-Reference-parrot.core.events.lifecycle.turn_scope).

## Alias `scope`

Re-exported from `navigator_eventbus.lifecycle.global_registry.scope`.
