# parrot_tools.demo_workforce

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/demo_workforce.py)

Read-only synthetic workforce toolkit.

## Class `DemoWorkforceToolkit`

Serve synthetic workforce data without network access or writes.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fixture` | `dict[str, Any]` |  | Mapping containing the five synthetic workforce collections. |
| `**kwargs` | `Any` | `{}` | Configuration forwarded to ``AbstractToolkit``. |

### Method `DemoWorkforceToolkit.employee_profile`

Return a synthetic profile, or an explicit not-found result.

`employee_profile(employee_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | Employee identifier in ``E000`` format. |

Returns: `dict[str, Any]` — Synthetic employee data and provenance metadata.

Raises:

- `ValueError` — If ``employee_id`` is malformed.

### Method `DemoWorkforceToolkit.employees_by_department`

Return a stable synthetic directory for one department.

`employees_by_department(department: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `department` | `str` |  | Exact department name from the fixture. |

Returns: `list[dict[str, Any]]` — Employee entries sorted by employee identifier, each with provenance.

Raises:

- `ValueError` — If ``department`` is empty or not a string.

### Method `DemoWorkforceToolkit.labor_records`

Filter one employee's synthetic labor records by an inclusive ISO period.

`labor_records(employee_id: str, record_kind: Literal['contracts', 'time_entries', 'leave_balances', 'absences'], start_date: str | None = None, end_date: str | None = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | Employee identifier in ``E000`` format. |
| `record_kind` | `Literal['contracts', 'time_entries', 'leave_balances', 'absences']` |  | One of the four supported labor record collections. |
| `start_date` | `str \| None` | `None` | Optional inclusive period start in ISO ``YYYY-MM-DD`` form. |
| `end_date` | `str \| None` | `None` | Optional inclusive period end in ISO ``YYYY-MM-DD`` form. |

Returns: `dict[str, Any]` — An explicit status and only the selected employee's matching records.

Raises:

- `ValueError` — If an identifier, kind, or period is invalid.
