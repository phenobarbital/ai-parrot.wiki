# parrot_formdesigner.api.controls

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/parrot-formdesigner/src/parrot_formdesigner/api/controls.py)

HTTP handler for ``GET /api/v1/form-controls``.

Returns the registered form-control metadata as ``{"controls": [...]}``.
The registry is seeded by ``parrot_formdesigner.controls.builtin`` on
``import parrot_formdesigner.api``.

## Alias `get_controls`

Re-exported from [`parrot_formdesigner.controls.get_controls`](API-Reference-parrot_formdesigner.controls).

## Function `handle_form_controls`

GET /api/v1/form-controls — return the registered control metadata.

`handle_form_controls(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | Incoming aiohttp request. |

Returns: `web.Response` — JSON response ``{"controls": [<FieldControlMetadata.model_dump()>, ...]}``.

## Attribute `logger`
