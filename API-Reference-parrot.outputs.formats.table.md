# parrot.outputs.formats.table

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/outputs/formats/table.py)

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Attribute `GRIDJS_SYSTEM_PROMPT`

## Attribute `IPYWIDGETS_AVAILABLE`

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Attribute `RICH_AVAILABLE`

## Class `TableRenderer`

Renderer for Tables supporting Rich (Terminal), HTML (Simple), and Grid.js.

### Method `TableRenderer.render`

Render table in the appropriate format.

`render(response: Any, table_mode: str = 'grid', title: str = '', environment: str = 'terminal', html_mode: str = 'partial', **kwargs) -> Tuple[Any, Optional[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |
| `table_mode` | `str` | `'grid'` |  |
| `title` | `str` | `''` |  |
| `environment` | `str` | `'terminal'` |  |
| `html_mode` | `str` | `'partial'` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[Any, Optional[Any]]` — Tuple[Any, Optional[Any]]: (raw_data_df, rendered_output)

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
