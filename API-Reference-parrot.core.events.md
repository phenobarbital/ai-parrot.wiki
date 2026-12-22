# parrot.core.events

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/core/events/__init__.py)

Event bus infrastructure for AI-Parrot.

The bus core (facade, backends, converters, DLQ, ingress, subscribers) has
been extracted to the standalone ``navigator-eventbus`` package (FEAT-312,
FEAT-317). This package no longer re-exports ``EventBus``/``Event``/
``EventPriority``/``EventSubscription`` — import them directly from
``navigator_eventbus``::

    from navigator_eventbus import EventBus, Event, EventPriority, EventSubscription

The lifecycle machinery and typed events that remain local to ai-parrot
live under ``parrot.core.events.lifecycle``.

## Submodules

- [`parrot.core.events.lifecycle`](API-Reference-parrot.core.events.lifecycle)
