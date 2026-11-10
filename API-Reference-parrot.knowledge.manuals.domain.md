# parrot.knowledge.manuals.domain

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/manuals/domain.py)

Procedures ontology domain wiring (FEAT-601 M3).

The packaged ``procedures.ontology.yaml`` only resolves through a
``TenantOntologyManager`` built on the package defaults dir (F011). Never
share that manager with another domain: its resolve cache is keyed by
tenant id only.

## Attribute `CURATOR_ROLE`

## Attribute `OWNED_EDGE_COLLECTIONS`

Type: `tuple[str, ...]`

## Attribute `OWNED_VERTEX_COLLECTIONS`

Type: `tuple[str, ...]`

## Alias `OntologyParser`

Re-exported from [`parrot.knowledge.ontology.parser.OntologyParser`](API-Reference-parrot.knowledge.ontology.parser).

## Attribute `PROCEDURES_DOMAIN`

## Class `ProceduresDomainNotLoaded`

The resolved tenant ontology does not contain the procedures domain.

## Attribute `REQUIRED_ENTITIES`

Type: `frozenset[str]`

## Attribute `TECHNICIAN_COLLECTIONS`

Type: `tuple[str, ...]`

## Attribute `TECHNICIAN_ROLE`

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `TenantOntologyManager`

Re-exported from [`parrot.knowledge.ontology.tenant.TenantOntologyManager`](API-Reference-parrot.knowledge.ontology.tenant).

## Function `default_tenant_manager`

Build a procedures-only tenant manager over the packaged defaults (or ``ontology_dir``).

`default_tenant_manager(ontology_dir: str | Path | None = None) -> TenantOntologyManager`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology_dir` | `str \| Path \| None` | `None` | Override directory holding ``base.ontology.yaml`` and ``domains/``. |

Returns: `TenantOntologyManager` — A new, unshared :class:`TenantOntologyManager`.

## Attribute `logger`

## Function `resolve_context`

Resolve the procedures context for ``tenant_id``.

`resolve_context(manager: TenantOntologyManager, tenant_id: str) -> TenantContext`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `TenantOntologyManager` |  | A dedicated procedures :class:`TenantOntologyManager` (see :func:`default_tenant_manager`). |
| `tenant_id` | `str` |  | Unique tenant identifier. |

Returns: `TenantContext` — The resolved :class:`TenantContext` for the procedures domain.

Raises:

- `ProceduresDomainNotLoaded` — When the merged ontology lacks :data:`REQUIRED_ENTITIES`
(misconfigured ontology_dir or a manager shared with another domain).
