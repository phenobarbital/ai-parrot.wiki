# parrot_tools.employees

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/employees.py)

Employee Hierarchy Tool for AI-Parrot.

Provides employee hierarchy operations as a unified tool interface
for AI agents and chatbots.

## Class `EmployeeAction`

Available employee hierarchy actions.

## Class `EmployeesTool`

Employee Hierarchy Tool for querying organizational structure.

This tool provides unified access to employee hierarchy operations through
the EmployeeHierarchyManager interface. It supports various queries including:
- Reporting relationships (managers, subordinates)
- Peer relationships (colleagues)
- Department and organizational context
- Hierarchical comparisons

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hierarchy_manager` | `EmployeeHierarchyManager` |  | Instance of EmployeeHierarchyManager |
| `name` | `Optional[str]` | `None` | Tool name (default: "employees_hierarchy") |
| `description` | `Optional[str]` | `None` | Tool description |
| `**kwargs` |  | `{}` | Additional arguments passed to AbstractTool |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `return_direct` | `bool` |  |

## Class `EmployeesToolArgsSchema`

Arguments schema for EmployeesTool.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `action` | `EmployeeAction` |  |
| `employee_id` | `str` |  |
| `other_employee_id` | `Optional[str]` |  |
| `include_details` | `bool` |  |
| `max_depth` | `Optional[int]` |  |
