# parrot.human.events

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/human/events.py)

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
- ``"hitl.tier.decided"`` — ``HitlTierEvent`` (``kind`` ``approved`` / ``rejected``)
- ``"hitl.interaction.cancelled"`` — ``HitlTierEvent`` (``kind`` ``cancelled``)
- ``"hitl.tier.commented"`` — ``HitlTierEvent`` (``kind`` ``commented``): a comment attached after the decision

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

## Attribute `HitlEventName`

## Class `HitlLifecycleEvent`

Immutable version-1 lifecycle evidence with validated audit metadata.

Event payloads retain only explicitly modeled fields and a small allowlist of
JSON-safe detail fields. This keeps provider credentials and raw channel
metadata out of durable evidence.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `event_id` | `str` |  |  |
| `event_name` | `HitlEventName` |  |  |
| `schema_version` | `Literal[1]` | `1` |  |
| `occurred_at` | `datetime` |  |  |
| `captured_at` | `datetime \| None` | `None` |  |
| `correlation_id` | `str` |  |  |
| `interaction_id` | `str \| None` | `None` |  |
| `sequence` | `int` | `0` |  |
| `source_message_id` | `str \| None` | `None` |  |
| `causation_id` | `str \| None` | `None` |  |
| `policy_id` | `str \| None` | `None` |  |
| `tier_level` | `int \| None` | `None` |  |
| `tier_name` | `str \| None` | `None` |  |
| `actor_kind` | `Literal['human', 'system', 'agent', 'unknown']` |  |  |
| `actor_id` | `str \| None` | `None` |  |
| `originator` | `str \| None` | `None` |  |
| `source_agent` | `str \| None` | `None` |  |
| `source_flow` | `str \| None` | `None` |  |
| `source_node` | `str \| None` | `None` |  |
| `session_id` | `str \| None` | `None` |  |
| `channel` | `str \| None` | `None` |  |
| `recipient` | `str \| None` | `None` |  |
| `response_id` | `str \| None` | `None` |  |
| `delivery_id` | `str \| None` | `None` |  |
| `from_level` | `int \| None` | `None` |  |
| `to_level` | `int \| None` | `None` |  |
| `cause` | `str \| None` | `None` |  |
| `value` | `JsonValue` | `None` |  |
| `details` | `dict[str, JsonValue]` |  |  |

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
| `cause` | `str` |  | What triggered the entry — ``"start"`` when the manager first resolves the policy; ``"timeout"``, ``"reject"``, ``"business_hours_off"``, or ``"action_failed"`` on subsequent advances. |
| `timestamp` | `datetime` |  | UTC datetime of the event. |

## Class `HitlTierEvent`

One tier transition, as delivered to a tier/policy ``on_event`` callback.

``tier_level`` is the level the transition happened on (0 when no tier applies).
``respondent`` and ``value`` are set for ``approved`` / ``rejected`` only.
``cause`` carries the manager's cause string for ``entered`` / ``advanced`` /
``escalated`` / ``timeout``; ``action_metadata`` is set for ``action_executed``
and carries ``{"reason": ...}`` for ``action_failed`` and ``cancelled``.
``comment`` / ``comment_missing`` describe the deciding response, while ``comments`` contains every vote.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `TierEventKind` |  |  |
| `interaction_id` | `str` |  |  |
| `policy_id` | `Optional[str]` | `None` |  |
| `tier_level` | `int` | `0` |  |
| `tier_name` | `Optional[str]` | `None` |  |
| `cause` | `Optional[str]` | `None` |  |
| `respondent` | `Optional[str]` | `None` |  |
| `value` | `Any` | `None` |  |
| `originator` | `Optional[str]` | `None` |  |
| `source_agent` | `Optional[str]` | `None` |  |
| `question` | `Optional[str]` | `None` |  |
| `action_metadata` | `Dict[str, Any]` |  |  |
| `comment` | `Optional[str]` | `None` | approved/rejected: the decider's comment; commented: the amended comment. |
| `comment_missing` | `bool` | `False` | True when the decision required a comment and none was given (soft enforcement). |
| `comments` | `List[ResponseComment]` |  | approved/rejected: every accumulated vote; commented: the amended vote only. |
| `timestamp` | `datetime` |  |  |

## Attribute `TierCallback`

Async callable attached to a tier or policy; receives one :class:`HitlTierEvent`.

## Attribute `TierEventKind`
