# parrot.knowledge.wiki.transport

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/wiki/transport.py)

Transport-neutral wiki operation descriptors (FEAT-540 M5).

## Alias `BlastRadiusInput`

Re-exported from [`parrot.knowledge.wiki.structural.operations.BlastRadiusInput`](API-Reference-parrot.knowledge.wiki.structural.operations).

## Alias `CodeOutlineInput`

Re-exported from [`parrot.knowledge.wiki.structural.operations.CodeOutlineInput`](API-Reference-parrot.knowledge.wiki.structural.operations).

## Alias `DecisionGenerateInput`

Re-exported from [`parrot.knowledge.wiki.decisions.operations.DecisionGenerateInput`](API-Reference-parrot.knowledge.wiki.decisions.operations).

## Alias `DecisionWhyInput`

Re-exported from [`parrot.knowledge.wiki.decisions.operations.DecisionWhyInput`](API-Reference-parrot.knowledge.wiki.decisions.operations).

## Alias `DecisionsForSymbolInput`

Re-exported from [`parrot.knowledge.wiki.decisions.operations.DecisionsForSymbolInput`](API-Reference-parrot.knowledge.wiki.decisions.operations).

## Alias `GLOSSARY_OPERATIONS`

Re-exported from [`parrot.knowledge.wiki.glossary.operations.GLOSSARY_OPERATIONS`](API-Reference-parrot.knowledge.wiki.glossary.operations).

## Alias `IngestBatchInput`

Re-exported from [`parrot.knowledge.wiki.operations.IngestBatchInput`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `LedgerClaimInput`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.LedgerClaimInput`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `LedgerCloseInput`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.LedgerCloseInput`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `LedgerContextInput`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.LedgerContextInput`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `LedgerListInput`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.LedgerListInput`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `LedgerOpenInput`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.LedgerOpenInput`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `LedgerReadyInput`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.LedgerReadyInput`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `LedgerShowInput`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.LedgerShowInput`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Class `OperationDescriptor`

One wiki tool, independent of transport.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `input_model` | `type[BaseModel]` |  |  |
| `schema_fingerprint` | `str` |  |  |
| `mount` | `str` |  |  |
| `invoke` | `Callable[[BaseModel], Awaitable[OperationResult]]` |  |  |

## Alias `OperationResult`

Re-exported from [`parrot.knowledge.wiki.operations.OperationResult`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `PROCEDURE_NEXT_DESCRIPTION`

Re-exported from [`parrot.knowledge.wiki.procedure.operations.PROCEDURE_NEXT_DESCRIPTION`](API-Reference-parrot.knowledge.wiki.procedure.operations).

## Alias `PageHashesInput`

Re-exported from [`parrot.knowledge.wiki.operations.PageHashesInput`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `ProcedureNextInput`

Re-exported from [`parrot.knowledge.wiki.procedure.operations.ProcedureNextInput`](API-Reference-parrot.knowledge.wiki.procedure.operations).

## Alias `SchemaLookupInput`

Re-exported from [`parrot.knowledge.wiki.schema.operations.SchemaLookupInput`](API-Reference-parrot.knowledge.wiki.schema.operations).

## Alias `SchemaNeighborsInput`

Re-exported from [`parrot.knowledge.wiki.schema.operations.SchemaNeighborsInput`](API-Reference-parrot.knowledge.wiki.schema.operations).

## Alias `SchemaSearchInput`

Re-exported from [`parrot.knowledge.wiki.schema.operations.SchemaSearchInput`](API-Reference-parrot.knowledge.wiki.schema.operations).

## Alias `SchemaSourcesInput`

Re-exported from [`parrot.knowledge.wiki.schema.operations.SchemaSourcesInput`](API-Reference-parrot.knowledge.wiki.schema.operations).

## Alias `SpecConsequencesInput`

Re-exported from [`parrot.knowledge.wiki.decisions.operations.SpecConsequencesInput`](API-Reference-parrot.knowledge.wiki.decisions.operations).

## Alias `SymbolLookupInput`

Re-exported from [`parrot.knowledge.wiki.structural.operations.SymbolLookupInput`](API-Reference-parrot.knowledge.wiki.structural.operations).

## Alias `SyncPagesInput`

Re-exported from [`parrot.knowledge.wiki.operations.SyncPagesInput`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `USAGE_REPORT_DESCRIPTION`

Re-exported from [`parrot.knowledge.wiki.usage_operations.USAGE_REPORT_DESCRIPTION`](API-Reference-parrot.knowledge.wiki.usage_operations).

## Alias `UsageReportInput`

Re-exported from [`parrot.knowledge.wiki.usage_operations.UsageReportInput`](API-Reference-parrot.knowledge.wiki.usage_operations).

## Alias `VaultIngestInput`

Re-exported from [`parrot.knowledge.wiki.operations.VaultIngestInput`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `WikiLintInput`

Re-exported from [`parrot.knowledge.wiki.operations.WikiLintInput`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `WikiNoteInput`

Re-exported from [`parrot.knowledge.wiki.operations.WikiNoteInput`](API-Reference-parrot.knowledge.wiki.operations).

## Class `WikiOperationContext`

Everything the operations need, with no framework objects involved.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  |  |
| `read_store` | `Any` |  |  |
| `root` | `Path` |  |  |
| `config` | `Any` |  |  |
| `ledger_service` | `Any \| None` | `None` |  |
| `schema_service` | `Any \| None` | `None` |  |
| `glossary_service` | `Any \| None` | `None` |  |
| `structural_service_factory` | `Callable[[str \| None], Any] \| None` | `None` |  |
| `decision_service_factory` | `Callable[[str \| None], Any] \| None` | `None` |  |
| `include_bulk_tools` | `bool` | `False` |  |
| `vault_dir` | `Path \| None` | `None` |  |
| `read_repair` | `bool` | `True` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  | Local (non-federated) retrieval-plane store; target of bulk and vault writes. |
| `read_store` | `Any` |  | Store the read operations query (federated when namespaces are mounted). |
| `root` | `Path` |  | Wiki project root. |
| `config` | `Any` |  | Effective ``WikiProjectConfig``. |
| `ledger_service` | `Any \| None` | `None` | Ledger service, or ``None`` when no ledger is mounted. |
| `schema_service` | `Any \| None` | `None` | Schema-plane service, or ``None`` when no plane is mounted. |
| `glossary_service` | `Any \| None` | `None` | Glossary-plane service, or ``None`` when no plane is mounted. |
| `structural_service_factory` | `Callable[[str \| None], Any] \| None` | `None` | Namespace-aware ``StructuralService`` resolver. |
| `decision_service_factory` | `Callable[[str \| None], Any] \| None` | `None` | Namespace-aware ``DecisionService`` resolver. |
| `include_bulk_tools` | `bool` | `False` | Whether the server-only bulk/sync operations are mounted. |
| `vault_dir` | `Path \| None` | `None` | Resolved Obsidian vault directory, or ``None``. |
| `read_repair` | `bool` | `True` | Whether structural operations may repair from local source files. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `storage_dir` | `Path` | Return the local plane's storage directory. |

## Alias `WikiPageInput`

Re-exported from [`parrot.knowledge.wiki.operations.WikiPageInput`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `WikiQueryInput`

Re-exported from [`parrot.knowledge.wiki.operations.WikiQueryInput`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `WikiRelatedInput`

Re-exported from [`parrot.knowledge.wiki.operations.WikiRelatedInput`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `WikiRememberInput`

Re-exported from [`parrot.knowledge.wiki.operations.WikiRememberInput`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `WikiStandupInput`

Re-exported from [`parrot.knowledge.wiki.operations.WikiStandupInput`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `WikiStatusInput`

Re-exported from [`parrot.knowledge.wiki.operations.WikiStatusInput`](API-Reference-parrot.knowledge.wiki.operations).

## Function `build_operation_descriptors`

Build descriptors for every operation a configuration mounts.

The descriptors come from the operations registry and the stores in the
context; no framework tool object is involved.

`build_operation_descriptors(context: WikiOperationContext | Any) -> list[OperationDescriptor]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `WikiOperationContext \| Any` |  | A :class:`WikiOperationContext`, or any object exposing one as ``.context`` (a ``WikiToolBundle``). |

Returns: `list[OperationDescriptor]` — Ordered, transport-neutral descriptors for each mounted wiki operation.

Raises:

- `ValueError` — If a mounted operation name is duplicated or unsupported.

## Function `mounted_operation_names`

Return the operation names a configuration mounts, in registry order.

`mounted_operation_names(ctx: WikiOperationContext) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `WikiOperationContext` |  | Transport-neutral operation context carrying every configuration gate. |

Returns: `list[str]` — Names of the operations this configuration exposes.

## Alias `op_blast_radius`

Re-exported from [`parrot.knowledge.wiki.structural.operations.op_blast_radius`](API-Reference-parrot.knowledge.wiki.structural.operations).

## Alias `op_code_outline`

Re-exported from [`parrot.knowledge.wiki.structural.operations.op_code_outline`](API-Reference-parrot.knowledge.wiki.structural.operations).

## Alias `op_decision_generate`

Re-exported from [`parrot.knowledge.wiki.decisions.operations.op_decision_generate`](API-Reference-parrot.knowledge.wiki.decisions.operations).

## Alias `op_decision_why`

Re-exported from [`parrot.knowledge.wiki.decisions.operations.op_decision_why`](API-Reference-parrot.knowledge.wiki.decisions.operations).

## Alias `op_decisions_for_symbol`

Re-exported from [`parrot.knowledge.wiki.decisions.operations.op_decisions_for_symbol`](API-Reference-parrot.knowledge.wiki.decisions.operations).

## Alias `op_glossary_add`

Re-exported from [`parrot.knowledge.wiki.glossary.operations.op_glossary_add`](API-Reference-parrot.knowledge.wiki.glossary.operations).

## Alias `op_glossary_define`

Re-exported from [`parrot.knowledge.wiki.glossary.operations.op_glossary_define`](API-Reference-parrot.knowledge.wiki.glossary.operations).

## Alias `op_glossary_gaps`

Re-exported from [`parrot.knowledge.wiki.glossary.operations.op_glossary_gaps`](API-Reference-parrot.knowledge.wiki.glossary.operations).

## Alias `op_glossary_list`

Re-exported from [`parrot.knowledge.wiki.glossary.operations.op_glossary_list`](API-Reference-parrot.knowledge.wiki.glossary.operations).

## Alias `op_glossary_resolve`

Re-exported from [`parrot.knowledge.wiki.glossary.operations.op_glossary_resolve`](API-Reference-parrot.knowledge.wiki.glossary.operations).

## Alias `op_ingest_batch`

Re-exported from [`parrot.knowledge.wiki.operations.op_ingest_batch`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_ledger_claim`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.op_ledger_claim`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `op_ledger_close`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.op_ledger_close`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `op_ledger_context`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.op_ledger_context`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `op_ledger_list`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.op_ledger_list`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `op_ledger_open`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.op_ledger_open`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `op_ledger_ready`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.op_ledger_ready`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `op_ledger_show`

Re-exported from [`parrot.knowledge.wiki.ledger.operations.op_ledger_show`](API-Reference-parrot.knowledge.wiki.ledger.operations).

## Alias `op_lint`

Re-exported from [`parrot.knowledge.wiki.operations.op_lint`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_note`

Re-exported from [`parrot.knowledge.wiki.operations.op_note`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_page`

Re-exported from [`parrot.knowledge.wiki.operations.op_page`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_page_hashes`

Re-exported from [`parrot.knowledge.wiki.operations.op_page_hashes`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_procedure_next`

Re-exported from [`parrot.knowledge.wiki.procedure.operations.op_procedure_next`](API-Reference-parrot.knowledge.wiki.procedure.operations).

## Alias `op_query`

Re-exported from [`parrot.knowledge.wiki.operations.op_query`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_related`

Re-exported from [`parrot.knowledge.wiki.operations.op_related`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_remember`

Re-exported from [`parrot.knowledge.wiki.operations.op_remember`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_schema_lookup`

Re-exported from [`parrot.knowledge.wiki.schema.operations.op_schema_lookup`](API-Reference-parrot.knowledge.wiki.schema.operations).

## Alias `op_schema_neighbors`

Re-exported from [`parrot.knowledge.wiki.schema.operations.op_schema_neighbors`](API-Reference-parrot.knowledge.wiki.schema.operations).

## Alias `op_schema_search`

Re-exported from [`parrot.knowledge.wiki.schema.operations.op_schema_search`](API-Reference-parrot.knowledge.wiki.schema.operations).

## Alias `op_schema_sources`

Re-exported from [`parrot.knowledge.wiki.schema.operations.op_schema_sources`](API-Reference-parrot.knowledge.wiki.schema.operations).

## Alias `op_spec_consequences`

Re-exported from [`parrot.knowledge.wiki.decisions.operations.op_spec_consequences`](API-Reference-parrot.knowledge.wiki.decisions.operations).

## Alias `op_standup`

Re-exported from [`parrot.knowledge.wiki.operations.op_standup`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_status`

Re-exported from [`parrot.knowledge.wiki.operations.op_status`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_symbol_lookup`

Re-exported from [`parrot.knowledge.wiki.structural.operations.op_symbol_lookup`](API-Reference-parrot.knowledge.wiki.structural.operations).

## Alias `op_sync_pull`

Re-exported from [`parrot.knowledge.wiki.operations.op_sync_pull`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_sync_push`

Re-exported from [`parrot.knowledge.wiki.operations.op_sync_push`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `op_usage_report`

Re-exported from [`parrot.knowledge.wiki.usage_operations.op_usage_report`](API-Reference-parrot.knowledge.wiki.usage_operations).

## Alias `op_vault_ingest`

Re-exported from [`parrot.knowledge.wiki.operations.op_vault_ingest`](API-Reference-parrot.knowledge.wiki.operations).

## Alias `procedure_plane_available`

Re-exported from [`parrot.knowledge.wiki.procedure.operations.procedure_plane_available`](API-Reference-parrot.knowledge.wiki.procedure.operations).

## Function `schema_fingerprint`

Return the SHA-256 digest of a canonical Pydantic JSON schema.

`schema_fingerprint(model: type[BaseModel]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `type[BaseModel]` |  | Pydantic input model used by an operation. |

Returns: `str` — Stable hexadecimal digest of the model JSON schema.
