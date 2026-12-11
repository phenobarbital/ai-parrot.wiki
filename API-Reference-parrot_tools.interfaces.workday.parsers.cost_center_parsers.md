# parrot_tools.interfaces.workday.parsers.cost_center_parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/parsers/cost_center_parsers.py)

Cost Center parsers for Workday Get_Cost_Centers operation.

## Alias `extract_by_type`

Re-exported from [`parrot_tools.interfaces.workday.utils.extract_by_type`](API-Reference-parrot_tools.interfaces.workday.utils).

## Function `merge_org_enrichment`

Map a matched `Organization` row onto the `org_*` CostCenter columns.

Only the fields directly derivable from the matched Organization row are
populated here (`parent_organization_id`, `roles`, `external_ids`,
`last_updated_datetime`). `org_parent_organization_name`,
`org_parent_organization_type` and `org_hierarchy_chain` are filled in by
the enrichment orchestration (`CostCenterType._enrich_with_organizations`)
from the resolved container-org cache / hierarchy walk — this helper
always sets them to `None`.

`merge_org_enrichment(cc_row: dict, org_row: dict | None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cc_row` | `dict` |  | The cost center row dict being enriched (currently unused; reserved for future context-aware merging / logging). |
| `org_row` | `dict \| None` |  | The matched `Organization` model dict (as returned by `Organization.dict()`), or `None` when no organization matched this cost center (e.g. inactive cost centers with no `Included_In` reference). |

Returns: `dict[str, Any]` — Dictionary with exactly the seven `org_*` keys.

## Function `parse_cost_center_data`

Parse complete Cost Center data from Workday response.

`parse_cost_center_data(cost_center: dict) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cost_center` | `dict` |  | Cost Center data from Get_Cost_Centers response |

Returns: `dict[str, Any]` — Dictionary with all parsed cost center information

## Function `parse_cost_center_reference`

Parse Cost Center Reference to extract WID and ID.

`parse_cost_center_reference(cc_ref: dict) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cc_ref` | `dict` |  | Cost Center Reference data |

Returns: `dict[str, str]` — Dictionary with cost_center_wid and cost_center_id

## Function `parse_integration_id_data`

Parse Integration ID Data from Cost Center response.

The live shape (verified 2026-07-20) is a LIST of entries, each entry
carrying its own nested "ID" list of `{"_value_1": ..., "System_ID": ...}`
objects, e.g.:
    [{"ID": [{"_value_1": "2502$3", "System_ID": "WD-I"},
              {"_value_1": "795b89c2...", "System_ID": "WD-WID"}]}]

`parse_integration_id_data(integration_data: list | dict | None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `integration_data` | `list \| dict \| None` |  | Integration ID data from the response |

Returns: `dict[str, Any]` — Dictionary with parsed integration data. `integration_ids` values are formatted as `"<System_ID>:<value>"` (matching the organization parser's `external_ids` format), falling back to the bare value when no `System_ID` is present.

## Function `parse_organization_container_data`

Parse Organization Container data.

`parse_organization_container_data(container_data: dict) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `container_data` | `dict` |  | Container data from the response |

Returns: `dict[str, Any]` — Dictionary with parsed container information

## Function `parse_organization_data`

Parse Organization Data section from Cost Center response.

`parse_organization_data(org_data: dict) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `org_data` | `dict` |  | Organization data from the response |

Returns: `dict[str, Any]` — Dictionary with parsed organization information

## Function `parse_organization_type_data`

Parse Organization Type and Subtype data.

`parse_organization_type_data(type_data: dict) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `type_data` | `dict` |  | Organization type data from the response |

Returns: `dict[str, Any]` — Dictionary with parsed type information

## Function `parse_worktags_data`

Parse Worktags data.

`parse_worktags_data(worktags_data: list | dict | None) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktags_data` | `list \| dict \| None` |  | Worktags data from the response |

Returns: `list[str]` — List of worktag IDs

## Function `safe_get_nested`

Safely get nested dictionary values.

`safe_get_nested(data: dict, *keys, default=None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict` |  | Dictionary to traverse |
| `*keys` |  | `()` | Keys to traverse |
| `default` |  | `None` | Default value if key path doesn't exist |

Returns: `Any` — Value at key path or default
