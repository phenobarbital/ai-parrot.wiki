# parrot_tools.interfaces.gigsmart.models.gig

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/gigsmart/models/gig.py)

Pydantic v2 models for GigSmart gigs (shifts) API surface.

## Class `Gig`

A GigSmart shift/gig resource.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `name` | `str \| None` | `None` |  |
| `starts_at` | `datetime` |  |  |
| `ends_at` | `datetime` |  |  |
| `current_state` | `dict` |  |  |
| `slots_available` | `int \| None` | `None` |  |

## Attribute `GigStateAction`

## Attribute `GigStateName`

## Class `PostShiftInput`

Input for the ``postShift`` mutation.

All instances are immutable (``frozen=True``) for safe passing as
GraphQL variables.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str` |  |  |
| `organization_position_id` | `str` |  |  |
| `organization_location_id` | `str` |  |  |
| `starts_at` | `datetime` |  |  |
| `ends_at` | `datetime` |  |  |
| `pay_rate` | `str \| None` | `None` |  |
| `slots_available` | `int` | `1` |  |
| `description` | `str \| None` | `None` |  |
| `requester_id` | `str \| None` | `None` |  |

## Class `TransitionGigInput`

Input for the ``transitionGig`` mutation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gig_id` | `str` |  |  |
| `action` | `GigStateAction` |  |  |
