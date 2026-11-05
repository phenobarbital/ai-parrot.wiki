# parrot.knowledge.ontology.tool_dispatcher

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/ontology/tool_dispatcher.py)

Jinja2-based tool call dispatcher for the ontology pipeline (FEAT-158).

``ToolCallDispatcher`` bridges graph traversal results to real tool invocations:

1. **Empty-team gate** — checks ``spec.empty_team_behavior`` before rendering.
2. **Jinja2 rendering** — renders ``ToolCallSpec.parameters`` with safety
   filters and the ``(graph, ctx, extras)`` namespace. Uses ``StrictUndefined``
   so missing bindings raise ``RenderError`` instead of silently producing
   ``"Undefined"``.
3. **Tool resolution** — calls ``ToolManager.get_tool(f"{toolkit}.{method}")``.
4. **Tool invocation** — calls ``tool.execute(**rendered, _permission_context=perm_ctx)``
   so the toolkit's own ``_pre_execute`` hook (e.g., ``JiraToolkit._pre_execute``
   at ``jiratoolkit.py:866``) resolves user-scoped OAuth credentials.

**PermissionContext**: ``ToolCallDispatcher`` resolves the existing
``parrot.auth.permission.PermissionContext`` class. The dispatcher builds one
from the ``user_context`` dict so toolkit hooks can read ``.user_id`` and
``.channel``. A ``UserSession`` (required by ``PermissionContext``) is created
with the user_id and an empty ``tenant_id`` / ``roles``. For production flows,
the concrete agent should override ``_get_permission_context()`` on
``OntologyRAGMixin`` to return a pre-built ``PermissionContext`` directly; this
dispatcher handles the plain-dict path.

**Credential resolution**: the dispatcher does NOT call ``CredentialResolver``
directly. Toolkits own their resolver; the dispatcher only forwards
``_permission_context``.

**autoescape=False**: Intentional. Outputs are JQL / plain-string query
parameters, not HTML. Safety lives in per-filter escapers (``jql_quote``,
``jira_accounts``, etc.).

## Alias `AuthorizationRequired`

Re-exported from [`parrot.auth.exceptions.AuthorizationRequired`](API-Reference-parrot.auth.exceptions).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Class `RenderError`

Raised when Jinja2 template rendering fails (e.g., ``StrictUndefined``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `str` |  |  |
| `message` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `field` |  | The parameter field whose template triggered the error. |
| `message` |  | The original ``UndefinedError`` or rendering message. |

## Class `ToolCallDispatcher`

Renders and invokes a tool call specified by a ``ToolCallSpec``.

Uses a single shared ``jinja2.Environment`` with ``StrictUndefined`` and
the following registered safety filters:

- ``jql_quote``: escape a value for JQL string literals.
- ``jira_accounts``: validate and join Jira accountIds.
- ``join_ids``: join ``_id`` values from a list of dicts.
- ``map_attr``: extract an attribute from each dict in a list.
- ``json``: serialize a value to a JSON string.

**autoescape=False** is intentional. Outputs are non-HTML query strings;
safety lives in the per-filter escapers above.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_manager` | `ToolManager` |  | The ``ToolManager`` instance used for tool resolution. |

### Method `ToolCallDispatcher.dispatch`

Render parameters and invoke the tool specified by ``spec``.

Steps:
1. **Empty-team gate**: if ``graph_result`` is empty, handle according
   to ``spec.empty_team_behavior``.
2. **Render parameters**: render each value in ``spec.parameters`` as
   a Jinja2 template with ``(graph, ctx, extras)`` namespaces.
3. **Resolve tool**: call ``ToolManager.get_tool(f"{toolkit}.{method}")``.
4. **Invoke**: call ``tool.execute(**rendered, _permission_context=perm_ctx)``.
   ``AuthorizationRequired`` propagates unchanged for the Mixin to handle.

`dispatch(spec: ToolCallSpec, graph_result: list[dict[str, Any]], user_context: dict[str, Any], extras: dict[str, Any] | None = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `ToolCallSpec` |  | ``ToolCallSpec`` from the matched ``TraversalPattern``. |
| `graph_result` | `list[dict[str, Any]]` |  | Results from graph traversal. |
| `user_context` | `dict[str, Any]` |  | Session data (``user_id``, ``channel``, …). |
| `extras` | `dict[str, Any] \| None` | `None` | Optional caller-supplied extras passed into the template namespace as ``extras.*``. |

Returns: `dict[str, Any]` — ``{spec.result_binding: tool_output}``

Raises:

- `RenderError` — When a template variable is undefined (StrictUndefined)
or rendering otherwise fails.
- `ValueError` — When the tool is not registered, or when
``empty_team_behavior="fail"`` and ``graph_result`` is empty.
- `AuthorizationRequired` — When the toolkit's ``_pre_execute`` hook
cannot resolve OAuth credentials. Propagated unchanged.

## Alias `ToolCallSpec`

Re-exported from [`parrot.knowledge.ontology.schema.ToolCallSpec`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Alias `UserSession`

Re-exported from [`parrot.auth.permission.UserSession`](API-Reference-parrot.auth.permission).

## Function `jira_accounts`

Render a comma-separated list of Jira accountIds for a JQL clause.

Validates each element's ``jira_account_id`` field before inclusion.
Raises ``ValueError`` if any accountId has an unexpected shape.

`jira_accounts(team: list[dict[str, Any]]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `team` | `list[dict[str, Any]]` |  | List of dicts, each expected to have a ``jira_account_id`` key. |

Returns: `str` — Comma-separated string of quoted accountIds suitable for a JQL ``assignee in (...)`` clause. Members without a valid accountId are silently skipped.

Raises:

- `ValueError` — If any accountId fails the format validation
(``[A-Za-z0-9:_\-]+``).

## Function `join_ids`

Join the values of a given key across a list of dicts.

`join_ids(items: list[dict[str, Any]], key: str = '_id', sep: str = ',') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `list[dict[str, Any]]` |  | List of dicts. |
| `key` | `str` | `'_id'` | Key to extract from each dict. |
| `sep` | `str` | `','` | Separator string. |

Returns: `str` — Joined string of extracted values.

## Function `jql_quote`

Escape a value for safe inclusion as a JQL string literal.

Wraps the value in double quotes and escapes embedded double quotes and
backslashes (adversarial input mitigation).

Example::

    >>> jql_quote('Jesús" OR project="OTHER')
    '"Jesús\" OR project=\"OTHER"'

`jql_quote(value: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  | Any value to escape. |

Returns: `str` — A safely double-quoted string for use in a JQL expression.

## Function `map_attr`

Extract a single attribute from each dict in a list.

`map_attr(items: list[dict[str, Any]], key: str) -> list[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `list[dict[str, Any]]` |  | List of dicts. |
| `key` | `str` |  | Attribute key to extract. |

Returns: `list[Any]` — List of extracted values (``None`` for missing keys).
