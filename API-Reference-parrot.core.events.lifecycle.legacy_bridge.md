# parrot.core.events.lifecycle.legacy_bridge

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/core/events/lifecycle/legacy_bridge.py)

_LegacyEventBridge — routes new typed events back to legacy _listeners callbacks.

FEAT-176 — Lifecycle Events System.

AbstractBot's legacy API (``add_event_listener`` / ``_trigger_event``) is preserved
by registering a ``_LegacyEventBridge`` subscriber during ``__init__``.  When
an ``AgentStatusChangedEvent`` is dispatched on the bot's ``EventRegistry``, the
bridge invokes every callback stored in ``self._listeners[EVENT_STATUS_CHANGED]``.

This ensures that code written against the legacy string-keyed event system
continues to work unchanged, while new code can subscribe to typed events directly.

## Alias `AgentStatusChangedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AgentStatusChangedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Attribute `logger`
