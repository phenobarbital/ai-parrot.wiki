# parrot_tools.interfaces.gigsmart.models.position

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/gigsmart/models/position.py)

Pydantic v2 models for GigSmart positions API surface.

## Class `AddOrganizationPositionInput`

Input for the ``addOrganizationPosition`` mutation.

All instances are immutable (``frozen=True``) for safe passing as
GraphQL variables.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `organization_id` | `str` |  |  |
| `name` | `str \| None` | `None` |  |
| `description` | `str \| None` | `None` |  |
| `pay_rate` | `str \| None` | `None` |  |
| `pay_schedule` | `Literal['FIXED', 'HOURLY', 'INFO_REQUIRED'] \| None` | `None` |  |
| `gig_category_id` | `str \| None` | `None` |  |
| `gig_position_id` | `str \| None` | `None` |  |
| `state` | `str \| None` | `None` |  |
| `accepts_tips` | `bool \| None` | `None` |  |
| `requires_vehicle` | `bool \| None` | `None` |  |
| `estimated_mileage` | `float \| None` | `None` |  |

## Class `Position`

A GigSmart organisation position template.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `name` | `str \| None` | `None` |  |
| `description` | `str \| None` | `None` |  |
| `pay_rate` | `str \| None` | `None` |  |
| `created_at` | `datetime \| None` | `None` |  |
