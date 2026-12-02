# parrot_tools.legal.librarian.suppression

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/legal/librarian/suppression.py)

Append-only suppression log (FEAT-449 §3 M4).

Persists ``SuppressionRecord``s produced by ``SpanVerifier`` into the
``span_suppressions`` collection declared by the legal ontology (TASK-2494).
Why not ``AuditLedger``: its ``append()`` requires ``credential_material``
and derives KMS fingerprints (``security/audit_ledger.py:338``) — a span
suppression has no credential. The *intent* (durable, append-only,
attributable record) is preserved here via the tenant's own
``span_suppressions`` collection instead.

## Class `SuppressionLog`

Append-only writer for ``SuppressionRecord``s.

Exposes exactly ONE public method — ``append`` — by construction: no
update, delete, or list method exists here. Reading the log back is
an ops/AQL concern, not part of this API.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `ArangoOntologyGraphStore` |  | The tenant's graph store. |
| `ctx` | `TenantContext` |  | Tenant context to write into. |

### Method `SuppressionLog.append`

Persist one suppression record.

`append(record: SuppressionRecord) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `SuppressionRecord` |  | The suppression record to append. |

## Alias `SuppressionRecord`

Re-exported from [`parrot_tools.legal.librarian.models.SuppressionRecord`](API-Reference-parrot_tools.legal.librarian.models).
