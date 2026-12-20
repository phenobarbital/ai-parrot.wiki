# parrot_tools.a2ui_authoring

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/a2ui_authoring/__init__.py)

Read-only A2UI authoring toolkit backed by the packaged skill and live catalog.

## Class `A2UIAuthoringToolkit`

Read-only package skill and live A2UI contract; no publishing or execution.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_max_tokens` | `int \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tool_prefix` | `str` |  |
| `auto_open` | `bool` |  |

### Method `A2UIAuthoringToolkit.describe_catalog`

Return current locally registered guidance/schema and optional declared renderer capabilities.

Unknown catalog or unavailable renderer returns an error ToolResult; no external URI fetches.

`describe_catalog(catalog_id: str = DEFAULT_CATALOG_ID, detail: Literal['guide', 'schema'] = 'guide', renderer: Literal['interactive-html', 'ssr_html', 'pdf', 'adaptive_cards'] | None = None) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `catalog_id` | `str` | `DEFAULT_CATALOG_ID` |  |
| `detail` | `Literal['guide', 'schema']` | `'guide'` |  |
| `renderer` | `Literal['interactive-html', 'ssr_html', 'pdf', 'adaptive_cards'] \| None` | `None` |  |

Returns: `ToolResult`

### Method `A2UIAuthoringToolkit.validate_surface`

Validate one create through wire and LLM-origin catalog checks; return normalized success or issues.

Never accept an origin override, execute actions, fetch linked data, persist or render the input.

`validate_surface(envelope: dict[str, Any], inline: bool = False) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `dict[str, Any]` |  |  |
| `inline` | `bool` | `False` |  |

Returns: `ToolResult`
