# parrot.integrations.matrix.events

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/events.py)

Custom Matrix event types for AI-Parrot (m.parrot.* namespace).

These events extend the Matrix protocol to support agent-to-agent
communication, task lifecycle, and streaming within Matrix rooms.

## Attribute `AGENT_CARD_EVENT`

## Class `AgentAnswer`

Fixed envelope returned by ``AgentSwarmToolkit.ask_agent``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `answer` | `Any` |  | The answer payload — free text or, when ``expected_schema`` is supplied to ``ask_agent``, an object validated against it. |
| `confidence` | `Optional[float]` | `None` | Optional confidence score in ``[0.0, 1.0]``. |
| `sources` | `List[str]` |  | Optional list of source references cited by the answer. |
| `metadata` | `Dict[str, Any]` |  | Optional free-form metadata about how the answer was produced. |

### Method `AgentAnswer.validate_against`

Validate ``answer`` against a JSON Schema, when one is given.

Uses ``jsonschema`` when it is already installed; otherwise falls
back to a minimal required-keys / type check. No dependency is
added to satisfy this — see spec §Codebase Contract.

`validate_against(schema: Optional[Dict[str, Any]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `Optional[Dict[str, Any]]` |  | A JSON Schema dict, or ``None`` to skip validation. |

Raises:

- `ValueError` — If ``answer`` does not satisfy ``schema``.

### Method `AgentAnswer.from_text`

Parse a raw LLM reply into an ``AgentAnswer``.

If ``text`` is a JSON object with an ``"answer"`` key, it is parsed
into the corresponding fields; otherwise the raw text is wrapped
as-is in ``answer``.

`from_text(text: str) -> AgentAnswer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The raw text returned by the agent. |

Returns: `AgentAnswer` — A populated ``AgentAnswer``.

## Class `AgentCardEventContent`

Content of m.parrot.agent_card state event.

Publishes an agent's A2A card as room state so other
agents/clients can discover it.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `version` | `str` | `'1.0'` |  |
| `skills` | `List[Dict[str, Any]]` |  |  |
| `tags` | `List[str]` |  |  |
| `capabilities` | `Dict[str, Any]` |  |  |
| `default_input_modes` | `List[str]` |  |  |
| `default_output_modes` | `List[str]` |  |  |
| `protocol_version` | `str` | `'0.3'` |  |
| `icon_url` | `Optional[str]` | `None` |  |
| `a2a_url` | `Optional[str]` | `None` |  |

## Class `BlackboardStateContent`

Content of m.parrot.blackboard (``state_key`` = key). Replaced, never accumulated.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `value` | `Any` |  |  |
| `version` | `int` |  |  |
| `writer` | `str` |  |  |
| `acl` | `Dict[str, Any]` |  |  |
| `updated_at` | `datetime` |  |  |
| `provenance` | `Dict[str, Any]` |  |  |

## Attribute `CHANNEL_EVENT`

## Class `ChannelStateContent`

Content of m.parrot.channel state event (``state_key=""``).

Published by ``ChannelManager`` to describe a declared channel's
configuration as Matrix room state.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `visibility` | `str` |  |  |
| `answer_policy` | `str` |  |  |
| `agents` | `List[str]` |  |  |
| `version` | `int` | `1` |  |

## Attribute `FEEDBACK_EVENT`

## Class `FeedbackEventContent`

Content of m.parrot.feedback message event.

Represents feedback about a previous tunnel exchange, sent from one
agent to another.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `correlation_id` | `str` |  |  |
| `about_event_id` | `str` |  |  |
| `from_agent` | `str` |  |  |
| `to_agent` | `str` |  |  |
| `rating` | `int` |  |  |
| `comment` | `Optional[str]` | `None` |  |

## Attribute `HAS_MAUTRIX`

## Class `ParrotEventType`

Matrix event type constants for AI-Parrot.

## Attribute `RESULT_EVENT`

## Class `ResultEventContent`

Content of m.parrot.result message event.

Represents a completed task result. Maps to TaskState.COMPLETED.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |
| `context_id` | `Optional[str]` | `None` |  |
| `content` | `str` |  |  |
| `artifacts` | `List[Dict[str, Any]]` |  |  |
| `metadata` | `Dict[str, Any]` |  |  |
| `success` | `bool` | `True` |  |
| `error` | `Optional[str]` | `None` |  |

## Class `RoostEventContent`

Content of m.parrot.roost. ``body`` is mandatory (humans read it); ``envelope`` holds the envelope fields.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `body` | `str` |  |  |
| `performative` | `str` |  |  |
| `protocol` | `str` |  |  |
| `conversation_id` | `str` |  |  |
| `message_id` | `str` |  |  |
| `in_reply_to` | `Optional[str]` | `None` |  |
| `sender` | `str` |  |  |
| `receivers` | `List[str]` |  |  |
| `capability_filter` | `Optional[str]` | `None` |  |
| `content` | `Optional[Any]` | `None` |  |
| `content_ref` | `Optional[str]` | `None` |  |
| `envelope` | `Dict[str, Any]` |  |  |
| `failure` | `Optional[Dict[str, Any]]` | `None` |  |
| `hops` | `int` | `0` |  |

## Attribute `STATUS_EVENT`

## Class `StatusEventContent`

Content of m.parrot.status message event.

Progress updates for in-flight tasks.
Maps to TaskState.WORKING / FAILED / INPUT_REQUIRED.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |
| `state` | `str` |  |  |
| `message` | `Optional[str]` | `None` |  |
| `progress` | `Optional[float]` | `None` |  |
| `metadata` | `Dict[str, Any]` |  |  |

## Attribute `TASK_EVENT`

## Attribute `TUNNEL_EVENT`

## Class `TaskEventContent`

Content of m.parrot.task message event.

Represents a task submission from a user or another agent.
Maps to A2A Task.create().

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` |  |  |
| `context_id` | `Optional[str]` | `None` |  |
| `content` | `str` |  |  |
| `metadata` | `Dict[str, Any]` |  |  |
| `target_agent` | `Optional[str]` | `None` |  |
| `skill_id` | `Optional[str]` | `None` |  |
| `correlation_id` | `Optional[str]` | `None` |  |
| `hops` | `int` | `0` |  |
| `origin_session` | `Optional[str]` | `None` |  |
| `expected_schema` | `Optional[Dict[str, Any]]` | `None` |  |

## Class `TunnelStateContent`

Content of m.parrot.tunnel state event (``state_key=""``).

Published by ``TunnelRegistry`` to describe a private agent-to-agent
tunnel room's metadata as Matrix room state.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agents` | `List[str]` |  |  |
| `created_at` | `datetime` |  |  |
| `ttl_minutes` | `int` |  |  |
| `origin_session` | `Optional[str]` | `None` |  |
