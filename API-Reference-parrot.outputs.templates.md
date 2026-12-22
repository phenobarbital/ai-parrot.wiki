# parrot.outputs.templates

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/outputs/templates/__init__.py)

## Attribute `EXECUTIVE_SUMMARY_TEMPLATE`

## Class `ReportTemplate`

Defines a report template structure.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `template_path` | `Path` |  |  |
| `sections` | `List[TemplateSection]` |  |  |
| `css_path` | `Optional[Path]` | `None` |  |

### Method `ReportTemplate.get_section_prompts`

Generate prompts for LLM to fill each section.

`get_section_prompts() -> Dict[str, str]`

Returns: `Dict[str, str]`

## Class `TemplateRegistry`

Registry of available templates.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `templates_dir` | `Path` |  |  |

### Method `TemplateRegistry.register`

Register a template.

`register(template: ReportTemplate)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `template` | `ReportTemplate` |  |  |

### Method `TemplateRegistry.get`

Get a template by name.

`get(name: str) -> ReportTemplate`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `ReportTemplate`

### Method `TemplateRegistry.list`

List available templates.

`list() -> List[str]`

Returns: `List[str]`

## Class `TemplateSection`

Defines a fillable section in the template.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `content_type` | `str` |  |  |
| `required` | `bool` | `True` |  |
| `example` | `Optional[str]` | `None` |  |
