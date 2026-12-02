# parrot_tools.interfaces.gigsmart.models.location

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/gigsmart/models/location.py)

Pydantic v2 models for GigSmart locations API surface.

## Class `AddOrganizationLocationInput`

Input for the ``addOrganizationLocation`` mutation.

All instances are immutable (``frozen=True``) for safe passing as
GraphQL variables.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str` |  |  |
| `name` | `str` |  |  |
| `place_id` | `str \| None` | `None` |  |
| `address` | `str \| None` | `None` |  |
| `primary_contact_id` | `str \| None` | `None` |  |
| `payment_method_id` | `str \| None` | `None` |  |
| `arrival_instructions` | `str \| None` | `None` |  |
| `location_instructions` | `str \| None` | `None` |  |

## Class `OrganizationLocation`

A location belonging to a GigSmart organisation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `name` | `str` |  |  |
| `state` | `str` |  |  |
| `latitude` | `float \| None` | `None` |  |
| `longitude` | `float \| None` | `None` |  |
| `created_at` | `datetime \| None` | `None` |  |

## Class `PlaceResult`

A single address suggestion from the placeAutocomplete query.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |
| `place_id` | `str` |  |  |
| `place_provider` | `str` |  |  |
