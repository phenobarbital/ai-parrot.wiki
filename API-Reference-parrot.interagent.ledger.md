# parrot.interagent.ledger

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/interagent/ledger.py)

Served-ledger records for inter-agent capability decisions.

## Class `CallCost`

Capture the resource cost of one capability call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tokens_in` | `int` | `0` |  |
| `tokens_out` | `int` | `0` |  |
| `duration_ms` | `int` |  |  |
| `rows` | `int \| None` | `None` |  |
| `bytes` | `int \| None` | `None` |  |
| `cost_usd` | `float \| None` | `None` |  |

## Class `CallerIdentity`

Identify the peer agent and network that initiated a call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |
| `network` | `str` |  |  |
| `subject` | `str \| None` | `None` |  |
| `token_fingerprint` | `str \| None` | `None` |  |

## Class `ServedLedgerEntry`

Represent one signed, append-only record of a capability decision.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `int` | `1` |  |
| `entry_id` | `str` |  |  |
| `created_at` | `datetime` |  |  |
| `caller` | `CallerIdentity` |  |  |
| `cap_id` | `str` |  |  |
| `category` | `str` |  |  |
| `contract_hash` | `str` |  |  |
| `args_digest` | `str` |  |  |
| `policy_applied` | `tuple[str, ...]` | `()` |  |
| `data_classes` | `tuple[str, ...]` | `()` |  |
| `result_kind` | `Literal['inline', 'artifact', 'error']` |  |  |
| `result_digest` | `str \| None` | `None` |  |
| `cost` | `CallCost` |  |  |
| `backing` | `Literal['deterministic', 'llm_backed']` |  |  |
| `status` | `Literal['OK'] \| SquawkErrorCode` |  |  |
| `trace_id` | `str` |  |  |
| `correlation_id` | `str \| None` | `None` |  |
| `signature` | `str` | `''` |  |

### Method `ServedLedgerEntry.canonical_bytes`

Return sorted-key JSON bytes excluding the mutable signature.

`canonical_bytes() -> bytes`

Returns: `bytes` — The UTF-8 canonical representation used for signing and verification.

## Alias `SquawkErrorCode`

Re-exported from [`parrot.interagent.errors.SquawkErrorCode`](API-Reference-parrot.interagent.errors).
