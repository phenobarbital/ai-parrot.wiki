# parrot.observability.attributes

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/observability/attributes.py)

GenAI SemConv attribute builders and provider mapping.

FEAT-177 TASK-1229 — pure functions that map FEAT-176 lifecycle events to
OTel attribute dicts. This is the single point of update when OTel SemConv
renames an attribute or a new provider is added.

Spec §2 (Event → Span mapping) and §2 (Provider → gen_ai.system mapping).

## Alias `AfterClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AfterInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AfterToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AfterToolCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeClientCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeClientCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeInvokeEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeInvokeEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BeforeToolCallEvent`

Re-exported from [`parrot.core.events.lifecycle.events.BeforeToolCallEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ClientCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ClientCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `InvokeFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.InvokeFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `MessageAddedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.MessageAddedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Attribute `PROVIDER_TO_GEN_AI_SYSTEM`

Type: `dict[str, str]`

## Attribute `TENANT_ATTR`

## Alias `ToolCallFailedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ToolCallFailedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Attribute `UNKNOWN_TENANT`

## Function `build_after_client_attrs`

Build OTel attributes for ``AfterClientCallEvent`` (client child span end).

`build_after_client_attrs(event: AfterClientCallEvent, *, cost_usd: Optional[float] = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `AfterClientCallEvent` |  | The ``AfterClientCallEvent`` instance. |
| `cost_usd` | `Optional[float]` | `None` | Optional computed cost in USD from ``CostCalculator``. Omitted from attrs when ``None``. |

Returns: `dict[str, Any]` — Dict of GenAI SemConv + parrot-specific OTel attribute key-value pairs. Includes ``enduser.id`` and ``session.id`` when present.

## Function `build_after_invoke_attrs`

Build OTel attributes for ``AfterInvokeEvent`` (agent root span end).

`build_after_invoke_attrs(event: AfterInvokeEvent) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `AfterInvokeEvent` |  | The ``AfterInvokeEvent`` instance. |

Returns: `dict[str, Any]` — Dict of OTel attribute key-value pairs.

## Function `build_after_tool_attrs`

Build OTel attributes for ``AfterToolCallEvent`` (tool child span end).

`build_after_tool_attrs(event: AfterToolCallEvent) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `AfterToolCallEvent` |  | The ``AfterToolCallEvent`` instance. |

Returns: `dict[str, Any]` — Dict of parrot-specific OTel attribute key-value pairs.

## Function `build_before_client_attrs`

Build OTel attributes for ``BeforeClientCallEvent`` (client child span start).

Follows GenAI SemConv. Omits any field that is None.

`build_before_client_attrs(event: BeforeClientCallEvent) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `BeforeClientCallEvent` |  | The ``BeforeClientCallEvent`` instance. |

Returns: `dict[str, Any]` — Dict of GenAI SemConv + parrot-specific OTel attribute key-value pairs. Includes ``enduser.id`` and ``session.id`` when present for per-user usage tracking in OpenLIT.

## Function `build_before_invoke_attrs`

Build OTel attributes for ``BeforeInvokeEvent`` (agent root span start).

`build_before_invoke_attrs(event: BeforeInvokeEvent) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `BeforeInvokeEvent` |  | The ``BeforeInvokeEvent`` instance. |

Returns: `dict[str, Any]` — Dict of OTel attribute key-value pairs. Includes ``user_id`` and ``session_id`` when present — these are span attributes only, NEVER used in metric labels.

## Function `build_before_tool_attrs`

Build OTel attributes for ``BeforeToolCallEvent`` (tool child span start).

`build_before_tool_attrs(event: BeforeToolCallEvent) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `BeforeToolCallEvent` |  | The ``BeforeToolCallEvent`` instance. |

Returns: `dict[str, Any]` — Dict of parrot-specific OTel attribute key-value pairs.

## Function `build_client_failed_attrs`

Build OTel attributes for ``ClientCallFailedEvent`` (client error span end).

`build_client_failed_attrs(event: ClientCallFailedEvent) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `ClientCallFailedEvent` |  | The ``ClientCallFailedEvent`` instance. |

Returns: `dict[str, Any]` — Dict of OTel error + GenAI SemConv attribute key-value pairs. Includes ``enduser.id`` and ``session.id`` when present.

## Function `build_invoke_failed_attrs`

Build OTel attributes for ``InvokeFailedEvent`` (agent root span error end).

`build_invoke_failed_attrs(event: InvokeFailedEvent) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `InvokeFailedEvent` |  | The ``InvokeFailedEvent`` instance. |

Returns: `dict[str, Any]` — Dict of parrot-specific + OTel error attribute key-value pairs.

## Function `build_message_event_attrs`

Build OTel span-event attributes for ``MessageAddedEvent``.

These are attached as span *events* (not spans) to the active invoke span.

`build_message_event_attrs(event: MessageAddedEvent) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `MessageAddedEvent` |  | The ``MessageAddedEvent`` instance. |

Returns: `dict[str, Any]` — Dict of parrot-specific OTel attribute key-value pairs.

## Function `build_tool_failed_attrs`

Build OTel attributes for ``ToolCallFailedEvent`` (tool error span end).

`build_tool_failed_attrs(event: ToolCallFailedEvent) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `ToolCallFailedEvent` |  | The ``ToolCallFailedEvent`` instance. |

Returns: `dict[str, Any]` — Dict of parrot-specific + OTel error attribute key-value pairs.

## Attribute `logger`

## Function `resolve_gen_ai_system`

Resolve a ``client_name`` emitted on ``BeforeClientCallEvent`` to the
corresponding ``gen_ai.system`` OTel attribute value.

`resolve_gen_ai_system(client_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client_name` | `str` |  | Value from ``BeforeClientCallEvent.client_name``. |

Returns: `str` — The ``gen_ai.system`` value; falls back to the raw ``client_name`` and logs a one-time WARN for unknown providers.

## Function `tenant_label`

Return a bounded tenant label for OpenTelemetry signals.

`tenant_label(tenant: Optional[str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `Optional[str]` |  | The server-resolved tenant identifier, if available. |

Returns: `str` — The tenant identifier or the sentinel for unbound calls.
