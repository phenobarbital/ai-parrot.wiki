# parrot.integrations.slack.devloop.actions

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/slack/devloop/actions.py)

Block actions, modal submissions, thread-reply interceptor and identity resolver (FEAT-555 M11).

## Alias `DevLoopDispatchService`

Re-exported from [`parrot.integrations.devloop.service.DevLoopDispatchService`](API-Reference-parrot.integrations.devloop.service).

## Alias `NotRunOwnerError`

Re-exported from [`parrot.integrations.devloop.models.NotRunOwnerError`](API-Reference-parrot.integrations.devloop.models).

## Alias `Requester`

Re-exported from [`parrot.integrations.devloop.models.Requester`](API-Reference-parrot.integrations.devloop.models).

## Alias `RunNotFoundError`

Re-exported from [`parrot.integrations.devloop.models.RunNotFoundError`](API-Reference-parrot.integrations.devloop.models).

## Alias `SlackAgentWrapper`

Re-exported from [`parrot.integrations.slack.wrapper.SlackAgentWrapper`](API-Reference-parrot.integrations.slack.wrapper).

## Alias `SlackDevLoopTransport`

Re-exported from [`parrot.integrations.slack.devloop.transport.SlackDevLoopTransport`](API-Reference-parrot.integrations.slack.devloop.transport).

## Class `SlackIdentityResolver`

identity_resolver for the service (spec Q3).

Maps the initiator's Slack email (``users.info``) to a Jira accountId
via the toolkit; ``("", "")`` when no email is available, letting the
service fall back to ``bootstrap.default_identities()``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `SlackAgentWrapper` |  |  |
| `jira_toolkit` | `Any` | `None` |  |
| `ttl_seconds` | `float` | `3600.0` |  |

## Attribute `THREAD_ANSWER_RE`

## Alias `blocks`

Re-exported from [`parrot.integrations.slack.devloop.blocks`](API-Reference-parrot.integrations.slack.devloop).

## Function `handle_answers_submission`

``modal:devloop_answers`` submission.

Extracts ``{question: answer}`` for non-empty inputs and calls
``service.answer_gate``; an empty submission (or a gate the service
rejects as ``answers_required``) returns a Slack ``errors`` response.

`handle_answers_submission(payload: Dict[str, Any], *, service: DevLoopDispatchService, transport: SlackDevLoopTransport) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Dict[str, Any]` |  | The ``view_submission`` payload. |
| `service` | `DevLoopDispatchService` |  | The channel-neutral dispatch service. |
| `transport` | `SlackDevLoopTransport` |  | The Slack transport bound to the wrapper. |

Returns: `Optional[Dict[str, Any]]` — A Slack ``response_action`` dict on validation failure, else ``None``.

## Function `handle_block_action`

Route ``devloop_<verb>:<suffix>`` actions; ownership errors become ephemeral notices via response_url.

`handle_block_action(payload: Dict[str, Any], action: Dict[str, Any], *, service: DevLoopDispatchService, transport: SlackDevLoopTransport) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Dict[str, Any]` |  | The full ``block_actions`` payload. |
| `action` | `Dict[str, Any]` |  | The specific action element that was clicked. |
| `service` | `DevLoopDispatchService` |  | The channel-neutral dispatch service. |
| `transport` | `SlackDevLoopTransport` |  | The Slack transport bound to the wrapper. |

## Function `handle_edit_submission`

``modal:devloop_edit`` submission.

Calls ``service.confirm(pending_id, requester, overrides)``;
validation errors map to a Slack ``errors`` response keyed by field id.

`handle_edit_submission(payload: Dict[str, Any], *, service: DevLoopDispatchService, transport: SlackDevLoopTransport) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Dict[str, Any]` |  | The ``view_submission`` payload. |
| `service` | `DevLoopDispatchService` |  | The channel-neutral dispatch service. |
| `transport` | `SlackDevLoopTransport` |  | The Slack transport bound to the wrapper. |

Returns: `Optional[Dict[str, Any]]` — A Slack ``response_action`` dict on validation failure, else ``None``.

## Attribute `logger`

## Function `thread_answer_interceptor`

True (consumed) iff ``event`` is a reply in a known run thread.

Owner + pending ``open_questions`` gate + ≥1 valid ``N:`` line ⇒
``answer_gate``; otherwise an ephemeral hint via ``chat.postEphemeral``
(there is no ``response_url`` for events). A run-thread message is
*always* consumed, even when it is not a valid answer (spec §7: never
forwarded to the LLM).

`thread_answer_interceptor(event: Dict[str, Any], *, service: DevLoopDispatchService, transport: SlackDevLoopTransport) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Dict[str, Any]` |  | The raw Slack message event dict. |
| `service` | `DevLoopDispatchService` |  | The channel-neutral dispatch service. |
| `transport` | `SlackDevLoopTransport` |  | The Slack transport bound to the wrapper. |

Returns: `bool` — ``True`` when the event belonged to a known run thread.
