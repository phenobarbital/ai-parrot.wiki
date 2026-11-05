# parrot.knowledge.ontology.schema_overlay.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/ontology/schema_overlay/models.py)

Pydantic v2 row models for the Schema Overlay tables.

These models represent the Postgres rows for ontology_schema_overlay and
the DryRunReport structure returned by the schema overlay validator.
They are used by the service, validator, worker, and HTTP modules.

## Class `DryRunCheck`

Result of a single validation step within a dry-run.

N3 fix: replaces the untyped ``dict[str, Any]`` used in ``DryRunReport.checks``
with a structured Pydantic model, enabling proper serialisation and validation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `check_name` | `str` |  | Human-readable name of the validation step. |
| `passed` | `bool` |  | True if this step succeeded. |
| `details` | `str \| None` | `None` | Optional explanation (error message or pass note). |

## Class `DryRunReport`

Result of a schema overlay dry-run validation.

The dry-run runs a sandboxed merge of the candidate overlay with the
tenant's current YAML chain, validates AQL for traversal patterns, and
checks for framework-override attempts.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ok` | `bool` |  | True if all checks passed, False if any check failed. |
| `checks` | `list[DryRunCheck]` |  | Per-check results with check_name, passed, and details. |
| `error` | `str \| None` | `None` | Top-level error message if the entire dry-run failed. |
| `duration_ms` | `int` |  | Wall-clock duration of the dry-run in milliseconds. |

## Class `SchemaOverlayRow`

Represents a row in the ontology_schema_overlay Postgres table.

Schema overlays extend the tenant's merged ontology with new entity types,
relation types, or traversal patterns. A mandatory dry-run gate validates
the overlay before it can be approved.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `UUID` |  | UUID primary key. |
| `tenant_id` | `str` |  | Tenant owning this overlay. |
| `overlay_kind` | `Literal['entity_type', 'relation_type', 'traversal_pattern']` |  | Type of overlay — entity_type, relation_type, or traversal_pattern. |
| `name` | `str` |  | Name of the entity/relation/pattern being introduced. |
| `definition` | `dict[str, Any]` |  | Serialized definition dict (EntityDef, RelationDef, or TraversalPattern). |
| `state` | `Literal['proposed', 'pending_review', 'approved', 'rejected', 'deprecated']` |  | Current state in the five-state machine. |
| `asserted_by` | `str` |  | Who asserted this overlay. |
| `reviewed_by` | `str \| None` | `None` | Reviewer (optional). |
| `rationale` | `str \| None` | `None` | Curator's rationale (optional). |
| `dry_run_report` | `dict[str, Any] \| None` | `None` | Last dry-run outcome (success or failure + trace). |
