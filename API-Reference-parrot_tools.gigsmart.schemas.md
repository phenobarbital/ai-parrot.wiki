# parrot_tools.gigsmart.schemas

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/gigsmart/schemas.py)

Pydantic input schemas for GigSmartToolkit @tool_schema decorators.

One schema class per tool method — used to validate LLM tool call arguments
before they are forwarded to the GraphQL client.

## Class `AddConversationMessageInput`

Input for add_conversation_message tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `engagement_id` | `str` |  | Engagement ID for the conversation thread. |
| `body` | `str` |  | Message body text. |

## Class `AddOrganizationLocationInput`

Input for add_organization_location tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str` |  | Target organization ID. |
| `name` | `str` |  | Location name (1-120 chars). |
| `place_id` | `str \| None` | `None` | Geocoder place ID. |
| `address` | `str \| None` | `None` | Raw address string (if no place_id). |
| `arrival_instructions` | `str \| None` | `None` | Worker arrival notes. |
| `location_instructions` | `str \| None` | `None` | On-site instructions. |

## Class `AddOrganizationPositionInput`

Input for add_organization_position tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str` |  | Target organization ID. |
| `name` | `str` |  | Position name. |
| `category_id` | `str \| None` | `None` | GigSmart gig category ID. |
| `description` | `str \| None` | `None` | Position description. |
| `pay_rate` | `str \| None` | `None` | Pay rate as ISO-4217 string (e.g. '20.00'). |
| `pay_schedule` | `str \| None` | `None` | FIXED, HOURLY, or INFO_REQUIRED. |

## Class `ApproveTimesheetInput`

Input for approve_timesheet tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `timesheet_id` | `str` |  | Timesheet ID to approve. |
| `mutation_lock` | `str \| None` | `None` | Optimistic concurrency lock token. |

## Class `GetEngagementInput`

Input for get_engagement tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `engagement_id` | `str` |  | Engagement ID (e.g. eng_xxx). |

## Class `GetGigInput`

Input for get_gig tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gig_id` | `str` |  | Gig ID (e.g. gig_xxx). |

## Class `GetGigSummaryInput`

Input for get_gig_summary tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gig_id` | `str` |  | Gig ID to get a full summary for. |

## Class `GetOrganizationInput`

Input for get_organization tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str` |  | Organization ID (e.g. org_xxx). |

## Class `GetPositionInput`

Input for get_position tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `position_id` | `str` |  | Position ID (e.g. pos_xxx). |

## Class `GetTimesheetInput`

Input for get_timesheet tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `timesheet_id` | `str` |  | Timesheet ID (e.g. engts_xxx). |

## Class `ListEngagementStatesInput`

Input for list_engagement_states tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `engagement_id` | `str` |  | Engagement ID. |

## Class `ListEngagementsInput`

Input for list_engagements tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gig_id` | `str` |  | Gig ID. |
| `first` | `int` | `25` | Maximum engagements to return. |
| `after` | `str \| None` | `None` | Pagination cursor. |
| `state_filter` | `str \| None` | `None` | Filter by engagement state. |

## Class `ListGigsInput`

Input for list_gigs tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str` |  | Organization ID. |
| `first` | `int` | `25` | Maximum gigs to return. |
| `after` | `str \| None` | `None` | Pagination cursor. |
| `state_filter` | `str \| None` | `None` | Filter by gig state (e.g. ACTIVE, UPCOMING). |

## Class `ListLocationsInput`

Input for list_locations tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str` |  | Organization ID. |
| `first` | `int` | `25` | Maximum locations to return. |
| `after` | `str \| None` | `None` | Pagination cursor. |

## Class `ListOrganizationsInput`

Input for list_organizations tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `first` | `int` | `25` | Maximum number of orgs to return. |
| `after` | `str \| None` | `None` | Pagination cursor. |
| `filter_name` | `str \| None` | `None` | Filter organizations by name substring. |

## Class `ListPositionsInput`

Input for list_positions tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str` |  | Organization ID. |
| `first` | `int` | `25` | Maximum positions to return. |
| `after` | `str \| None` | `None` | Pagination cursor. |

## Class `ListTimesheetsInput`

Input for list_timesheets tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `engagement_id` | `str` |  | Engagement ID. |

## Class `PlaceAutocompleteInput`

Input for place_autocomplete tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `search_text` | `str` |  | Address search text for autocomplete. |

## Class `PostShiftInput`

Input for post_shift tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str` |  | Organization ID. |
| `position_id` | `str` |  | Organization position ID. |
| `location_id` | `str` |  | Organization location ID. |
| `starts_at` | `datetime` |  | Shift start time (ISO-8601 with timezone). |
| `ends_at` | `datetime` |  | Shift end time (ISO-8601 with timezone). |
| `slots_available` | `int` | `1` | Number of worker slots. |
| `pay_rate` | `str \| None` | `None` | Pay rate override (e.g. '22.50'). |
| `description` | `str \| None` | `None` | Shift description. |

## Class `RemoveTimesheetDisputeInput`

Input for remove_timesheet_dispute tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `timesheet_id` | `str` |  | Timesheet ID to reject/send back for worker resubmission. |

## Class `SearchGigsInput`

Input for search_gigs tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Search query text. |
| `location` | `str \| None` | `None` | Location filter string. |
| `radius_miles` | `float \| None` | `None` | Search radius in miles. |
| `first` | `int` | `25` | Maximum results. |

## Class `TransitionEngagementInput`

Input for transition_engagement tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `engagement_id` | `str` |  | Engagement ID to transition. |
| `action` | `str` |  | Action: HIRE, ACCEPT, START, END, CANCEL, OFFER, PAUSE, RESUME, etc. |
| `cancel_conflicting` | `bool \| None` | `None` | Cancel conflicting engagements. |

## Class `TransitionGigInput`

Input for transition_gig tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gig_id` | `str` |  | Gig ID to transition. |
| `action` | `str` |  | Transition action: CANCEL, CLOSE, MARK_AS_COMPLETE, or PUBLISH. |
