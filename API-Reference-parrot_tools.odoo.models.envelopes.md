# parrot_tools.odoo.models.envelopes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/odoo/models/envelopes.py)

Pydantic result envelopes for OdooToolkit operations.

Envelopes wrap raw Odoo responses with consistent metadata so agents always
receive a structured, JSON-serialisable payload regardless of the underlying
Odoo model.

## Class `AccessDiagnosisResult`

Result envelope for ``diagnose_access``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  |  |
| `operation` | `str` |  |  |
| `acl_allowed` | `bool` | `False` |  |
| `record_rules` | `list[dict[str, Any]]` |  |  |
| `user_groups` | `list[str]` |  |  |
| `diagnosis` | `str` | `''` |  |

## Class `AddonScanResult`

Result envelope for ``scan_addons_source``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `addons_found` | `int` | `0` |  |
| `addons` | `list[dict[str, Any]]` |  |  |
| `warnings` | `list[str]` |  |  |

## Class `AggregateResult`

Result envelope for ``aggregate_records``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `groups` | `list[dict[str, Any]]` |  |  |
| `model` | `str` |  |  |
| `group_by` | `list[str]` |  |  |
| `measures` | `list[str]` |  |  |
| `count` | `int` | `0` |  |

## Class `BinaryFieldResult`

Result envelope for binary field uploads.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `success` | `bool` | `True` |  |
| `model` | `str` |  |  |
| `record_id` | `int` |  |  |
| `field` | `str` |  |  |
| `size_bytes` | `int` | `0` |  |
| `message` | `str` | `''` |  |

## Class `BulkCreateResult`

Result envelope for ``create_records``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `success` | `bool` | `True` |  |
| `created_ids` | `list[int]` |  |  |
| `count` | `int` | `0` |  |
| `model` | `str` |  |  |
| `message` | `str` | `''` |  |

## Class `BulkDeleteResult`

Result envelope for ``delete_records``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `success` | `bool` | `True` |  |
| `deleted_ids` | `list[int]` |  |  |
| `count` | `int` | `0` |  |
| `model` | `str` |  |  |
| `message` | `str` | `''` |  |

## Class `BulkUpdateResult`

Result envelope for ``update_records``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `success` | `bool` | `True` |  |
| `updated_ids` | `list[int]` |  |  |
| `count` | `int` | `0` |  |
| `model` | `str` |  |  |
| `message` | `str` | `''` |  |

## Class `BusinessPackResult`

Result envelope for ``business_pack_report``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `pack` | `str` |  |  |
| `expected_modules` | `list[dict[str, Any]]` |  |  |
| `expected_models` | `list[str]` |  |  |
| `installed` | `list[str]` |  |  |
| `missing` | `list[str]` |  |  |

## Class `CreateResult`

Result envelope for ``create_record``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `success` | `bool` | `True` |  |
| `record` | `dict[str, Any]` |  |  |
| `record_id` | `int` |  |  |
| `model` | `str` |  |  |
| `message` | `str` | `''` |  |

## Class `DeleteResult`

Result envelope for ``delete_record``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `success` | `bool` | `True` |  |
| `deleted_id` | `int` |  |  |
| `model` | `str` |  |  |
| `message` | `str` | `''` |  |

## Class `DomainBuildResult`

Result envelope for ``build_domain``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `domain` | `list[Any]` |  |  |
| `warnings` | `list[str]` |  |  |
| `valid` | `bool` | `True` |  |

## Class `FieldSelectionMetadata`

Metadata describing how the returned field set was chosen.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fields_returned` | `int` |  | Number of fields included in the record |
| `field_selection_method` | `str` |  | How fields were chosen: 'requested', 'all', or 'auto' |
| `total_fields_available` | `Optional[int]` | `None` | Total fields exposed by the Odoo model, when known |
| `note` | `Optional[str]` | `None` | Free-form note about the selection |

## Class `FitGapResult`

Result envelope for ``fit_gap_report``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `requirements` | `list[dict[str, Any]]` |  |  |
| `summary` | `dict[str, int]` |  |  |
| `recommended_calls` | `list[str]` |  |  |

## Class `HealthCheckResult`

Result envelope for ``health_check`` — runtime posture report.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `toolkit_version` | `str` | `'1.0.0'` |  |
| `transport` | `str` | `'unknown'` |  |
| `connected` | `bool` | `False` |  |
| `write_permissions` | `list[str]` |  |  |
| `tool_count` | `int` | `0` |  |

## Class `ImportResult`

Result envelope for ``import_records`` (Odoo's ``load`` semantics).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `success` | `bool` | `True` |  |
| `imported` | `int` | `0` |  |
| `ids` | `list[int]` |  |  |
| `errors` | `list[dict[str, Any]]` |  |  |
| `model` | `str` |  |  |
| `message` | `str` | `''` |  |

## Class `Json2PayloadResult`

Result envelope for ``generate_json2_payload``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `endpoint` | `str` | `''` |  |
| `headers` | `dict[str, str]` |  |  |
| `body` | `dict[str, Any]` |  |  |
| `notes` | `list[str]` |  |  |

## Class `ModelInfo`

One entry in a list_models response.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | Technical name (e.g. 'res.partner') |
| `name` | `str` |  | Human-readable name |
| `operations` | `Optional[ModelOperations]` | `None` |  |

## Class `ModelOperations`

ACL summary for a given Odoo model, from the connected user's perspective.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `read` | `bool` | `False` |  |
| `write` | `bool` | `False` |  |
| `create` | `bool` | `False` |  |
| `unlink` | `bool` | `False` |  |

## Class `ModelRelationshipsResult`

Result envelope for ``inspect_model_relationships``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  |  |
| `many2one` | `list[dict[str, Any]]` |  |  |
| `one2many` | `list[dict[str, Any]]` |  |  |
| `many2many` | `list[dict[str, Any]]` |  |  |
| `required_fields` | `list[dict[str, Any]]` |  |  |
| `create_hints` | `list[str]` |  |  |

## Class `ModelsResult`

Result envelope for ``list_models``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `models` | `list[ModelInfo]` |  |  |
| `total` | `Optional[int]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |

## Class `OdooCallDiagnosisResult`

Result envelope for ``diagnose_odoo_call``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  |  |
| `method` | `str` |  |  |
| `method_safety` | `str` | `'unknown'` |  |
| `transport_compatibility` | `str` | `'ok'` |  |
| `warnings` | `list[str]` |  |  |
| `corrected_payload` | `Optional[dict[str, Any]]` | `None` |  |
| `next_actions` | `list[str]` |  |  |

## Class `OdooProfileResult`

Result envelope for ``get_odoo_profile``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `server_version` | `str` | `''` |  |
| `server_serie` | `str` | `''` |  |
| `odoo_url` | `str` | `''` |  |
| `database` | `str` | `''` |  |
| `uid` | `Optional[int]` | `None` |  |
| `user_context` | `dict[str, Any]` |  |  |
| `transport` | `str` | `'unknown'` |  |
| `installed_modules` | `list[dict[str, Any]]` |  |  |

## Class `RecordResult`

Result envelope for ``get_record``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `dict[str, Any]` |  |  |
| `model` | `str` |  |  |
| `metadata` | `Optional[FieldSelectionMetadata]` | `None` |  |

## Class `SchemaCatalogResult`

Result envelope for ``schema_catalog``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `models` | `list[dict[str, Any]]` |  |  |
| `total` | `int` | `0` |  |
| `include_fields` | `bool` | `False` |  |

## Class `SearchResult`

Result envelope for ``search_records``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `records` | `list[dict[str, Any]]` |  |  |
| `total` | `int` | `0` |  |
| `limit` | `Optional[int]` | `None` |  |
| `offset` | `int` | `0` |  |
| `model` | `str` |  |  |
| `fields` | `Optional[list[str]]` | `None` |  |
| `metadata` | `Optional[FieldSelectionMetadata]` | `None` |  |

## Class `ServerInfoResult`

Result envelope for ``server_info``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `server_version` | `str` | `''` |  |
| `server_serie` | `str` | `''` |  |
| `protocol_version` | `Optional[int]` | `None` |  |
| `server_version_info` | `list[Any]` |  |  |
| `odoo_url` | `str` | `''` |  |
| `database` | `str` | `''` |  |
| `connected` | `bool` | `False` |  |
| `transport` | `str` | `'unknown'` |  |
| `uid` | `Optional[int]` | `None` |  |

## Class `UpdateResult`

Result envelope for ``update_record``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `success` | `bool` | `True` |  |
| `record` | `dict[str, Any]` |  |  |
| `record_id` | `int` |  |  |
| `model` | `str` |  |  |
| `message` | `str` | `''` |  |
