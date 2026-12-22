# parrot.auth.resolver

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/auth/resolver.py)

Permission resolvers for granular tool/toolkit access control.

This module provides the resolver abstraction and default implementations:
- AbstractPermissionResolver: Pluggable ABC for permission checks
- DefaultPermissionResolver: RBAC implementation with hierarchy and LRU cache
- AllowAllResolver: Development/testing resolver (allows everything)
- DenyAllResolver: Lockdown resolver (denies restricted tools)
- PBACPermissionResolver: PBAC-backed Layer 2 safety net via PolicyEvaluator

The resolver is the single point of truth for "can this user execute this tool?"
It supports both Layer 1 (filtering) and Layer 2 (enforcement) permission checks.

## Class `AbstractPermissionResolver`

Pluggable resolver for tool permission checks.

This ABC defines the interface for permission resolution. Implementations
can use different backends (in-memory, Redis, database) and different
permission models (RBAC, ABAC, custom).

The two main methods serve different enforcement layers:
- can_execute(): Layer 2 reactive enforcement per tool call
- filter_tools(): Layer 1 preventive filtering at agent startup

### Method `AbstractPermissionResolver.can_execute`

Check if user in context may execute the tool.

This is the Layer 2 reactive check called before each tool execution.

`can_execute(context: PermissionContext, tool_name: str, required_permissions: set[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  | The permission context with user session and metadata. |
| `tool_name` | `str` |  | Name of the tool being executed. |
| `required_permissions` | `set[str]` |  | Set of permissions required by the tool. If empty, the tool is unrestricted. |

Returns: `bool` — True if the user is allowed to execute the tool, False otherwise.

### Method `AbstractPermissionResolver.filter_tools`

Return subset of tools the user is allowed to execute.

This is the Layer 1 preventive filter called when building the tool
list for the LLM context. Unauthorized tools are removed before the
LLM sees them.

Default implementation iterates tools and calls can_execute() for each.
Subclasses may override for bulk optimization.

`filter_tools(context: PermissionContext, tools: list[Any]) -> list[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  | The permission context with user session and metadata. |
| `tools` | `list[Any]` |  | List of tool objects (must have .name attribute and optional ._required_permissions attribute). |

Returns: `list[Any]` — Filtered list containing only tools the user can execute.

## Class `AllowAllResolver`

Resolver that allows all tool executions.

Use this for development/testing or when permission checks are
handled elsewhere (e.g., at the API gateway level).

### Method `AllowAllResolver.can_execute`

Always returns True.

`can_execute(context: PermissionContext, tool_name: str, required_permissions: set[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  |  |
| `tool_name` | `str` |  |  |
| `required_permissions` | `set[str]` |  |  |

Returns: `bool`

## Class `DefaultPermissionResolver`

Reference RBAC implementation with LRU-cached role expansion.

This resolver implements role-based access control with hierarchical
role expansion. Roles can imply other roles (e.g., 'admin' implies
'write' which implies 'read').

The expansion is cached using LRU cache for performance. Cache is
per-resolver-instance; role hierarchy changes require a new resolver.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `role_hierarchy` | `Optional[dict[str, set[str]]]` | `None` | Dict mapping roles to their implied permissions. Keys are role names, values are sets of implied roles/permissions. If None, no hierarchy is used (direct matching only). |
| `cache_size` | `int` | `256` | Maximum number of role expansions to cache. Default 256 should be sufficient for most deployments. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `cache_info` | `Any` | Return cache statistics for monitoring. |

### Method `DefaultPermissionResolver.can_execute`

Check if user has any of the required permissions.

Unrestricted tools (empty required_permissions) are always allowed.
Otherwise, uses OR logic: any matching permission grants access.

`can_execute(context: PermissionContext, tool_name: str, required_permissions: set[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  | The permission context with user session. |
| `tool_name` | `str` |  | Name of the tool (for logging/audit, not used in check). |
| `required_permissions` | `set[str]` |  | Set of permissions, any of which grants access. |

Returns: `bool` — True if tool is unrestricted or user has any required permission.

### Method `DefaultPermissionResolver.clear_cache`

Clear the role expansion cache.

Call this if the role hierarchy has been modified and you want
to invalidate cached expansions without creating a new resolver.

`clear_cache() -> None`

## Class `DenyAllResolver`

Resolver that denies all tool executions.

Use this for lockdown scenarios or as a fail-safe default.

### Method `DenyAllResolver.can_execute`

Always returns False for restricted tools, True for unrestricted.

`can_execute(context: PermissionContext, tool_name: str, required_permissions: set[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  |  |
| `tool_name` | `str` |  |  |
| `required_permissions` | `set[str]` |  |  |

Returns: `bool`

## Class `PBACPermissionResolver`

PBAC-backed permission resolver — Layer 2 safety net.

Wraps navigator-auth's ``PolicyEvaluator`` and implements the
``AbstractPermissionResolver`` interface so that tool executions are
checked against YAML-defined PBAC policies.

**Role in the architecture**:
Primary enforcement (Layer 1) happens at the handler level via
``Guardian.filter_resources()``.  This resolver provides defense-in-depth
by re-checking policies inside ``AbstractTool.execute()`` (Layer 2).
A denial at this layer indicates that a tool slipped through the handler
filter — it is logged as a warning for audit purposes.

Both this resolver and the handler-level Guardian MUST share the same
``PolicyEvaluator`` instance (wired by ``setup_pbac()``) to guarantee
consistent decisions.

Example::

    resolver = PBACPermissionResolver(evaluator=evaluator)
    tool_manager.set_resolver(resolver)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `evaluator` | `PolicyEvaluator` |  | A ``PolicyEvaluator`` instance (shared with Guardian). |
| `logger` | `Optional[logging.Logger]` | `None` | Optional logger; defaults to ``logging.getLogger(__name__)``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `logger` |  | Standard Python logger for denial audit events. |

### Method `PBACPermissionResolver.can_execute`

Layer 2 PBAC check — evaluate tool execution permission.

Bridges ``PermissionContext`` to ``EvalContext`` and delegates to
``PolicyEvaluator.check_access()``.  Logs a warning on denial to
provide an audit trail for tools that bypassed the handler filter.

`can_execute(context: PermissionContext, tool_name: str, required_permissions: set[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  | The permission context carrying user session and metadata. |
| `tool_name` | `str` |  | Name of the tool being executed. |
| `required_permissions` | `set[str]` |  | Set of required permissions declared on the tool.  For PBAC, policies supersede these declarations; this parameter is not used in the PBAC evaluation but is part of the interface contract. |

Returns: `bool` — ``True`` if the PBAC policy allows execution, ``False`` otherwise.

### Method `PBACPermissionResolver.filter_tools`

Layer 1 PBAC filter — batch filter tools by policy.

Collects tool names, delegates to ``PolicyEvaluator.filter_resources()``
for efficient batch evaluation, and returns only the allowed subset.

`filter_tools(context: PermissionContext, tools: list[Any]) -> list[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `PermissionContext` |  | The permission context carrying user session and metadata. |
| `tools` | `list[Any]` |  | List of tool objects that each have a ``.name`` attribute. |

Returns: `list[Any]` — Filtered list containing only tools the user is permitted to execute.

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `to_eval_context`

Re-exported from [`parrot.auth.permission.to_eval_context`](API-Reference-parrot.auth.permission).
