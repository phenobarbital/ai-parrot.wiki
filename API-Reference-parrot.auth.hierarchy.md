# parrot.auth.hierarchy

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/auth/hierarchy.py)

Bounded Postgres employee hierarchy queries (FEAT-999).

## Alias `EMPLOYEES_TABLE`

Re-exported from [`parrot.conf.EMPLOYEES_TABLE`](API-Reference-parrot.conf).

## Class `EmployeeHierarchyService`

Employee hierarchy read straight from Postgres ``EMPLOYEES_TABLE`` (FEAT-999).

Only rows with ``status = 'Active'`` are queried; key ``associate_id``, parent
``reports_to_associate_id``. Values are always bound parameters; the table name
is validated as ``[schema.]table`` on construction.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str \| None` | `None` | Optional Postgres DSN. Defaults to ``parrot.conf.default_dsn``. |
| `table` | `str \| None` | `None` | Optional ``[schema.]table`` identifier. Defaults to ``parrot.conf.EMPLOYEES_TABLE``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `MAX_DEPTH` | `int` |  |

### Method `EmployeeHierarchyService.get_employee`

Return the active employee or ``None``; database errors propagate.

`get_employee(employee_id: str) -> EmployeeRecord | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | The employee's ``associate_id``. |

Returns: `EmployeeRecord | None` — The active ``EmployeeRecord``, or ``None`` if not found or blank.

### Method `EmployeeHierarchyService.get_superiors`

Return managers nearest first (``level`` 1, 2, ...), bounded by ``MAX_DEPTH``.

`get_superiors(employee_id: str, levels: int | None = None) -> list[EmployeeRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | The employee's ``associate_id``. |
| `levels` | `int \| None` | `None` | Maximum number of upward hops. ``None`` uses ``MAX_DEPTH``; values above ``MAX_DEPTH`` are clamped. |

Returns: `list[EmployeeRecord]` — List of active superiors ordered by ascending ``level``.

Raises:

- `ValueError` — If ``levels`` is less than ``1`` (or not an integer).

### Method `EmployeeHierarchyService.get_direct_reports`

Return active direct reports, or an empty list.

`get_direct_reports(employee_id: str) -> list[EmployeeRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | The manager's ``associate_id``. |

Returns: `list[EmployeeRecord]` — List of active direct reports (each with ``level=1``).

### Method `EmployeeHierarchyService.get_subordinates`

Return the active subtree up to ``depth`` levels (``None`` uses ``MAX_DEPTH``).

`get_subordinates(employee_id: str, depth: int | None = None) -> list[EmployeeRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | Root manager's ``associate_id``. |
| `depth` | `int \| None` | `None` | Maximum number of downward hops. ``None`` uses ``MAX_DEPTH``; values above ``MAX_DEPTH`` are clamped. |

Returns: `list[EmployeeRecord]` — List of active subordinates ordered by ascending ``level``.

Raises:

- `ValueError` — If ``depth`` is less than ``1`` (or not an integer).

### Method `EmployeeHierarchyService.get_colleagues`

Return active peers sharing the employee's manager, excluding self.

Employees with no manager (or a self-referential manager) have no peers.

`get_colleagues(employee_id: str) -> list[EmployeeRecord]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | The employee's ``associate_id``. |

Returns: `list[EmployeeRecord]` — List of active colleagues sharing the same non-null manager.

### Method `EmployeeHierarchyService.is_manager`

Return whether the employee has at least one active direct report.

`is_manager(employee_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | The employee's ``associate_id``. |

Returns: `bool` — ``True`` if at least one other active employee reports to ``employee_id``.

### Method `EmployeeHierarchyService.reports_to`

Return whether ``manager_id`` appears in ``employee_id``'s bounded chain.

`reports_to(employee_id: str, manager_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | Subordinate employee's ``associate_id``. |
| `manager_id` | `str` |  | Candidate superior's ``associate_id``. |

Returns: `bool` — ``True`` when ``manager_id`` is an active ancestor within ``MAX_DEPTH``.

### Method `EmployeeHierarchyService.same_department`

Return whether two active employees share the same known department.

`same_department(employee_id: str, other_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | First employee's ``associate_id``. |
| `other_id` | `str` |  | Second employee's ``associate_id``. |

Returns: `bool` — ``True`` when both employees are active and have identical non-blank departments; ``False`` if either is missing or has no department.

### Method `EmployeeHierarchyService.get_relationship`

Classify the relationship between two employees.

Precedence: ``same_person`` -> ``manages`` -> ``reports_to`` ->
``colleagues`` -> ``same_department`` -> ``none``.

`get_relationship(employee_id: str, other_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | Subject employee's ``associate_id``. |
| `other_id` | `str` |  | Other employee's ``associate_id``. |

Returns: `dict[str, Any]` — ``{"relationship": <kind>, "level": int | None}`` where ``level`` is set only for ``manages`` and ``reports_to``.

## Class `EmployeeRecord`

An active EMPLOYEES_TABLE row with its distance from the subject.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `employee_id` | `str` |  | Employee identifier mapped from ``associate_id``. |
| `associate_oid` | `str \| None` | `None` | Optional associate object identifier. |
| `display_name` | `str \| None` | `None` | Employee display name, if known. |
| `email` | `str \| None` | `None` | Corporate email mapped from ``corporate_email``. |
| `job_code` | `str \| None` | `None` | Employee job code, if known. |
| `position_id` | `str \| None` | `None` | Employee position identifier, if known. |
| `department` | `str \| None` | `None` | Employee department name or code, if known. |
| `program` | `str \| None` | `None` | Employee program/region mapped from ``region``. |
| `reports_to` | `str \| None` | `None` | Direct manager identifier mapped from ``reports_to_associate_id``. |
| `level` | `int` | `0` | Traversal distance from the queried employee (``0`` for direct lookups and colleagues, ``1+`` for reporting chains). |

## Alias `default_dsn`

Re-exported from [`parrot.conf.default_dsn`](API-Reference-parrot.conf).
