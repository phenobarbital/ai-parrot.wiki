# parrot_formdesigner.core.public_access

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/core/public_access.py)

Per-form public response controls (FEAT-730).

Typed ``FormSchema.public_access`` block: open/closed, close date, response cap,
one-response-per-key-question and the completion action. ``None`` on the form
means no policy (today's behaviour).

## Class `AvailabilityState`

Body of ``GET …/forms/{form_uid}/availability``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `accepting` | `bool` |  |  |
| `reason` | `Literal['form_closed', 'response_limit_reached'] \| None` | `None` |  |
| `completion` | `CompletionAction \| None` | `None` |  |

## Class `CompletionAction`

What the respondent sees after a successful submit.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `Literal['message', 'redirect']` | `'message'` |  |
| `message` | `LocalizedString \| None` | `None` |  |
| `redirect_url` | `str \| None` | `None` |  |

## Alias `LocalizedString`

Re-exported from [`parrot_formdesigner.core.types.LocalizedString`](API-Reference-parrot_formdesigner.core.types).

## Class `PublicAccessConfig`

Per-form response policy (``FormSchema.public_access``).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `accepting_responses` | `bool` | `True` |  |
| `closes_at` | `datetime \| None` | `None` |  |
| `max_responses` | `int \| None` | `None` |  |
| `unique_key_field` | `str \| None` | `None` |  |
| `completion` | `CompletionAction \| None` | `None` |  |

## Attribute `RejectionReason`

## Function `evaluate_open`

Return ``"form_closed"`` when the form is closed at ``now``, else ``None``.

`evaluate_open(config: PublicAccessConfig | None, *, now: datetime) -> Literal['form_closed'] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `PublicAccessConfig \| None` |  |  |
| `now` | `datetime` |  |  |

Returns: `Literal['form_closed'] | None`

## Function `normalize_key_value`

``None`` for blank/missing (None, "", whitespace, [], {}); strings returned stripped.

`normalize_key_value(value: Any) -> Any | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  |  |

Returns: `Any | None`
