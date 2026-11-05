# parrot.outputs.cards.attachment

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/outputs/cards/attachment.py)

Bot Framework attachment envelope helpers.

## Attribute `AC_CONTENT_TYPE`

## Function `build_attachment`

Wrap a rendered Adaptive Card JSON payload in a Bot Framework attachment.

`build_attachment(card: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `dict[str, Any]` |  | A JSON-serializable Adaptive Card payload (e.g. the output of :func:`parrot.outputs.cards.renderer.render`). |

Returns: `dict[str, Any]` — A Bot Framework attachment envelope with ``contentType`` set to the Adaptive Card content type and ``content`` set to ``card``.

## Function `build_attachment_from_spec`

Render a :class:`CardSpec` and wrap it in a Bot Framework attachment.

`build_attachment_from_spec(spec: Any) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `Any` |  | The :class:`~parrot.outputs.cards.spec.CardSpec` to render. |

Returns: `dict[str, Any]` — A Bot Framework attachment envelope wrapping the rendered card.
