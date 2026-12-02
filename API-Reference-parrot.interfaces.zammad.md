# parrot.interfaces.zammad

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/interfaces/zammad.py)

Zammad helpdesk interface via REST API v1.

Provides an async-first interface to Zammad servers for ticket, user,
article, and attachment operations. Supports Bearer token authentication
and "On Behalf Of" impersonation via a configurable HTTP header.

## Class `TicketCreatePayload`

Payload for creating a Zammad ticket.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  | Ticket title |
| `group` | `str` |  | Ticket group/queue |
| `customer` | `str` |  | Customer email or ID |
| `article_subject` | `Optional[str]` | `None` | Article subject |
| `article_body` | `str` |  | Article body text |
| `article_type` | `str` | `'note'` | Article type |
| `article_internal` | `bool` | `False` | Internal note flag |
| `priority_id` | `Optional[int]` | `None` | Priority ID |
| `state_id` | `Optional[int]` | `None` | State ID |
| `on_behalf_of` | `Optional[str]` | `None` | User ID/login/email for on-behalf-of header |
| `attachments` | `Optional[list[dict[str, str]]]` | `None` | Optional list of attachment dicts with 'filename', 'data' (base64-encoded content), and 'mime-type' keys, sent as part of the ticket's initial article. |

## Class `TicketUpdatePayload`

Payload for updating a Zammad ticket.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  | Ticket ID to update |
| `title` | `Optional[str]` | `None` | New title |
| `group` | `Optional[str]` | `None` | New group |
| `state_id` | `Optional[int]` | `None` | New state ID |
| `priority_id` | `Optional[int]` | `None` | New priority ID |
| `article_body` | `Optional[str]` | `None` | Article body for the update |
| `article_type` | `str` | `'note'` | Article type |
| `article_internal` | `bool` | `True` | Internal note flag |
| `on_behalf_of` | `Optional[str]` | `None` | User ID/login/email for on-behalf-of header |

## Class `UserCreatePayload`

Payload for creating a Zammad user.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `firstname` | `str` |  | First name |
| `lastname` | `str` |  | Last name |
| `email` | `str` |  | Email address |
| `organization` | `Optional[str]` | `None` | Organization name |
| `roles` | `list[str]` |  | Roles |
| `active` | `bool` | `True` | Active flag |

## Alias `ZAMMAD_DEFAULT_CATALOG`

Re-exported from [`parrot.conf.ZAMMAD_DEFAULT_CATALOG`](API-Reference-parrot.conf).

## Alias `ZAMMAD_DEFAULT_CUSTOMER`

Re-exported from [`parrot.conf.ZAMMAD_DEFAULT_CUSTOMER`](API-Reference-parrot.conf).

## Alias `ZAMMAD_DEFAULT_GROUP`

Re-exported from [`parrot.conf.ZAMMAD_DEFAULT_GROUP`](API-Reference-parrot.conf).

## Alias `ZAMMAD_DEFAULT_ROLE`

Re-exported from [`parrot.conf.ZAMMAD_DEFAULT_ROLE`](API-Reference-parrot.conf).

## Alias `ZAMMAD_INSTANCE`

Re-exported from [`parrot.conf.ZAMMAD_INSTANCE`](API-Reference-parrot.conf).

## Alias `ZAMMAD_ORGANIZATION`

Re-exported from [`parrot.conf.ZAMMAD_ORGANIZATION`](API-Reference-parrot.conf).

## Alias `ZAMMAD_TOKEN`

Re-exported from [`parrot.conf.ZAMMAD_TOKEN`](API-Reference-parrot.conf).

## Class `ZammadAuthError`

Raised when authentication fails (401 response).

## Class `ZammadConfig`

Configuration for Zammad API connection.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_url` | `str` |  | Zammad instance base URL |
| `token` | `str` |  | API token for authentication |
| `default_customer` | `Optional[str]` | `None` | Default customer email |
| `default_group` | `Optional[str]` | `None` | Default ticket group |
| `default_catalog` | `Optional[str]` | `None` | Default service catalog |
| `organization` | `Optional[str]` | `None` | Default organization |
| `default_role` | `str` | `'Customer'` | Default role for new users |
| `timeout` | `int` | `30` | Request timeout in seconds |
| `verify_ssl` | `bool` | `True` | Verify SSL certificates |
| `on_behalf_of_header` | `str` | `'From'` | Header name for on-behalf-of; use 'X-On-Behalf-Of' for older Zammad instances |
| `attachment_dir` | `Optional[str]` | `None` | Directory to save downloaded attachments; defaults to a temp dir |

## Class `ZammadConnectionError`

Raised on network or connection failures.

## Class `ZammadError`

Base exception for Zammad REST API errors.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  | Human-readable error message. |
| `status_code` | `Optional[int]` | `None` | HTTP status code returned by Zammad, if known. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `status_code` |  | HTTP status code returned by Zammad, if any. |

## Class `ZammadInterface`

Async interface for Zammad REST API v1.

Supports Bearer token authentication and "On Behalf Of" impersonation
via a configurable HTTP header (defaults to ``From``, configurable to
``X-On-Behalf-Of`` for older Zammad instances).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_url` | `str \| None` | `None` | Zammad instance base URL. |
| `token` | `str \| None` | `None` | API token for Bearer authentication. |
| `default_customer` | `str \| None` | `None` | Default customer email. |
| `default_group` | `str \| None` | `None` | Default ticket group. |
| `default_catalog` | `str \| None` | `None` | Default service catalog. |
| `organization` | `str \| None` | `None` | Default organization. |
| `default_role` | `str \| None` | `None` | Default role for new users. |
| `timeout` | `int \| None` | `None` | Request timeout in seconds (default 30). |
| `verify_ssl` | `bool \| None` | `None` | Verify SSL certificates (default True). |
| `on_behalf_of_header` | `str` | `'From'` | Header name for on-behalf-of impersonation. |
| `attachment_dir` | `str \| None` | `None` | Directory to save downloaded attachments; defaults to a temp dir. |

### Method `ZammadInterface.close`

Close the underlying aiohttp session explicitly.

`close() -> None`

### Method `ZammadInterface.list_tickets`

List tickets, optionally filtered by state.

`list_tickets(state_ids: list[int] | None = None, page: int = 1, per_page: int = 100) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state_ids` | `list[int] \| None` | `None` | Optional list of state IDs to filter by. |
| `page` | `int` | `1` | Page number (1-indexed). |
| `per_page` | `int` | `100` | Number of tickets per page. |

Returns: `dict[str, Any]` — A dict with keys ``tickets`` (list), ``page``, and ``per_page``.

### Method `ZammadInterface.get_ticket`

Retrieve a single ticket by ID.

`get_ticket(ticket_id: int, expand: bool = False) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  | Ticket ID. |
| `expand` | `bool` | `False` | Whether to request the enriched (``?expand=true``) view. |

Returns: `dict[str, Any]` — The ticket dict.

### Method `ZammadInterface.create_ticket`

Create a new ticket.

`create_ticket(payload: TicketCreatePayload) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `TicketCreatePayload` |  | Ticket creation payload. |

Returns: `dict[str, Any]` — The created ticket dict.

### Method `ZammadInterface.update_ticket`

Update an existing ticket.

`update_ticket(payload: TicketUpdatePayload) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `TicketUpdatePayload` |  | Ticket update payload. |

Returns: `dict[str, Any]` — The updated ticket dict.

### Method `ZammadInterface.delete_ticket`

Delete a ticket by ID.

`delete_ticket(ticket_id: int) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  | Ticket ID to delete. |

### Method `ZammadInterface.search_tickets`

Search tickets by query string.

`search_tickets(query: str, page: int = 1, per_page: int = 100) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Zammad search query string. |
| `page` | `int` | `1` | Page number (1-indexed). |
| `per_page` | `int` | `100` | Number of results per page (sent as Zammad's ``limit``). |

Returns: `dict[str, Any]` — A dict with keys ``tickets`` (list), ``page``, and ``per_page``.

### Method `ZammadInterface.get_user`

Retrieve a single user by ID.

`get_user(user_id: int, expand: bool = False) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `int` |  | User ID. |
| `expand` | `bool` | `False` | Whether to request the enriched (``?expand=true``) view. |

Returns: `dict[str, Any]` — The user dict.

### Method `ZammadInterface.get_current_user`

Retrieve the authenticated user (the API token's owner).

`get_current_user() -> dict[str, Any]`

Returns: `dict[str, Any]` — The current user dict.

### Method `ZammadInterface.search_users`

Search users by query string.

`search_users(query: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Zammad search query string. |

Returns: `list[dict[str, Any]]` — A list of matching user dicts.

### Method `ZammadInterface.create_user`

Create a new user.

`create_user(payload: UserCreatePayload) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `UserCreatePayload` |  | User creation payload. |

Returns: `dict[str, Any]` — The created user dict.

### Method `ZammadInterface.update_user`

Update an existing user.

`update_user(user_id: int, data: dict) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `int` |  | User ID to update. |
| `data` | `dict` |  | Fields to update. |

Returns: `dict[str, Any]` — The updated user dict.

### Method `ZammadInterface.get_articles`

List all articles for a ticket.

`get_articles(ticket_id: int) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  | Ticket ID. |

Returns: `list[dict[str, Any]]` — A list of article dicts.

### Method `ZammadInterface.get_attachment`

Download an attachment and save it to ``attachment_dir``.

`get_attachment(ticket_id: int, article_id: int, attachment_id: int) -> tuple[bytes, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ticket_id` | `int` |  | Ticket ID the attachment belongs to. |
| `article_id` | `int` |  | Article ID the attachment belongs to. |
| `attachment_id` | `int` |  | Attachment ID. |

Returns: `tuple[bytes, str]` — A tuple of ``(binary_data, file_path)``.

Raises:

- `ZammadAuthError` — On a 401 response.
- `ZammadError` — On any other non-2xx response.
- `ZammadConnectionError` — On network or connection failures.
