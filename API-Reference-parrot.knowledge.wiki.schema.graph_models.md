# parrot.knowledge.wiki.schema.graph_models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/schema/graph_models.py)

Physical identities and host-only configuration for the graph catalog.

## Class `CatalogScan`

Only complete enumeration can prove deletion; failures preserve prior facts.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str` |  |  |
| `generation` | `int` |  |  |
| `tables` | `tuple[TableNode, ...]` |  |  |
| `relations` | `tuple[RelationRecord, ...]` |  |  |
| `enumerated_schemas` | `tuple[str, ...]` |  |  |
| `complete_schemas` | `tuple[str, ...]` |  |  |
| `failures` | `dict[str, str]` |  |  |

## Class `CategoryRecord`

Configurable category with attributable support and normalized ID.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `category_id` | `str` |  |  |
| `label` | `str` |  |  |
| `aliases` | `tuple[str, ...]` |  |  |
| `description` | `str` |  |  |
| `evidence` | `tuple[Evidence, ...]` |  |  |

## Class `ColumnFact`

Physical catalog facts; values are never sampled implicitly.

``project`` and ``use`` are the caller's rights in a filtered view and ``None`` in stored facts.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `ColumnRef` |  |  |
| `data_type` | `str` |  |  |
| `nullable` | `bool` |  |  |
| `ordinal` | `int` |  |  |
| `comment` | `str \| None` | `None` |  |
| `default` | `str \| None` | `None` |  |
| `project` | `bool \| None` | `None` |  |
| `use` | `bool \| None` | `None` |  |

## Class `ColumnGrant`

Independent rights; sample additionally requires project and host opt-in.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `project` | `bool` | `False` |  |
| `use` | `bool` | `False` |  |
| `sample` | `bool` | `False` |  |

## Class `ColumnRef`

Column path components preserve quoted dots and case.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `TableRef` |  |  |
| `path` | `tuple[str, ...]` |  |  |

## Class `CommunityRecord`

Deterministic members and support; partial visibility suppresses shared prose.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `community_id` | `str` |  |  |
| `member_ids` | `tuple[str, ...]` |  |  |
| `relation_ids` | `tuple[str, ...]` |  |  |
| `description` | `str` |  |  |
| `algorithm` | `str` |  |  |
| `seed` | `int` |  |  |
| `algorithm_version` | `str` |  |  |
| `evidence_refs` | `tuple[str, ...]` |  |  |

## Class `ConnectionSpec`

Host configuration references environment names, never secret values.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str` |  |  |
| `driver` | `Literal['pg', 'bigquery']` |  |  |
| `database` | `str` |  |  |
| `schemas` | `tuple[str, ...]` |  |  |
| `credentials_env` | `str` |  |  |
| `generation` | `int` |  |  |
| `billing_project` | `str \| None` | `None` |  |
| `location` | `str \| None` | `None` |  |
| `legacy_origin` | `str \| None` | `None` |  |

## Class `Evidence`

Record provenance and support references, never sampled values.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['catalog', 'name', 'type', 'constraint', 'comment', 'llm', 'human', 'sample']` |  |  |
| `source_refs` | `tuple[str, ...]` |  |  |
| `detail` | `str` |  |  |
| `model` | `str \| None` | `None` |  |
| `prompt_digest` | `str \| None` | `None` |  |

## Class `ExecutionResult`

Release values only after postflight and final authorization.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `columns` | `tuple[str, ...]` |  |  |
| `rows` | `tuple[tuple[Any, ...], ...]` |  |  |
| `row_count` | `int` |  |  |
| `truncated` | `bool` |  |  |
| `revision` | `int` |  |  |
| `generation` | `int` |  |  |
| `duration_ms` | `float` |  |  |
| `job_id` | `str \| None` | `None` |  |
| `remote_state` | `Literal['complete', 'cancelled', 'unknown']` |  |  |

## Class `FacetStatus`

Known empty is distinct from unsupported or failed metadata.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `Literal['verified', 'unsupported', 'failed']` |  |  |
| `reason` | `str \| None` | `None` |  |

## Class `GraphAccess`

Host-resolved identity and exact canonical grants; unknown means denied.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `subject_id` | `str` |  |  |
| `policy_revision` | `str` |  |  |
| `connection_ids` | `frozenset[str]` |  |  |
| `table_grants` | `dict[str, dict[str, ColumnGrant]]` |  |  |
| `allowed_functions` | `frozenset[str]` |  |  |

## Class `GraphContext`

Authorized subgraph; ready has one partition/revision and relation-ID paths.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str \| None` |  |  |
| `generation` | `int \| None` | `None` |  |
| `revision` | `int \| None` | `None` |  |
| `tables` | `tuple[TableNode, ...]` |  |  |
| `relations` | `tuple[RelationRecord, ...]` |  |  |
| `communities` | `tuple[CommunityRecord, ...]` |  |  |
| `join_paths` | `tuple[tuple[str, ...], ...]` |  |  |
| `status` | `Literal['ready', 'needs_clarification', 'empty']` |  |  |
| `clarification` | `str \| None` |  |  |
| `truncated` | `bool` |  |  |
| `alternatives` | `tuple[tuple[str, ...], ...]` | `()` |  |

## Class `GraphError`

Stable sanitized domain error; do not retain raw driver secrets.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `message` | `str` |  |  |
| `details` | `dict[str, str] \| None` | `None` |  |

## Class `GraphLimits`

Explicit positive budgets; BigQuery additionally requires max_bytes_billed.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_tables` | `int` |  |  |
| `max_columns_per_table` | `int` |  |  |
| `max_candidates_per_table` | `int` |  |  |
| `max_context_tables` | `int` |  |  |
| `max_hops` | `int` |  |  |
| `max_context_chars` | `int` |  |  |
| `max_rows` | `int` |  |  |
| `max_result_bytes` | `int` |  |  |
| `timeout_seconds` | `int` |  |  |
| `max_concurrency` | `int` |  |  |
| `max_llm_calls` | `int` |  |  |
| `max_llm_output_tokens` | `int` |  |  |
| `max_bytes_billed` | `int \| None` | `None` |  |

## Class `GraphSnapshot`

One coherent bounded partition; validate references and copy mutable members.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str` |  |  |
| `generation` | `int` |  |  |
| `revision` | `int` |  |  |
| `tables` | `tuple[TableNode, ...]` |  |  |
| `relations` | `tuple[RelationRecord, ...]` |  |  |
| `categories` | `tuple[CategoryRecord, ...]` |  |  |
| `communities` | `tuple[CommunityRecord, ...]` |  |  |
| `taxonomy_version` | `str` |  |  |
| `enrichment_digest` | `str` |  |  |
| `failed_objects` | `dict[str, str]` |  |  |

## Class `MigrationReport`

Report backup and mapping outcome without granting execution.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `backup_path` | `Path` |  |  |
| `schema_version` | `int` |  |  |
| `migrated_origins` | `tuple[str, ...]` |  |  |
| `rebuild_required` | `tuple[str, ...]` |  |  |
| `failures` | `dict[str, str]` |  |  |

## Class `QueryParameter`

Validate exact declared type and typed null; never text interpolation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `type` | `Literal['string', 'int64', 'float64', 'bool', 'date', 'timestamp', 'numeric']` |  |  |
| `value` | `str \| int \| float \| bool \| date \| datetime \| Decimal \| None` |  |  |

## Class `QueryRequest`

Original untrusted query; revision is freshness evidence, not authorization.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str` |  |  |
| `sql` | `str` |  |  |
| `parameters` | `tuple[QueryParameter, ...]` | `()` |  |
| `revision` | `int` |  |  |
| `generation` | `int` |  |  |

## Class `RefreshReport`

Sanitized publication outcome; no credentials or SQL values.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str` |  |  |
| `old_revision` | `int` |  |  |
| `new_revision` | `int` |  |  |
| `created` | `tuple[str, ...]` |  |  |
| `updated` | `tuple[str, ...]` |  |  |
| `removed` | `tuple[str, ...]` |  |  |
| `unchanged` | `tuple[str, ...]` |  |  |
| `failures` | `dict[str, str]` |  |  |
| `enrichment_pending` | `tuple[str, ...]` |  |  |

## Class `RelationRecord`

Preserve ordered composite pairs and distinguish evidence from permission.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `relation_id` | `str` |  |  |
| `source` | `TableRef` |  |  |
| `target` | `TableRef` |  |  |
| `kind` | `Literal['declared-key', 'inferred-key', 'same-category']` |  |  |
| `column_pairs` | `tuple[tuple[ColumnRef, ColumnRef], ...]` |  |  |
| `confidence` | `float` |  |  |
| `evidence` | `tuple[Evidence, ...]` |  |  |
| `state` | `Literal['eligible', 'ambiguous', 'rejected', 'stale']` |  |  |
| `cardinality` | `Literal['one-to-one', 'many-to-one', 'many-to-many', 'unknown']` |  |  |
| `enforced` | `bool \| None` | `None` |  |

## Class `RetrievalRequest`

Discovery request; contains no policy, credential or budget override.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `connection_id` | `str \| None` | `None` |  |
| `table_ids` | `tuple[str, ...]` | `()` |  |

## Class `SamplePolicy`

No agent can enable sampling; rows and bytes remain bounded.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `False` |  |
| `columns` | `tuple[ColumnRef, ...]` | `()` |  |
| `max_rows` | `int` |  |  |
| `max_bytes` | `int` |  |  |

## Class `TableNode`

Immutable physical metadata plus derived descriptions; no raw samples.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `TableRef` |  |  |
| `node_id` | `str` |  |  |
| `object_kind` | `str` |  |  |
| `columns` | `tuple[ColumnFact, ...]` |  |  |
| `primary_keys` | `tuple[ColumnRef, ...]` |  |  |
| `unique_keys` | `tuple[tuple[ColumnRef, ...], ...]` |  |  |
| `facets` | `dict[str, FacetStatus]` |  |  |
| `structural_hash` | `str` |  |  |
| `comment` | `str \| None` |  |  |
| `description` | `str` |  |  |
| `category_ids` | `tuple[str, ...]` |  |  |
| `enrichment_state` | `str` |  |  |
| `description_evidence` | `tuple[Evidence, ...]` | `()` |  |
| `category_evidence` | `dict[str, tuple[Evidence, ...]]` |  |  |

## Class `TableRef`

Exact physical identity; never a DSN or SQL string.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `connection_id` | `str` |  |  |
| `driver` | `Literal['pg', 'bigquery']` |  |  |
| `database` | `str` |  |  |
| `schema_name` | `str` |  |  |
| `table` | `str` |  |  |

## Class `Taxonomy`

Versioned design thresholds; confidence is not a probability.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` |  |  |
| `categories` | `tuple[CategoryRecord, ...]` |  |  |
| `fuzzy_threshold` | `float` | `85.0` |  |
| `relation_threshold` | `float` | `0.8` |  |
| `ambiguity_margin` | `float` | `0.15` |  |

## Class `ValidationReport`

Informational validation result; execution always revalidates.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `valid` | `bool` |  |  |
| `code` | `str` |  |  |
| `message` | `str` |  |  |
| `normalized_sql` | `str \| None` |  |  |
| `references` | `tuple[ColumnRef, ...]` |  |  |
| `output_columns` | `tuple[str, ...]` |  |  |
| `revision` | `int` |  |  |
| `generation` | `int` |  |  |
| `limits` | `GraphLimits` |  |  |

## Function `decode_table_id`

Reject noncanonical or malformed input with invalid_identity.

`decode_table_id(value: str) -> TableRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str` |  |  |

Returns: `TableRef`

## Function `encode_column_id`

Encode structured table and path; never split physical names on dots.

`encode_column_id(ref: ColumnRef) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `ColumnRef` |  |  |

Returns: `str`

## Function `encode_table_id`

Encode canonical compact UTF-8 JSON tuple as table:v2:base64url without padding.

`encode_table_id(ref: TableRef) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `TableRef` |  |  |

Returns: `str`
