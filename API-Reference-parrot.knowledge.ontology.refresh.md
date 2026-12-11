# parrot.knowledge.ontology.refresh

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/ontology/refresh.py)

CRON-triggered refresh pipeline for ontology graph delta sync.

## Alias `ArangoOntologyGraphStore`

Re-exported from [`parrot.knowledge.ontology.graph_store.ArangoOntologyGraphStore`](API-Reference-parrot.knowledge.ontology.graph_store).

## Class `DiffResult`

Result of computing delta between new and existing data.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `to_add` | `list[dict[str, Any]]` |  |  |
| `to_update` | `list[dict[str, Any]]` |  |  |
| `to_remove` | `list[dict[str, Any]]` |  |  |

## Alias `DiscoveryStats`

Re-exported from [`parrot.knowledge.ontology.discovery.DiscoveryStats`](API-Reference-parrot.knowledge.ontology.discovery).

## Alias `OntologyCache`

Re-exported from [`parrot.knowledge.ontology.cache.OntologyCache`](API-Reference-parrot.knowledge.ontology.cache).

## Class `OntologyRefreshPipeline`

CRON-triggered pipeline that keeps the ontology graph in sync.

Runs per-tenant and performs delta sync: only changed data is processed.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_manager` | `TenantOntologyManager` |  | TenantOntologyManager instance. |
| `graph_store` | `ArangoOntologyGraphStore` |  | ArangoOntologyGraphStore instance. |
| `discovery` | `RelationDiscovery` |  | RelationDiscovery instance. |
| `datasource_factory` | `Any` |  | DataSourceFactory instance. |
| `cache` | `OntologyCache` |  | OntologyCache instance. |
| `vector_store` | `Any` | `None` | Optional PgVector store for embedding sync. |
| `source_configs` | `dict[str, dict[str, Any]] \| None` | `None` | Optional dict mapping source names to config dicts. |

### Method `OntologyRefreshPipeline.run`

Execute the full refresh pipeline for a tenant.

`run(tenant_id: str, domain: str | None = None) -> RefreshReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant identifier. |
| `domain` | `str \| None` | `None` | Optional domain for ontology resolution. |

Returns: `RefreshReport` — RefreshReport with counts and timing.

## Class `RefreshReport`

Report from a full refresh pipeline run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `started_at` | `datetime` |  |  |
| `completed_at` | `datetime \| None` | `None` |  |
| `entity_results` | `dict[str, UpsertResult]` |  |  |
| `discovery_results` | `dict[str, DiscoveryStats]` |  |  |
| `errors` | `list[str]` |  |  |

## Alias `RelationDiscovery`

Re-exported from [`parrot.knowledge.ontology.discovery.RelationDiscovery`](API-Reference-parrot.knowledge.ontology.discovery).

## Alias `TenantOntologyManager`

Re-exported from [`parrot.knowledge.ontology.tenant.TenantOntologyManager`](API-Reference-parrot.knowledge.ontology.tenant).

## Alias `UpsertResult`

Re-exported from [`parrot.knowledge.ontology.graph_store.UpsertResult`](API-Reference-parrot.knowledge.ontology.graph_store).

## Attribute `logger`
