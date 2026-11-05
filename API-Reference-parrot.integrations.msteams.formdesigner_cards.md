# parrot.integrations.msteams.formdesigner_cards

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-integrations/src/parrot/integrations/msteams/formdesigner_cards.py)

Adaptive Cards for FormDesigner form serving (FEAT-734 M3).

## Alias `DEFAULT_ADAPTIVE_CARD_VERSION`

Re-exported from [`parrot.outputs.cards.spec.DEFAULT_ADAPTIVE_CARD_VERSION`](API-Reference-parrot.outputs.cards.spec).

## Alias `FormDescriptor`

Re-exported from [`parrot.integrations.msteams.formdesigner_client.FormDescriptor`](API-Reference-parrot.integrations.msteams.formdesigner_client).

## Attribute `PICKER_ACTION_KEY`

Type: `str`

## Attribute `PICKER_GET_FORM`

Type: `str`

## Function `append_render_warnings`

Return a copy of ``card`` with a visible degradation note when needed.

`append_render_warnings(card: dict[str, Any], warnings: Sequence[dict[str, Any]], *, locale: str = 'en') -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `dict[str, Any]` |  |  |
| `warnings` | `Sequence[dict[str, Any]]` |  |  |
| `locale` | `str` | `'en'` |  |

Returns: `dict[str, Any]`

## Function `build_empty_forms_card`

Build an empty-state card for a tenant with no forms.

`build_empty_forms_card(*, locale: str = 'en') -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `locale` | `str` | `'en'` |  |

Returns: `dict[str, Any]`

## Function `build_error_card`

Build an attention-styled card from a caller-supplied safe message.

`build_error_card(message: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |

Returns: `dict[str, Any]`

## Function `build_form_not_found_card`

Build a card for a slug or UUID that matches no form.

`build_form_not_found_card(ref: str, *, locale: str = 'en') -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `str` |  |  |
| `locale` | `str` | `'en'` |  |

Returns: `dict[str, Any]`

## Function `build_login_required_card`

Build a card explaining that ``/login`` is required.

`build_login_required_card(*, locale: str = 'en') -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `locale` | `str` | `'en'` |  |

Returns: `dict[str, Any]`

## Function `build_picker_card`

Build a form picker with one tenant-tagged submit action.

`build_picker_card(forms: Sequence[FormDescriptor], *, tenant: str, locale: str = 'en', version: str = DEFAULT_ADAPTIVE_CARD_VERSION) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `forms` | `Sequence[FormDescriptor]` |  |  |
| `tenant` | `str` |  |  |
| `locale` | `str` | `'en'` |  |
| `version` | `str` | `DEFAULT_ADAPTIVE_CARD_VERSION` |  |

Returns: `dict[str, Any]`
