# parrot_tools.interfaces.gigsmart.models.common

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/interfaces/gigsmart/models/common.py)

Common / shared models — Relay pagination generics and OAuth token.

All models in this module are pure Pydantic v2 data classes with no
dependencies on GigSmart-specific types. They are reused across every
API surface.

## Class `OAuthToken`

Parsed OAuth 2.1 token response from the GigSmart token endpoint.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `access_token` | `str` |  |  |
| `token_type` | `str` | `'bearer'` |  |
| `expires_in` | `int` |  |  |
| `refresh_token` | `str \| None` | `None` |  |
| `scope` | `str` |  |  |
| `expires_at` | `datetime \| None` | `None` |  |

### Method `OAuthToken.is_expired`

Return True if the token has passed its expiry time.

`is_expired() -> bool`

Returns: `bool`

### Method `OAuthToken.needs_refresh`

Return True if the token expires within *threshold_seconds*.

`needs_refresh(threshold_seconds: int = 120) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `threshold_seconds` | `int` | `120` |  |

Returns: `bool`

## Class `RelayConnection`

A Relay pagination connection wrapping a list of typed edges.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `edges` | `list[RelayEdge[T]]` |  |  |
| `page_info` | `RelayPageInfo` |  |  |

### Method `RelayConnection.nodes`

Return the unwrapped list of node objects from all edges.

`nodes() -> list[T]`

Returns: `list[T]`

## Class `RelayEdge`

A single edge in a Relay connection.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `T` |  |  |
| `cursor` | `str \| None` | `None` |  |

## Class `RelayPageInfo`

GraphQL Relay PageInfo fragment.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `has_next_page` | `bool` |  |  |
| `has_previous_page` | `bool` | `False` |  |
| `start_cursor` | `str \| None` | `None` |  |
| `end_cursor` | `str \| None` | `None` |  |

## Attribute `T`
