# parrot.models.infographic_templates

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/models/infographic_templates.py)

Infographic Template Definitions.

Templates define the expected block sequence for an infographic,
allowing users to select a pre-built layout and get deterministic
structure from the LLM output.

Users can also define custom templates programmatically.

## Class `BlockSpec`

Specification for a single block slot in a template.

Tells the LLM what type of block to generate and provides
constraints/hints for that slot.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `block_type` | `BlockType` |  | Expected block type for this slot |
| `required` | `bool` |  | Whether this block must be present |
| `description` | `Optional[str]` |  | Hint for the LLM about what content this slot should contain |
| `min_items` | `Optional[int]` |  | Minimum number of items (for lists, hero_cards, timeline, progress) |
| `max_items` | `Optional[int]` |  | Maximum number of items |
| `constraints` | `Optional[Dict[str, str]]` |  | Additional constraints passed to the LLM (e.g., {'chart_type': 'bar'}) |

## Alias `BlockType`

Re-exported from [`parrot.models.infographic.BlockType`](API-Reference-parrot.models.infographic).

## Class `InfographicTemplate`

Defines the structure and block order for an infographic layout.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Template identifier (e.g., 'basic', 'executive') |
| `description` | `str` |  | Human-readable template description |
| `block_specs` | `List[BlockSpec]` |  | Ordered list of block specifications |
| `default_theme` | `Optional[str]` |  | Default color theme for this template |
| `js_bundles` | `Optional[List[JSBundle]]` | `None` | Optional list of JavaScript bundles this template may use.  Consumed by the enhance pipeline (SRI whitelist) and the HTML-serving CSP builder.  Built-in templates leave this None. (FEAT-197) |

### Method `InfographicTemplate.to_prompt_instruction`

Generate LLM prompt instructions from this template.

`to_prompt_instruction() -> str`

Returns: `str` — Formatted string describing the expected block structure.

## Class `InfographicTemplateRegistry`

Registry of available infographic templates.

Provides built-in templates and allows users to register custom ones.

### Method `InfographicTemplateRegistry.register`

Register a custom template.

`register(template: InfographicTemplate) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `template` | `InfographicTemplate` |  | The template to register. |

### Method `InfographicTemplateRegistry.get`

Get a template by name.

`get(name: str) -> InfographicTemplate`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Template identifier. |

Returns: `InfographicTemplate` — The matching InfographicTemplate.

Raises:

- `KeyError` — If template name is not found.

### Method `InfographicTemplateRegistry.list_templates`

List all registered template names.

`list_templates() -> List[str]`

Returns: `List[str]` — Sorted list of template names.

### Method `InfographicTemplateRegistry.list_templates_detailed`

List all templates with descriptions.

`list_templates_detailed() -> List[Dict[str, str]]`

Returns: `List[Dict[str, str]]` — List of dicts with 'name' and 'description' keys.

## Alias `JSBundle`

Re-exported from [`parrot.models.infographic.JSBundle`](API-Reference-parrot.models.infographic).

## Attribute `TEMPLATE_BASIC`

## Attribute `TEMPLATE_COMPARISON`

## Attribute `TEMPLATE_CREW_REPORT`

## Attribute `TEMPLATE_DASHBOARD`

## Attribute `TEMPLATE_EXECUTIVE`

## Attribute `TEMPLATE_FINANCIAL_VARIANCE`

## Attribute `TEMPLATE_MINIMAL`

## Attribute `TEMPLATE_MULTI_TAB`

## Attribute `TEMPLATE_TIMELINE_REPORT`

## Attribute `infographic_registry`
