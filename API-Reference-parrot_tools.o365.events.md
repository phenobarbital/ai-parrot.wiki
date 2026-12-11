# parrot_tools.o365.events

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/o365/events.py)

Office365 Tools Implementation.

Specific tools for interacting with Office365 services:
- CreateDraftMessage: Create email drafts
- CreateEvent: Create calendar events
- SearchEmail: Search through emails
- SendEmail: Send emails directly

## Class `CreateEventArgs`

Arguments for creating a calendar event.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `subject` | `str` |  |
| `start_datetime` | `str` |  |
| `end_datetime` | `str` |  |
| `timezone` | `str` |  |
| `body` | `Optional[str]` |  |
| `location` | `Optional[str]` |  |
| `attendees` | `Optional[List[str]]` |  |
| `is_online_meeting` | `bool` |  |
| `is_all_day` | `bool` |  |

## Class `CreateEventTool`

Tool for creating calendar events in Office365.

This tool creates calendar events with support for:
- Attendees and invitations
- Online meetings (Teams)
- All-day events
- Timezone handling
- Location and descriptions

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |

## Class `GetEventArgs`

Arguments for retrieving a single calendar event by ID.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `event_id` | `str` |  |
| `timezone` | `str` |  |

## Class `GetEventTool`

Tool for retrieving a single calendar event by its ID.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |

## Class `ListEventArgs`

Arguments for listing calendar events.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `start_datetime` | `Optional[str]` |  |
| `end_datetime` | `Optional[str]` |  |
| `top` | `Optional[int]` |  |
| `filter` | `Optional[str]` |  |
| `timezone` | `str` |  |

## Class `ListEventsTool`

Tool for listing events in the user's calendar.

Uses OData query parameters ($top, $filter) for customization and
`Prefer: outlook.timezone` header to control response timezones.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |

## Alias `O365Client`

Re-exported from [`parrot_tools.o365.base.O365Client`](API-Reference-parrot_tools.o365.base).

## Alias `O365Tool`

Re-exported from [`parrot_tools.o365.base.O365Tool`](API-Reference-parrot_tools.o365.base).

## Alias `O365ToolArgsSchema`

Re-exported from [`parrot_tools.o365.base.O365ToolArgsSchema`](API-Reference-parrot_tools.o365.base).

## Class `UpdateEventArgs`

Arguments for updating a calendar event.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `event_id` | `str` |  |
| `subject` | `Optional[str]` |  |
| `start_datetime` | `Optional[str]` |  |
| `end_datetime` | `Optional[str]` |  |
| `timezone` | `str` |  |
| `body` | `Optional[str]` |  |
| `location` | `Optional[str]` |  |
| `send_updates` | `Optional[bool]` |  |
| `is_online_meeting` | `Optional[bool]` |  |

## Class `UpdateEventTool`

Tool for updating an existing calendar event in Office365.

The update uses a PATCH operation, so only fields provided will be updated.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |
