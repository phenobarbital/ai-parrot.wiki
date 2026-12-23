# parrot.outputs.formats.template_report

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-visualizations/src/parrot/outputs/formats/template_report.py)

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `TemplateEngine`

Re-exported from [`parrot.template.engine.TemplateEngine`](API-Reference-parrot.template.engine).

## Class `TemplateReportRenderer`

Renders AI output using Jinja2 templates via the TemplateEngine.

Supports both file-based templates and in-memory templates via add_template().

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `template_engine` | `Optional[TemplateEngine]` | `None` | Optional TemplateEngine instance. If not provided, |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `template_engine` | `TemplateEngine` | Lazy initialization of TemplateEngine if not provided. |

### Method `TemplateReportRenderer.add_template`

Add an in-memory template to the engine.

`add_template(name: str, content: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Template name (e.g., 'report.html', 'summary.md') |
| `content` | `str` |  | Jinja2 template content |

### Method `TemplateReportRenderer.render`

Renders data using a Jinja2 template asynchronously.

`render(data: Any, **kwargs: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  | The data to render. Can be: - dict: passed directly to template - Pydantic model: converted via model_dump() - dataclass: converted via asdict() - any object with attributes: accessible in template |
| `**kwargs` | `Any` | `{}` | Additional arguments: - template: (required) Template name to use - template_engine: (optional) Override the default engine - Additional kwargs are passed to the template context |

Returns: `str` — Rendered template content as string

Raises:

- `ValueError` — If template is not provided or not found

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
