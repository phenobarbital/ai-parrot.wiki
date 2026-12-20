# parrot.integrations.devloop.transport

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/devloop/transport.py)

Transport protocol the dispatch service renders through (spec §3 Module 8).

## Class `DevLoopTransport`

Channel adapter contract.

Every method is best-effort: the service logs failures and never lets
them reach the run.

### Method `DevLoopTransport.post_confirm`

Post the confirm card (both kinds, Q1); return its message id.

`post_confirm(pending_id: str, kind: RequestType, fields: Dict[str, str], requester: Requester, channel_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pending_id` | `str` |  |  |
| `kind` | `RequestType` |  |  |
| `fields` | `Dict[str, str]` |  |  |
| `requester` | `Requester` |  |  |
| `channel_id` | `str` |  |  |

Returns: `str`

### Method `DevLoopTransport.update_confirm`

Edit the confirm card after confirm/discard/expiry.

`update_confirm(pending_id: str, outcome: str, record: Optional[RunRecord]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pending_id` | `str` |  |  |
| `outcome` | `str` |  |  |
| `record` | `Optional[RunRecord]` |  |  |

### Method `DevLoopTransport.post_run_dispatched`

Post the public thread root; return its message id (Slack ``ts``).

`post_run_dispatched(record: RunRecord) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `RunRecord` |  |  |

Returns: `str`

### Method `DevLoopTransport.post_run_started`

Announce the child is up (handshake received).

`post_run_started(record: RunRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `RunRecord` |  |  |

### Method `DevLoopTransport.post_spawn_failed`

Announce a child that failed before its handshake.

`post_spawn_failed(record: RunRecord, error: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `RunRecord` |  |  |
| `error` | `str` |  |  |

### Method `DevLoopTransport.post_gate`

Post a new gate card.

`post_gate(record: RunRecord, gate: GateView) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `RunRecord` |  |  |
| `gate` | `GateView` |  |  |

### Method `DevLoopTransport.update_gate`

Edit a gate card after it resolves or expires.

`update_gate(record: RunRecord, gate: GateView) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `RunRecord` |  |  |
| `gate` | `GateView` |  |  |

### Method `DevLoopTransport.update_status`

Update the live node-status card (M13); no-op by default.

`update_status(record: RunRecord, state: Dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `RunRecord` |  |  |
| `state` | `Dict[str, Any]` |  |  |

### Method `DevLoopTransport.post_terminal`

Post the terminal summary.

`post_terminal(record: RunRecord, event: RunEvent) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `RunRecord` |  |  |
| `event` | `RunEvent` |  |  |

## Alias `GateView`

Re-exported from [`parrot.integrations.devloop.models.GateView`](API-Reference-parrot.integrations.devloop.models).

## Class `NullTransport`

Logs every call; returns synthetic ids. Used by tests and headless/CLI callers.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `calls` | `list` |  |

### Method `NullTransport.post_confirm`

`post_confirm(pending_id, kind, fields, requester, channel_id) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pending_id` |  |  |  |
| `kind` |  |  |  |
| `fields` |  |  |  |
| `requester` |  |  |  |
| `channel_id` |  |  |  |

Returns: `str`

### Method `NullTransport.update_confirm`

`update_confirm(pending_id, outcome, record) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pending_id` |  |  |  |
| `outcome` |  |  |  |
| `record` |  |  |  |

### Method `NullTransport.post_run_dispatched`

`post_run_dispatched(record) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` |  |  |  |

Returns: `str`

### Method `NullTransport.post_run_started`

`post_run_started(record) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` |  |  |  |

### Method `NullTransport.post_spawn_failed`

`post_spawn_failed(record, error) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` |  |  |  |
| `error` |  |  |  |

### Method `NullTransport.post_gate`

`post_gate(record, gate) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` |  |  |  |
| `gate` |  |  |  |

### Method `NullTransport.update_gate`

`update_gate(record, gate) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` |  |  |  |
| `gate` |  |  |  |

### Method `NullTransport.update_status`

`update_status(record, state) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` |  |  |  |
| `state` |  |  |  |

### Method `NullTransport.post_terminal`

`post_terminal(record, event) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` |  |  |  |
| `event` |  |  |  |

## Alias `RequestType`

Re-exported from [`parrot.integrations.devloop.models.RequestType`](API-Reference-parrot.integrations.devloop.models).

## Alias `Requester`

Re-exported from [`parrot.integrations.devloop.models.Requester`](API-Reference-parrot.integrations.devloop.models).

## Alias `RunEvent`

Re-exported from [`parrot.integrations.devloop.models.RunEvent`](API-Reference-parrot.integrations.devloop.models).

## Alias `RunRecord`

Re-exported from [`parrot.integrations.devloop.models.RunRecord`](API-Reference-parrot.integrations.devloop.models).
