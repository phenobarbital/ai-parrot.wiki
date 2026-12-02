# parrot.autonomous.evb

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/autonomous/evb.py)

Backward-compatible re-export of EventBus from the canonical location.

FEAT-317: the EventBus implementation now lives in the standalone
``navigator-eventbus`` package. This module is kept for backward
compatibility with existing code that imports from
``parrot.autonomous.evb``.

## Alias `Event`

Re-exported from `navigator_eventbus.evb.Event`.

## Alias `EventBus`

Re-exported from `navigator_eventbus.evb.EventBus`.

## Alias `EventPriority`

Re-exported from `navigator_eventbus.evb.EventPriority`.

## Alias `EventSubscription`

Re-exported from `navigator_eventbus.evb.EventSubscription`.
