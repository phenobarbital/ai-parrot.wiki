# parrot.integrations.msteams.formdesigner_client

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/formdesigner_client.py)

FormDesigner read client (FEAT-734 M1): list, fetch and render forms over aiohttp.

## Class `FormDescriptor`

One row of GET {tp}/forms (handlers.py:851) — the picker's choice source.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `form_uid` | `uuid.UUID` |  |  |
| `form_id` | `str` |  |  |
| `title` | `str` |  |  |
| `description` | `str \| None` | `None` |  |
| `version` | `str \| None` | `None` |  |
| `source` | `str \| None` | `None` |  |
| `created_at` | `datetime \| None` | `None` |  |

## Class `FormDesignerClient`

Async read client for the FormDesigner REST surface (one lazily created session).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `str` |  |  |
| `api_base_path` | `str` | `'/api/v1'` |  |
| `timeout` | `float` | `15.0` |  |
| `session` | `aiohttp.ClientSession \| None` | `None` |  |

### Method `FormDesignerClient.list_forms`

GET ``{api}/{tenant}/forms`` and return its descriptors.

`list_forms(*, tenant: str, bearer_token: str | None) -> list[FormDescriptor]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `bearer_token` | `str \| None` |  |  |

Returns: `list[FormDescriptor]`

### Method `FormDesignerClient.get_form`

GET a full schema by its immutable form UUID.

`get_form(*, tenant: str, form_uid: uuid.UUID, bearer_token: str | None) -> FormSchema`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `form_uid` | `uuid.UUID` |  |  |
| `bearer_token` | `str \| None` |  |  |

Returns: `FormSchema`

### Method `FormDesignerClient.get_form_by_slug`

GET the form matching ``slug``, or ``None`` when no such form exists.

`get_form_by_slug(*, tenant: str, slug: str, bearer_token: str | None) -> FormDescriptor | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `slug` | `str` |  |  |
| `bearer_token` | `str \| None` |  |  |

Returns: `FormDescriptor | None`

### Method `FormDesignerClient.render_teams`

Render a form as a Teams card, optionally requesting one form section.

`render_teams(*, tenant: str, form_uid: uuid.UUID, bearer_token: str | None, section_index: int | None = None) -> RenderedCard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `form_uid` | `uuid.UUID` |  |  |
| `bearer_token` | `str \| None` |  |  |
| `section_index` | `int \| None` | `None` |  |

Returns: `RenderedCard`

### Method `FormDesignerClient.close`

Close the session when this client owns it.

`close() -> None`

## Class `FormDesignerError`

A FormDesigner read failed (HTTP status, timeout, oversize or malformed body).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |
| `status` | `int` | `0` |  |

## Class `FormReader`

Structural read surface shared by FormDesignerClient and LocalFormReader.

### Method `FormReader.list_forms`

`list_forms(*, tenant: str, bearer_token: str | None) -> list[FormDescriptor]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `bearer_token` | `str \| None` |  |  |

Returns: `list[FormDescriptor]`

### Method `FormReader.get_form`

`get_form(*, tenant: str, form_uid: uuid.UUID, bearer_token: str | None) -> FormSchema`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `form_uid` | `uuid.UUID` |  |  |
| `bearer_token` | `str \| None` |  |  |

Returns: `FormSchema`

### Method `FormReader.get_form_by_slug`

`get_form_by_slug(*, tenant: str, slug: str, bearer_token: str | None) -> FormDescriptor | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str` |  |  |
| `slug` | `str` |  |  |
| `bearer_token` | `str \| None` |  |  |

Returns: `FormDescriptor | None`

## Attribute `MAX_RESPONSE_BYTES`

Type: `int`

## Class `RenderedCard`

`?with_meta=true` envelope (render.py:215-236), or the local render's equivalent.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `dict[str, Any]` |  |  |
| `content_type` | `str` |  |  |
| `warnings` | `list[dict[str, Any]]` |  |  |
| `metadata` | `dict[str, Any]` |  |  |

## Function `parse_form_ref`

Return UUID-shaped references as UUIDs and all other references as slugs.

`parse_form_ref(ref: str | uuid.UUID) -> uuid.UUID | str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `str \| uuid.UUID` |  |  |

Returns: `uuid.UUID | str`
