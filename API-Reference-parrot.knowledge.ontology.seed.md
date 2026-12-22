# parrot.knowledge.ontology.seed

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/ontology/seed.py)

Validated, idempotent graph seeding for governed ontologies (FEAT-1007 M10).

## Alias `GraphDocumentStore`

Re-exported from [`parrot.knowledge.ontology.contracts.GraphDocumentStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Alias `GraphPolicy`

Re-exported from [`parrot.knowledge.ontology.policy.GraphPolicy`](API-Reference-parrot.knowledge.ontology.policy).

## Class `GraphSeedLoader`

Validate a seed file against the merged ontology and publish it once.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `documents` | `GraphDocumentStore` |  |  |
| `tenant_ctx` | `TenantContext` |  |  |

### Method `GraphSeedLoader.load`

Seed the tenant graph; return False when this seed was already published.

`load(seed_path: Path, *, extra_checksum: str | None = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `seed_path` | `Path` |  |  |
| `extra_checksum` | `str \| None` | `None` |  |

Returns: `bool`

Raises:

- `ValueError` — On any validation or persistence-verification failure.
- `StaleSeedError` — When the graph holds another revision or checksum.

## Class `StaleSeedError`

The tenant graph was seeded from another revision or checksum.

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Attribute `logger`
