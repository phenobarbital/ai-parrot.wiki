# parrot.outputs.a2ui.inline.emitter

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/inline/emitter.py)

Inline A2UI component emitter (FEAT-755).

Turns the component config the LLM authored in the main turn into a validated A2UI
envelope on ``response.a2ui_envelope``, stamped with the surface-level
``parrot_presentation`` marker so a renderer knows it was produced as an inline chat
answer rather than inferring it from the root component.

NEVER raises (spec G3): every failure is a ``degraded`` outcome and the caller's
existing ``DEFAULT`` degradation takes over.

## Class `InlineEmitOutcome`

What the emitter did, for logging and for ``response.metadata['a2ui_inline']``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `status` | `Literal['emitted', 'degraded']` |  |
| `component` | `str` |  |
| `reason` | `Optional[str]` |  |
| `surface_id` | `Optional[str]` |  |

## Attribute `PRESENTATION_EXTENSION`

Type: `Final[str]`

## Function `emit_inline_component`

Author, validate and attach an inline A2UI envelope. Never raises.

The pipeline checks the inline allowlist, extracts and checks the authored config,
validates a surface through :func:`build_surface`, serializes it, and finalizes the
response. ``response.metadata['a2ui_inline']`` is written on normal emitted and
degraded outcomes.

`emit_inline_component(response: Any, component: str, *, frame: Any | None = None, surface_id: Optional[str] = None) -> InlineEmitOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | An AIMessage-like response object mutated only on success. |
| `component` | `str` |  | Requested catalog component name. |
| `frame` | `Any \| None` | `None` | Optional source frame used by feasibility rules. |
| `surface_id` | `Optional[str]` | `None` | Optional caller-supplied surface identifier. |

Returns: `InlineEmitOutcome` — The emitted or degraded outcome.

## Function `extract_component_config`

Pull the component config off ``response``.

``response.structured_output`` is primary. Pydantic-like models are dumped with
aliases and without ``None`` values; dictionaries are used directly. Text in
``response.output`` and then ``response.content`` is retained as a fallback for
providers which do not honor structured output on tool-using turns.

`extract_component_config(response: Any) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | An AIMessage-like response object. |

Returns: `Optional[dict[str, Any]]` — The extracted component configuration, or ``None`` when none parses.

## Function `presentation_extension`

Return the surface-level marker payload for ``component``.

`presentation_extension(component: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `str` |  | Catalog component name. |

Returns: `dict[str, Any]` — The renderer-facing inline presentation marker.
