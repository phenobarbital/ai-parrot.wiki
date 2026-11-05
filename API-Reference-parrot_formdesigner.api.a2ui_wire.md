# parrot_formdesigner.api.a2ui_wire

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/api/a2ui_wire.py)

A2UI wire helpers for the form endpoints (FEAT-544, TASK-3074).

Spec: ``sdd/specs/a2ui-form-output-renderer.spec.md``, §3 Module 4.

Pure helper module the form endpoints (``FormAPIHandler.submit_data`` /
``.validate``, TASK-3075/3076) call to detect an inbound A2UI v1.0
renderer->agent ``action`` envelope, unwrap it into field_id-keyed answers,
and build the outbound A2UI replies. Framing mirrors ``A2UIHandler``
(``ai-parrot-server/handlers/a2ui.py``): a single envelope is the response
body; several are wrapped as ``{"messages": [...]}``.

``ai-parrot`` (and therefore ``parrot.outputs.a2ui``) is an OPTIONAL
dependency of parrot-formdesigner — every ``parrot.*`` symbol is imported
lazily, inside :func:`_a2ui_ns`. :func:`is_a2ui_request` in particular must
NEVER raise: it returns ``False`` (the legacy JSON path) whenever
``parrot.outputs.a2ui`` is not importable.

## Class `A2UIActionSubmission`

Answers unwrapped from an inbound A2UI ``action`` envelope.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `surface_id` | `str` |  | The surface the action originated from. |
| `action_name` | `str` |  | ``"form.submit"`` or ``"form.validate"``. |
| `source_component_id` | `str` |  | The component that triggered the event. |
| `answers` | `dict[str, Any]` |  | field_id-keyed answers (JSON-Pointer tokens unescaped). |
| `raw_context` | `dict[str, Any]` |  | The action's raw ``context`` dict, for callers that need something beyond ``answers`` (e.g. ``form_uid``). |

## Class `A2UIWireError`

Raised when an inbound A2UI envelope cannot be unwrapped.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `int` |  |  |
| `envelope` | `dict[str, Any]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `status` |  | The HTTP status the caller should reply with. |
| `envelope` |  | A ready-to-serialize generic A2UI ``error`` envelope (``{"version": "v1.0", "error": {...}}``). |

## Attribute `A2UI_CANCEL_ACTION`

## Attribute `A2UI_MAX_BODY_BYTES`

## Attribute `A2UI_SUBMIT_ACTION`

## Attribute `A2UI_VALIDATE_ACTION`

## Alias `FormSchema`

Re-exported from [`parrot_formdesigner.core.schema.FormSchema`](API-Reference-parrot_formdesigner.core.schema).

## Function `a2ui_response`

Frame one or more A2UI envelopes into an aiohttp response.

A single envelope is returned as the body with
``Content-Type: application/a2ui+json``; several (or zero) are wrapped
as ``{"messages": [...]}`` with ``Content-Type: application/json``
(mirrors ``A2UIHandler``'s framing).

`a2ui_response(envelopes: list[dict[str, Any]], *, status: int) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelopes` | `list[dict[str, Any]]` |  | The envelopes to send (each already ``serialize()``d). |
| `status` | `int` |  | The HTTP status code for the response. |

Returns: `web.Response` — The framed ``web.Response``.

## Function `confirmation`

Build the A2UI reply for a 200 (submission summary + status update).

`confirmation(surface_id: str, result: dict[str, Any], *, message: str = 'Form submitted.') -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `surface_id` | `str` |  | The surface to address the confirmation to. |
| `result` | `dict[str, Any]` |  | The legacy submit result dict — only ``submission_id``, ``is_valid``, ``forwarded``, and ``forward_status`` are echoed. |
| `message` | `str` | `'Form submitted.'` | The confirmation text for the ``root-status`` ``Text``. |

Returns: `list[dict[str, Any]]` — An ``updateDataModel{path: "/submission"}`` envelope, followed by an ``updateComponents`` envelope replacing ``root-status``.

## Alias `field_id_from_pointer_token`

Re-exported from [`parrot_formdesigner.renderers.a2ui.field_id_from_pointer_token`](API-Reference-parrot_formdesigner.renderers.a2ui).

## Alias `field_pointer`

Re-exported from [`parrot_formdesigner.renderers.a2ui.field_pointer`](API-Reference-parrot_formdesigner.renderers.a2ui).

## Function `is_a2ui_request`

Detect whether an inbound request is speaking the A2UI wire.

True when ``Content-Type: application/a2ui+json``, OR the JSON body's
top level is ``{"version": "v1.0", "action": {...}}``. Anything else
(including ai-parrot being unavailable) is the legacy JSON path.

`is_a2ui_request(request: web.Request, body: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | The incoming aiohttp request. |
| `body` | `Any` |  | The already-parsed JSON body (``dict`` for the legacy path). |

Returns: `bool` — ``True`` if this is an A2UI request, else ``False``. Never raises.

## Function `is_a2ui_surface_body`

Return whether a request body is an A2UI ``createSurface`` envelope.

``Content-Type: application/a2ui+json`` is sufficient to select the
surface import path. JSON requests also select it when their top-level
object is a v1.0 ``createSurface`` envelope. This helper deliberately
has no ``parrot.*`` imports so detection works without the optional A2UI
extra installed.

`is_a2ui_surface_body(request: web.Request, body: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |
| `body` | `Any` |  |  |

Returns: `bool`

## Function `unwrap_action`

Unwrap an inbound A2UI ``action`` envelope into field_id-keyed answers.

`unwrap_action(form: FormSchema, body: dict[str, Any]) -> A2UIActionSubmission`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  | The form the envelope is submitted against (its ``form_uid`` determines the expected ``surfaceId``). |
| `body` | `dict[str, Any]` |  | The parsed request body (an A2UI v1.0 envelope dict). |

Returns: `A2UIActionSubmission` — The unwrapped :class:`A2UIActionSubmission`.

Raises:

- `A2UIWireError` — (status 400) on a malformed envelope, a missing/
wrong-named action, a surfaceId mismatch, or non-dict answers.

## Function `validation_errors`

Build the A2UI reply for a 422 (per-field errors + a data-model update).

`validation_errors(surface_id: str, errors: dict[str, list[str] | str]) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `surface_id` | `str` |  | The surface to address the errors to. |
| `errors` | `dict[str, list[str] \| str]` |  | field_id -> message(s). ``"__unknown__"`` (unknown-field rejections) and ``"_metadata"`` address ``path == "/answers"``. |

Returns: `list[dict[str, Any]]` — One ``error{code: "VALIDATION_FAILED"}`` envelope per field, plus a trailing ``updateDataModel{path: "/errors"}`` envelope.
