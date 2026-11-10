# parrot.mcp.principal_guard

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/mcp/principal_guard.py)

Principal resolution + tenant binding + `_pctx_var` publication.

FEAT-477, Module 3 (identity half — spec §2 Overview #4, §3 Module 3, §8).

Converts whichever auth path fired (`AuthMethod.OAUTH2_EXTERNAL` via
introspection, or `AuthMethod.API_KEY`) into a single `PermissionContext`
and publishes it on the **existing** `_pctx_var` contextvar
(`parrot/auth/context.py:33`) — the same one `DatasetManager` and
`DatabaseQueryTool` already read, so every downstream guard inherits the
MCP caller's identity with no signature changes anywhere.

**Tenant precedence (spec §8, with its correction applied):**
``token_info["tenant_id"]`` -> ``token_info["org_id"]`` ->
``AgentMCPMountConfig.default_tenant_id`` -> **fail closed** (401). Neither
claim is populated by navigator-auth today — the mount default is the only
live path — but the claim lookups are written forward-compatibly. The wire
``client_id`` is the ``client_uid`` and is **never** used as a tenant.

**PBAC filtering, re-verification and audit (FEAT-477 TASK-2605, spec OQ6,
goal G6).** ``PBACGuard`` filters ``tools/list`` per principal and
re-verifies every ``tools/call`` against the *same* canonical resource,
``mcp:agent:{name}:tool:{tool}`` — the list is never trusted as an
authorization record. Deny-by-default throughout, consistent with
``setup_pbac()``'s ``PolicyEffect.DENY``: navigator-auth's upstream access
gate is keyed ``(user_id, client_uid)`` and cannot express a per-agent
grant, so this is the **only** place per-agent/per-tool authorization can
happen (OQ6 — load-bearing, not defense-in-depth).

Every ``tools/call`` is recorded via an injectable ``audit_sink`` callback
carrying exactly the fields the spec requires — principal, agent, tool,
argument hash (never raw arguments), decision, duration. **Deliberately not
a direct call to** ``parrot.security.audit_ledger.AuditLedger.append()``:
that ledger's schema (``user_id, channel, tool, provider,
key_fingerprint``, derived from real ``credential_material``) exists for
*credentialed tool invocations* (a resolved secret's fingerprint) and has
no field for a PBAC decision, a duration, or an argument hash — forcing
those into ``provider``/``credential_material`` would either misrepresent
the entry as a credential event or silently discard the very fields this
task must record. ``audit_ledger_sink()`` below provides an explicit,
documented bridge for callers that still want every PBAC decision
mirrored into a shared ``AuditLedger`` for correlation. (See this task's
Completion Note for the full rationale.) ``parrot.auth.audit`` — the
**deprecated** module — is never imported here.

## Attribute `AuditHook`

## Attribute `AuditSink`

## Attribute `MCP_CHANNEL`

## Class `PBACGuard`

Per-agent PBAC enforcement wrapping one mounted server's tools.

Filters `tools/list` per principal and re-verifies every `tools/call`
against the same canonical resource the list was filtered against —
the list is never trusted as an authorization record (spec OQ6).
Deny-by-default: no resolver configured, a resolver error, or an
unknown tool name all deny.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Configured agent name (used to build canonical resources and audit entries). |
| `server` | `Any` |  | The per-agent server whose `.tools` (`dict[str, MCPToolAdapter]`) this guard filters/re-verifies against. |
| `resolver` | `PBACResolver \| None` | `None` | Optional `(pctx, resource, required_permissions) -> bool` PBAC resolver — the `PBACPermissionResolver.can_execute` shape. `None` (default) denies every call (deny-by-default when PBAC is not wired in yet). |
| `audit_sink` | `AuditSink \| None` | `None` | Optional callback invoked with every `tools/call` decision (see `AuditSink`). `None` (default) only logs. |
| `mount_config` | `Any` | `None` | Optional `AgentMCPMountConfig` (TASK-2601), read for its `max_result_tokens` mount-default cap and `call_deadline_seconds` (spec §3 Module 3, goals G7/G8 — TASK-2606). `None` falls back to `result_policy`'s own defaults (`DEFAULT_MAX_RESULT_TOKENS`, 240s). |
| `resource_resolver` | `Callable[[str], str] \| None` | `None` | Optional `(tool_name) -> str` overriding how a tool name is turned into a canonical PBAC resource. Defaults to `resource_for(agent_name, tool_name)` — the single-agent shape. Pass `resource_from_aggregate` (or an equivalent) for a guard wrapping an *aggregate* server, whose tool names already carry the owning agent as a `{agent}__{tool}` prefix; without this override an aggregate guard would double-prefix its own `agent_name` and never resolve to the real per-agent resource. |

### Method `PBACGuard.resource_for`

Build the canonical PBAC resource for `tool_name`.

Uses `resource_resolver` when this guard was built with one
(e.g. an aggregate guard's `resource_from_aggregate`); otherwise
the module-level `resource_for`, bound to this guard's agent.

`resource_for(tool_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |

Returns: `str`

### Method `PBACGuard.resource_from_aggregate`

See module-level `resource_from_aggregate` (agent-agnostic).

`resource_from_aggregate(aggregate_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aggregate_name` | `str` |  |  |

Returns: `str`

### Method `PBACGuard.tools_list`

Policy-filtered `tools/list` — omits tools `pctx` may not call.

`tools_list(params: dict[str, Any], pctx: PermissionContext) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `dict[str, Any]` |  | The `tools/list` request params (unused; kept for interface symmetry with `MCPServerBase.handle_tools_list`). |
| `pctx` | `PermissionContext` |  | The caller's resolved `PermissionContext`. |

Returns: `dict[str, Any]` — `{"tools": [...]}`, restricted to permitted tools.

### Method `PBACGuard.tools_call`

Re-verified, audited, size/deadline-policed `tools/call`.

Never trusts `tools/list` as an authorization record — re-evaluates
policy against the same canonical resource independently. Deny-by
-default for an unknown tool name. Wraps adapter execution with
`call_deadline_seconds` (TASK-2606, G7) and applies the per-tool
(else mount-default) result-size policy to a successful response
(TASK-2606, G8).

`tools_call(params: dict[str, Any], pctx: PermissionContext) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `dict[str, Any]` |  | The `tools/call` request params (`name`, `arguments`). |
| `pctx` | `PermissionContext` |  | The caller's resolved `PermissionContext`. |

Returns: `dict[str, Any]` — The (possibly size-policed) tool result on success, or a clean `{"isError": True}` payload (never a stack trace) on denial or timeout.

## Attribute `PBACResolver`

## Function `audit_ledger_sink`

Bridge PBAC audit entries into a shared `AuditLedger` (best effort).

`AuditLedger.append()` (`security/audit_ledger.py:338`) is shaped for
*credentialed tool invocations* — `user_id`, `channel`, `tool`,
`provider`, and a `key_fingerprint` derived from real credential
material. It has no field for a PBAC decision, a duration, or an
argument hash, so this bridge folds the decision into `provider`
(a free-text field) and the duration/argument hash into
`credential_material` purely as fingerprint input — `credential_material`
is **not** a real credential here, only opaque correlation input, and
the ledger entry itself does not literally carry the duration/hash
back out. Callers that need those fields queryable in plain text
should read the entries handed to their own `audit_sink` instead;
this bridge is for teams that specifically want every PBAC decision
to *also* show up in the shared ledger for cross-referencing.

`audit_ledger_sink(ledger: Any) -> AuditSink`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ledger` | `Any` |  | An `AuditLedger` instance. |

Returns: `AuditSink` — An `AuditSink` callable suitable for `PBACGuard(audit_sink=...)`.

## Function `published_principal`

Publish `pctx` on `_pctx_var` for the duration of the `async with` block.

Always resets the contextvar in a `finally` — a leaked principal
across requests is a security bug.

`published_principal(pctx: PermissionContext) -> AsyncIterator[PermissionContext]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pctx` | `PermissionContext` |  | The `PermissionContext` to publish. |

Returns: `AsyncIterator[PermissionContext]`

## Function `resolve_principal`

Resolve `request["mcp_user"]` into a `PermissionContext`.

Both auth paths (`AuthMethod.OAUTH2_EXTERNAL`'s introspection and
`AuthMethod.API_KEY`) yield an equivalent `PermissionContext` — same
shape, same `channel`.

`resolve_principal(request: Any, mount_config: Any, *, audit_hook: AuditHook | None = None) -> PermissionContext | web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Any` |  | The inbound request. Only `request.get("mcp_user")` is read — any object exposing that (a real `aiohttp.web.Request` populated by `_authenticate_request`, or a plain dict in tests) works. |
| `mount_config` | `Any` |  | The `AgentMCPMountConfig` for this mount. |
| `audit_hook` | `AuditHook \| None` | `None` | Optional callback invoked with a decision payload on failure (e.g. `{"decision": "principal_unresolved", ...}`). `None` (default) skips auditing — TASK-2605 wires the real `AuditLedger`-backed hook in. |

Returns: `PermissionContext | web.Response` — A `PermissionContext` on success, or a 401 `web.Response` when the principal or tenant cannot be resolved (fail closed).

## Function `resolve_tenant`

Resolve the tenant id for a call, per the spec §8 precedence.

`resolve_tenant(token_info: dict[str, Any], mount_config: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token_info` | `dict[str, Any]` |  | The `token_info` dict from `request["mcp_user"]` (present for `AuthMethod.OAUTH2_EXTERNAL`; empty for `AuthMethod.API_KEY`, which carries no token introspection). |
| `mount_config` | `Any` |  | The `AgentMCPMountConfig` for this mount, read for its `default_tenant_id` fallback. |

Returns: `str | None` — The resolved tenant id, or `None` if every path is exhausted (caller must fail closed — never default to `"default"`/`""`).

## Function `resource_for`

Build the canonical PBAC resource string for `agent_name`/`tool_name`.

`resource_for(agent_name: str, tool_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Configured agent name. |
| `tool_name` | `str` |  | Tool name as registered (per-agent form). |

Returns: `str` — `mcp:agent:{agent_name}:tool:{tool_name}`.

## Function `resource_from_aggregate`

Resolve an aggregate `{agent}__{tool}` name to its canonical resource.

`resource_from_aggregate(aggregate_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aggregate_name` | `str` |  | A name published on the aggregate endpoint. |

Returns: `str` — The same canonical resource string `resource_for` would produce for the equivalent per-agent name.

Raises:

- `ValueError` — If `aggregate_name` does not contain the `__` separator.

## Function `runtime_key`

Build the per-call runtime binding key `(tenant_id, principal)`.

`runtime_key(pctx: PermissionContext) -> tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pctx` | `PermissionContext` |  | The resolved `PermissionContext`. |

Returns: `tuple[str, str]` — `(tenant_id, principal)`, for scoping downstream per-call state (rate limiting, job handles, audit correlation, ...).
