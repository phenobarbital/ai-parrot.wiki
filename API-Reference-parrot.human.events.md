# parrot.human.events

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/human/events.py)

Structured event models for HITL multi-tier escalation tier transitions.

Provides Pydantic event models emitted by :class:`~parrot.human.manager.HumanInteractionManager`
on every tier-transition decision.  Subscribers register via the
``on_event`` constructor kwarg on the manager.

Design decision (TASK-1280): the **hook pattern** was chosen over
``EventEmitterMixin`` inheritance.  The existing ``EventRegistry.emit()``
expects a ``LifecycleEvent`` (frozen dataclass) with ``TraceContext``,
``source_type``, etc. — a different base type than the Pydantic models
specified here.  Wiring the manager into that hierarchy would require
non-trivial MRO changes and couples HITL to the lifecycle-events
infrastructure unnecessarily.  The ``on_event`` hook is simpler, test-friendly,
and keeps HITL self-contained.

Event name strings use dot-namespaced convention:
- ``"hitl.tier.entered"``   — ``HitlTierEnteredEvent``
- ``"hitl.tier.advanced"``  — ``HitlTierAdvancedEvent``
- ``"hitl.tier.action_executed"`` — ``HitlTierActionExecutedEvent``
- ``"hitl.tier.action_failed"``   — ``HitlTierActionFailedEvent``
- ``"hitl.chain.exhausted"`` — ``HitlChainExhaustedEvent``

FEAT-194 — TASK-1280

## Class `HitlChainExhaustedEvent`

Emitted when the escalation chain terminates after exhausting all tiers.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event_name` | `Literal['hitl.chain.exhausted']` | `'hitl.chain.exhausted'` |  |
| `interaction_id` | `str` |  | UUID of the interaction. |
| `policy_id` | `Optional[str]` | `None` | Escalation policy identifier. |
| `timestamp` | `datetime` |  | UTC datetime of the event. |

## Class `HitlTierActionExecutedEvent`

Emitted after a NOTIFY or TICKET action completes successfully.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event_name` | `Literal['hitl.tier.action_executed']` | `'hitl.tier.action_executed'` |  |
| `interaction_id` | `str` |  | UUID of the interaction. |
| `policy_id` | `Optional[str]` | `None` | Escalation policy identifier. |
| `tier_level` | `int` |  | Tier level on which the action ran. |
| `kind` | `str` |  | The action kind (e.g. ``"email"``, ``"zammad"``, ``"webhook"``), taken from ``action_metadata.get("kind")``. |
| `action_metadata` | `Dict[str, Any]` |  | The raw result dict returned by the action backend (may contain message, ticket_id, url, etc.). |
| `timestamp` | `datetime` |  | UTC datetime of the event. |

## Class `HitlTierActionFailedEvent`

Emitted when an action raises an exception or returns ``error=True``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event_name` | `Literal['hitl.tier.action_failed']` | `'hitl.tier.action_failed'` |  |
| `interaction_id` | `str` |  | UUID of the interaction. |
| `policy_id` | `Optional[str]` | `None` | Escalation policy identifier. |
| `tier_level` | `int` |  | Tier level on which the action failed. |
| `kind` | `str` |  | The action kind that failed. |
| `reason` | `str` |  | Human-readable failure description. |
| `timestamp` | `datetime` |  | UTC datetime of the event. |

## Class `HitlTierAdvancedEvent`

Emitted when the escalation cursor moves from one tier to another.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event_name` | `Literal['hitl.tier.advanced']` | `'hitl.tier.advanced'` |  |
| `interaction_id` | `str` |  | UUID of the interaction being escalated. |
| `policy_id` | `Optional[str]` | `None` | Identifier of the escalation policy in use. |
| `from_level` | `int` |  | The tier level being left. |
| `to_level` | `int` |  | The tier level being entered. |
| `cause` | `str` |  | Why the advance happened — ``"timeout"``, ``"reject"``, ``"business_hours_off"``, or ``"action_failed"``. |
| `timestamp` | `datetime` |  | UTC datetime of the event. |

## Class `HitlTierEnteredEvent`

Emitted when the escalation cursor enters a tier for the first time.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event_name` | `Literal['hitl.tier.entered']` | `'hitl.tier.entered'` |  |
| `interaction_id` | `str` |  | UUID of the interaction being escalated. |
| `policy_id` | `Optional[str]` | `None` | Identifier of the escalation policy in use. |
| `tier_level` | `int` |  | The tier level being entered (1-based). |
| `cause` | `str` |  | What triggered the entry — ``"initial"`` when the manager first resolves the policy; ``"timeout"``, ``"reject"``, ``"business_hours_off"``, or ``"action_failed"`` on subsequent advances. |
| `timestamp` | `datetime` |  | UTC datetime of the event. |
