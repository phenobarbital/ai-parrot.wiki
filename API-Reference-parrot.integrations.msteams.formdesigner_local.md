# parrot.integrations.msteams.formdesigner_local

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/msteams/formdesigner_local.py)

In-process FormDesigner reader for mode="local" (FEAT-734): authorize, then FormRegistry + TeamsFormRenderer.

## Alias `FormDescriptor`

Re-exported from [`parrot.integrations.msteams.formdesigner_client.FormDescriptor`](API-Reference-parrot.integrations.msteams.formdesigner_client).

## Alias `FormDesignerError`

Re-exported from [`parrot.integrations.msteams.formdesigner_client.FormDesignerError`](API-Reference-parrot.integrations.msteams.formdesigner_client).

## Alias `LocalFormAuthorizer`

Re-exported from [`parrot.integrations.msteams.formdesigner_identity.LocalFormAuthorizer`](API-Reference-parrot.integrations.msteams.formdesigner_identity).

## Class `LocalFormReader`

FormReader over an embedded FormRegistry; membership is checked before every registry call.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `Any` |  |  |
| `authorizer` | `LocalFormAuthorizer \| None` |  |  |
| `user_id_resolver` | `Callable[[], str \| None]` |  |  |
| `public_base_url` | `str \| None` |  |  |
| `signing_secret` | `str \| None` |  |  |
| `api_base_path` | `str` | `'/api/v1'` |  |

### Method `LocalFormReader.list_forms`

List the tenant's forms after the membership check.

`list_forms(*, tenant: str, bearer_token: str | None) -> list[FormDescriptor]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `bearer_token` | `str \| None` |  |  |

Returns: `list[FormDescriptor]`

### Method `LocalFormReader.get_form`

Fetch one form by uid after the membership check; 404 when absent.

`get_form(*, tenant: str, form_uid: uuid.UUID, bearer_token: str | None) -> FormSchema`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `form_uid` | `uuid.UUID` |  |  |
| `bearer_token` | `str \| None` |  |  |

Returns: `FormSchema`

### Method `LocalFormReader.get_form_by_slug`

Resolve a slug to a descriptor after the membership check; ``None`` when absent.

`get_form_by_slug(*, tenant: str, slug: str, bearer_token: str | None) -> FormDescriptor | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `slug` | `str` |  |  |
| `bearer_token` | `str \| None` |  |  |

Returns: `FormDescriptor | None`

### Method `LocalFormReader.render_teams`

Render with a fresh, signing TeamsFormRenderer; refuse when unsigned output would result.

`render_teams(*, tenant: str, form_uid: uuid.UUID, bearer_token: str | None, section_index: int | None = None) -> RenderedCard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `form_uid` | `uuid.UUID` |  |  |
| `bearer_token` | `str \| None` |  |  |
| `section_index` | `int \| None` | `None` |  |

Returns: `RenderedCard`

## Alias `RenderedCard`

Re-exported from [`parrot.integrations.msteams.formdesigner_client.RenderedCard`](API-Reference-parrot.integrations.msteams.formdesigner_client).
