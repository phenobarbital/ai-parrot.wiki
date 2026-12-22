# parrot.knowledge.ontology.schema_overlay.validator

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/ontology/schema_overlay/validator.py)

Schema Overlay dry-run validator (FEAT-159 TASK-1094).

Performs sandboxed validation of a schema overlay candidate before it can
transition from ``pending_review`` to ``approved``.  The dry-run is the
mandatory approval gate.

Validation pipeline (v1)
-------------------------
1. Parse ``overlay.definition`` into the appropriate schema model.
2. Build an ``OntologyDefinition`` from the candidate.
3. Call ``merger.merge_with_overlay()`` on a private call — does NOT mutate
   the tenant's ``TenantOntologyManager`` cache.
4. For ``traversal_pattern`` overlays: run ``validate_aql()`` on the
   ``query_template``.
5. Catch ``FrameworkOverrideError`` if the overlay attempts to mutate a
   framework item.
6. Return a ``DryRunReport`` with per-check results and wall-clock timing.

A ``ONTOLOGY_DRY_RUN_TIMEOUT_S`` timeout (default 10 s) is enforced via
``asyncio.wait_for``.

## Alias `AQLValidationError`

Re-exported from [`parrot.knowledge.ontology.exceptions.AQLValidationError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `DryRunCheck`

Re-exported from [`parrot.knowledge.ontology.schema_overlay.models.DryRunCheck`](API-Reference-parrot.knowledge.ontology.schema_overlay.models).

## Alias `DryRunReport`

Re-exported from [`parrot.knowledge.ontology.schema_overlay.models.DryRunReport`](API-Reference-parrot.knowledge.ontology.schema_overlay.models).

## Alias `EntityDef`

Re-exported from [`parrot.knowledge.ontology.schema.EntityDef`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `FrameworkOverrideError`

Re-exported from [`parrot.knowledge.ontology.exceptions.FrameworkOverrideError`](API-Reference-parrot.knowledge.ontology.exceptions).

## Alias `ONTOLOGY_DRY_RUN_TIMEOUT_S`

Re-exported from [`parrot.conf.ONTOLOGY_DRY_RUN_TIMEOUT_S`](API-Reference-parrot.conf).

## Alias `OntologyDefinition`

Re-exported from [`parrot.knowledge.ontology.schema.OntologyDefinition`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `OntologyMerger`

Re-exported from [`parrot.knowledge.ontology.merger.OntologyMerger`](API-Reference-parrot.knowledge.ontology.merger).

## Alias `RelationDef`

Re-exported from [`parrot.knowledge.ontology.schema.RelationDef`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `SchemaOverlayRow`

Re-exported from [`parrot.knowledge.ontology.schema_overlay.models.SchemaOverlayRow`](API-Reference-parrot.knowledge.ontology.schema_overlay.models).

## Alias `TenantOntologyManager`

Re-exported from [`parrot.knowledge.ontology.tenant.TenantOntologyManager`](API-Reference-parrot.knowledge.ontology.tenant).

## Alias `TraversalPattern`

Re-exported from [`parrot.knowledge.ontology.schema.TraversalPattern`](API-Reference-parrot.knowledge.ontology.schema).

## Function `dry_run_overlay`

Sandboxed validation of a schema overlay candidate.

The function does NOT mutate the ``tenant_manager`` cache.  It obtains
the current YAML path chain from the manager's internal state, then
calls ``merger.merge_with_overlay()`` independently.

`dry_run_overlay(tenant_id: str, overlay: SchemaOverlayRow, tenant_manager: TenantOntologyManager, merger: OntologyMerger) -> DryRunReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant owning the overlay. |
| `overlay` | `SchemaOverlayRow` |  | The schema overlay row to validate. |
| `tenant_manager` | `TenantOntologyManager` |  | Provides YAML path resolution for the tenant. |
| `merger` | `OntologyMerger` |  | ``OntologyMerger`` to use for the sandboxed merge. |

Returns: `DryRunReport` — ``DryRunReport`` with ``ok``, per-check results, and timing.

## Attribute `logger`

## Alias `validate_aql`

Re-exported from [`parrot.knowledge.ontology.validators.validate_aql`](API-Reference-parrot.knowledge.ontology.validators).
