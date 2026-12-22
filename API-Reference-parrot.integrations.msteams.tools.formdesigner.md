# parrot.integrations.msteams.tools.formdesigner

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/msteams/tools/formdesigner.py)

FormDesigner toolkit (FEAT-734 M6): list and resolve forms; the channel sends the card.

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `FormDesignerError`

Re-exported from [`parrot.integrations.msteams.formdesigner_client.FormDesignerError`](API-Reference-parrot.integrations.msteams.formdesigner_client).

## Class `FormDesignerToolkit`

Lists and resolves FormDesigner forms for the current tenant.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `FormReader` |  |  |
| `tenant_resolver` | `Callable[[], str \| None]` |  |  |
| `bearer_resolver` | `Callable[[], str \| None]` |  |  |
| `enqueue_card` | `Callable[[uuid.UUID], bool \| None]` |  |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `FormDesignerToolkit.formdesigner_list_forms`

List the forms available in the caller's tenant.

Returns {"tenant": str, "forms": [{"form_uid", "form_id", "title",
"description"}]}. Use it to find a form before asking for it by slug.

`formdesigner_list_forms() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `FormDesignerToolkit.formdesigner_get_form`

Resolve ONE form by slug or form_uid and queue its card for sending.

`form` is a slug (e.g. "store-visit") or a form_uid. Returns
{"form_uid", "form_id", "title", "sections", "field_count",
"card_pending": true}; the Adaptive Card is sent by the channel, so do
not describe the form's fields back to the user.

`formdesigner_get_form(form: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `str` |  |  |

Returns: `dict[str, Any]`

## Alias `FormReader`

Re-exported from [`parrot.integrations.msteams.formdesigner_client.FormReader`](API-Reference-parrot.integrations.msteams.formdesigner_client).

## Alias `parse_form_ref`

Re-exported from [`parrot.integrations.msteams.formdesigner_client.parse_form_ref`](API-Reference-parrot.integrations.msteams.formdesigner_client).
