# parrot.semantic.results

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-semantic/src/parrot/semantic/results.py)

Bounded expiring handles with immutable ownership and authorization provenance.

## Class `ResultHandle`

A defensive retained result, never a grant by itself.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `result_id` | `str` |  |  |
| `agent_id` | `str` |  |  |
| `user_id` | `str` |  |  |
| `tenant_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `subject_digest` | `str` |  |  |
| `model` | `str` |  |  |
| `model_digest` | `str` |  |  |
| `policy_digest` | `str` |  |  |
| `expires_at` | `datetime` |  |  |
| `members` | `tuple[str, ...]` |  |  |
| `physical_columns` | `tuple[str, ...]` |  |  |
| `physical_tables` | `tuple[str, ...]` |  |  |
| `columns` | `list[str]` |  |  |
| `rows` | `list[dict[str, Any]]` |  |  |
| `audit_id` | `str` |  |  |
| `governed_sql` | `str` |  |  |

### Method `ResultHandle.model_post_init`

Validate immutable provenance and defensively copy mutable result data.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

## Class `ResultHandleStore`

Opaque TTL store with complete owner and version checks.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ttl_s` | `int` | `900` | Lifetime assigned to every retained handle in seconds. |
| `max_entries` | `int` | `256` | Maximum handles retained after each mutation. |

### Method `ResultHandleStore.put`

Store a defensive snapshot under a random opaque id.

`put(handle: ResultHandle) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `handle` | `ResultHandle` |  | Result and immutable governance provenance to retain. |

Returns: `str` — Newly minted opaque result identifier.

### Method `ResultHandleStore.claim`

Return a snapshot only for exact current owner, context, and versions.

`claim(result_id: str, *, identity: SemanticRequestIdentity, subject_digest: str, model_digest: str, policy_digest: str) -> ResultHandle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result_id` | `str` |  | Opaque identifier returned by :meth:`put`. |
| `identity` | `SemanticRequestIdentity` |  | Trusted request identity to compare against the retained owner. |
| `subject_digest` | `str` |  | Current digest of the complete policy-relevant subject. |
| `model_digest` | `str` |  | Current semantic-model version digest. |
| `policy_digest` | `str` |  | Current policy version digest. |

Returns: `ResultHandle` — A deep-copied retained result.

Raises:

- `SemanticResultError` — If the handle is unknown, expired, foreign, or stale.

## Alias `SemanticRequestIdentity`

Re-exported from [`parrot.semantic.context.SemanticRequestIdentity`](API-Reference-parrot.semantic.context).

## Alias `SemanticResultError`

Re-exported from [`parrot.semantic.errors.SemanticResultError`](API-Reference-parrot.semantic.errors).
