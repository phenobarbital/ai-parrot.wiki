# parrot.human.manager

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/human/manager.py)

Central engine for human-in-the-loop interactions.

## Alias `ConsensusMode`

Re-exported from [`parrot.human.models.ConsensusMode`](API-Reference-parrot.human.models).

## Alias `ESCALATE_OPTION_KEY`

Re-exported from [`parrot.human.channels.base.ESCALATE_OPTION_KEY`](API-Reference-parrot.human.channels.base).

## Alias `EscalationActionType`

Re-exported from [`parrot.human.models.EscalationActionType`](API-Reference-parrot.human.models).

## Alias `EscalationPolicy`

Re-exported from [`parrot.human.models.EscalationPolicy`](API-Reference-parrot.human.models).

## Alias `HitlChainExhaustedEvent`

Re-exported from [`parrot.human.events.HitlChainExhaustedEvent`](API-Reference-parrot.human.events).

## Alias `HitlTierActionExecutedEvent`

Re-exported from [`parrot.human.events.HitlTierActionExecutedEvent`](API-Reference-parrot.human.events).

## Alias `HitlTierActionFailedEvent`

Re-exported from [`parrot.human.events.HitlTierActionFailedEvent`](API-Reference-parrot.human.events).

## Alias `HitlTierAdvancedEvent`

Re-exported from [`parrot.human.events.HitlTierAdvancedEvent`](API-Reference-parrot.human.events).

## Alias `HitlTierEnteredEvent`

Re-exported from [`parrot.human.events.HitlTierEnteredEvent`](API-Reference-parrot.human.events).

## Alias `HumanChannel`

Re-exported from [`parrot.human.channels.base.HumanChannel`](API-Reference-parrot.human.channels.base).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Class `HumanInteractionManager`

Orchestrates the full lifecycle of human interactions.

Responsibilities:
- Persist pending interactions in Redis
- Dispatch questions to the correct channel
- Receive and validate responses
- Apply consensus logic
- Handle timeouts and escalation
- Resolve the caller's future (long-polling) or trigger rehydration (suspend/resume)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `Optional[Dict[str, HumanChannel]]` | `None` |  |
| `redis_url` | `Optional[str]` | `None` |  |
| `reject_detector` | `Optional[RejectIntentDetector]` | `None` |  |
| `on_event` | `Optional[Callable[[str, Any], Awaitable[None]]]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `channels` | `Dict[str, HumanChannel]` |  |

### Method `HumanInteractionManager.register_policy`

Register an escalation policy by its ``policy_id``.

`register_policy(policy: EscalationPolicy) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `EscalationPolicy` |  |  |

### Method `HumanInteractionManager.set_action`

Set (or replace) the handler for *action_type*.

`set_action(action_type: EscalationActionType, action: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `action_type` | `EscalationActionType` |  |  |
| `action` | `Any` |  |  |

### Method `HumanInteractionManager.is_valid_respondent`

Check whether *respondent* is an intended recipient of the interaction.

Fails closed: returns ``False`` when the interaction cannot be loaded
from Redis, so a missing 404 check upstream cannot turn into an
authorisation bypass. Returns ``True`` only when the interaction exists
AND (target_humans is empty (open broadcast) OR respondent appears in
target_humans).

`is_valid_respondent(interaction_id: str, respondent: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | UUID of the pending interaction. |
| `respondent` | `str` |  | User identifier extracted from the authenticated session. |

Returns: `bool` — ``True`` if the respondent is authorised, ``False`` otherwise.

### Method `HumanInteractionManager.register_channel`

Register a communication channel.

`register_channel(name: str, channel: HumanChannel) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `channel` | `HumanChannel` |  |  |

### Method `HumanInteractionManager.startup`

Register response + cancel handlers on all channels.

`startup() -> None`

### Method `HumanInteractionManager.request_human_input`

Send an interaction and block until a result is available.

This is the synchronous (long-polling) entry point used by
``HumanTool`` and ``HumanDecisionNode`` when the human is
expected to respond within the timeout window.

IMPORTANT: The future must be registered BEFORE dispatching to
the channel.  Synchronous channels (e.g. CLIHumanChannel) block
on user input inside ``send_interaction`` and fire the response
callback inline — so the future must already exist for
``receive_response`` to resolve it.

`request_human_input(interaction: HumanInteraction, channel: str = 'telegram') -> InteractionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `HumanInteraction` |  |  |
| `channel` | `str` | `'telegram'` |  |

Returns: `InteractionResult`

### Method `HumanInteractionManager.register_and_send`

Register an interaction and return a Future.

Used by the HOT_THEN_SUSPEND strategy in HumanTool:
- The tool awaits the future with a short timeout (hot_wait)
- If the human responds quickly, the future resolves
- If not, the tool raises AgentSuspendException
- The future stays registered so receive_response can still
  resolve it (but if the agent is already suspended,
  rehydration kicks in instead)

`register_and_send(interaction: HumanInteraction, channel: str = 'telegram') -> asyncio.Future`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `HumanInteraction` |  |  |
| `channel` | `str` | `'telegram'` |  |

Returns: `asyncio.Future`

### Method `HumanInteractionManager.request_human_input_async`

Non-blocking variant that returns the interaction_id immediately.

The caller serialises its own state and resumes when the result
appears in Redis (via ``get_result`` or a pub/sub listener).

`request_human_input_async(interaction: HumanInteraction, channel: str = 'telegram', schedule_timeout: bool = True) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `HumanInteraction` |  | The :class:`HumanInteraction` to register. |
| `channel` | `str` | `'telegram'` | Channel name to dispatch the interaction on. |
| `schedule_timeout` | `bool` | `True` | When ``False`` the in-process :meth:`_handle_timeout` task is **not** created.  Pass ``False`` from the SUSPEND path (FEAT-204): the HTTP handler returns immediately after persisting state, so there is no running event loop to host a meaningful timeout task.  The interaction TTL in Redis provides the only expiry guarantee in that mode. |

Returns: `str`

### Method `HumanInteractionManager.get_result`

Poll Redis for a completed interaction result.

`get_result(interaction_id: str) -> Optional[InteractionResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  |  |

Returns: `Optional[InteractionResult]`

### Method `HumanInteractionManager.advance_chain`

Public entry point for advancing a tiered escalation chain.

Called by channels (reject button), the web HITL handler, and tests.
Loads the interaction from Redis, cancels any running timeout task,
and delegates to ``_escalate_to_next_tier`` with the given *cause*.

If the interaction is not found (expired or unknown id), the call
is silently ignored.

`advance_chain(interaction_id: str, cause: Literal['timeout', 'reject', 'business_hours_off', 'action_failed'] = 'timeout') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | UUID of the interaction to advance. |
| `cause` | `Literal['timeout', 'reject', 'business_hours_off', 'action_failed']` | `'timeout'` | Reason for advancing — used for logging and future event emission.  One of ``"timeout"``, ``"reject"``, ``"business_hours_off"``, ``"action_failed"``. |

### Method `HumanInteractionManager.receive_response`

Process an incoming human response.

1. Validate against interaction schema
2. Accumulate (load from Redis for crash safety)
3. Evaluate consensus
4. Resolve future or persist result for rehydration

`receive_response(response: HumanResponse) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `HumanResponse` |  |  |

### Method `HumanInteractionManager.cancel_pending`

Resolve a pending interaction with CANCELLED status.

Intended to be invoked by a channel when the human cancels the
interaction (e.g. ``/cancel`` command on Telegram, ✕ Cancel button).
Cancels the timeout task, resolves the pending Future so the
waiting ``ask_human`` call unblocks, persists the result, and —
in suspend/resume mode — publishes a rehydration event.

`cancel_pending(interaction_id: str, reason: str = 'user_cancelled') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | Id of the interaction to cancel. |
| `reason` | `str` | `'user_cancelled'` | Short marker stored in the result metadata. |

Returns: `bool` — True if a pending interaction was found and cancelled, False if there was nothing to cancel (already resolved, expired, or unknown id).

### Method `HumanInteractionManager.has_pending`

Return True if there is an active pending future for this interaction.

Provides a public interface to check pending state without callers
reaching into ``_pending_futures`` directly (Issue 10).

`has_pending(interaction_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | UUID of the interaction to check. |

Returns: `bool` — ``True`` when a non-done future exists for ``interaction_id``, ``False`` otherwise.

### Method `HumanInteractionManager.close`

Release resources.

`close() -> None`

## Alias `HumanResponse`

Re-exported from [`parrot.human.models.HumanResponse`](API-Reference-parrot.human.models).

## Alias `InteractionResult`

Re-exported from [`parrot.human.models.InteractionResult`](API-Reference-parrot.human.models).

## Alias `InteractionStatus`

Re-exported from [`parrot.human.models.InteractionStatus`](API-Reference-parrot.human.models).

## Alias `NotifyAction`

Re-exported from `parrot.human.actions.notify.NotifyAction`.

## Alias `RejectIntentDetector`

Re-exported from [`parrot.human.escalation_intent.RejectIntentDetector`](API-Reference-parrot.human.escalation_intent).

## Alias `Severity`

Re-exported from [`parrot.human.models.Severity`](API-Reference-parrot.human.models).

## Alias `TicketAction`

Re-exported from `parrot.human.actions.ticket.TicketAction`.

## Alias `TimeoutAction`

Re-exported from [`parrot.human.models.TimeoutAction`](API-Reference-parrot.human.models).
