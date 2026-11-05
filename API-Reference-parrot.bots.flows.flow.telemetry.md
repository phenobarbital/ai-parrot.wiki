# parrot.bots.flows.flow.telemetry

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/bots/flows/flow/telemetry.py)

FlowLifecycleAdapter — bridge AgentsFlow scheduler events to FEAT-176.

FEAT-176 Phase 1.5. Translates the scheduler's node-event channel
(``AgentsFlow(on_node_event=...)`` / ``add_node_event_listener``) into
typed :class:`LifecycleEvent` instances emitted on an
:class:`EventRegistry` — by default the process-wide global registry, so
every already-registered subscriber (OpenTelemetry, logging, webhook,
usage recorders) observes flow/node spans with zero extra wiring.

Trace identity:

- The run's root :class:`TraceContext` lives on ``FlowContext.trace_context``
  (created lazily here when the caller didn't seed one). Flow-level events
  carry the root span.
- Each node gets ONE child span, shared by its started/completed/failed
  events, so OTel subscribers can reconstruct the span tree
  (flow → node → client/tool calls made inside the node, which can read
  ``ctx.trace_context`` to parent their own spans).

Usage::

    flow = AgentsFlow("my-flow")
    flow.add_node_event_listener(FlowLifecycleAdapter())

## Class `FlowLifecycleAdapter`

Node-event listener that emits typed FEAT-176 lifecycle events.

Attach to an ``AgentsFlow`` via the constructor's ``on_node_event``
parameter or :meth:`AgentsFlow.add_node_event_listener`. The adapter is
synchronous (events are scheduled with ``EventRegistry.emit_nowait``)
and never raises — the engine additionally shields listeners.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `Optional[EventRegistry]` | `None` | Target ``EventRegistry``. ``None`` (default) resolves the process-wide global registry lazily on first event, matching the ``EventEmitterMixin`` default behaviour. |
