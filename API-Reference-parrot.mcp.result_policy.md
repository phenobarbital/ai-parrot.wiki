# parrot.mcp.result_policy

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/mcp/result_policy.py)

Result size policy + per-call deadline (FEAT-477, Module 3, G7/G8).

Tool responses must stay under the ~30,000-token custom-connector ceiling,
**enforced by the adapter layer, not left to method authors** (spec §1
Goal G8). This module provides the two pieces of response shaping that
enforcement needs:

- :func:`resolve_cap` / :func:`apply_size_policy` — a per-tool result cap
  (``MCPToolDeclaration.max_result_tokens`` when set, else
  ``AgentMCPMountConfig.max_result_tokens``), truncating/paginating
  **deterministically** and stating so explicitly in the response (spec §2
  Edge Cases) so the model never silently reasons over a clipped list.
  ``exclude_none`` is applied throughout.
- :func:`run_with_deadline` — enforces ``call_deadline_seconds`` (the
  deadline part of goal G7): a blocking method yields a clean timeout
  error **naming the method**, never a bare ``TimeoutError`` traceback.

No token counter exists anywhere in ``parrot.mcp`` — :func:`_approx_tokens`
uses a documented character-count heuristic (``_CHARS_PER_TOKEN``), not a
real tokenizer.

## Attribute `DEFAULT_MAX_RESULT_TOKENS`

Type: `int`

## Class `MCPToolError`

Clean, message-only error surfaced to MCP clients.

Raised instead of letting a lower-level exception (e.g.
`asyncio.TimeoutError`) propagate as a raw traceback — the message
alone is safe to surface in an MCP tool-result error.

## Function `apply_size_policy`

Apply the deterministic size/pagination policy to a raw tool result.

`apply_size_policy(result: Any, cap: int) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  | The raw, JSON-serializable tool result (e.g. `ToolResult.result`) — a `dict`, `list`, `str`, or primitive. |
| `cap` | `int` |  | Approximate token budget (see `resolve_cap`). |

Returns: `dict[str, Any]` — `{"result": ..., "truncated": bool, "note": str | None}`, plus `"total_count"`/`"returned_count"` when the truncated value is a list. `exclude_none` is always applied first. Truncation is deterministic — the same oversized input truncates identically on every call.

## Function `resolve_cap`

Resolve the effective result cap: per-tool, else mount default.

`resolve_cap(declaration: Any, mount_config: Any) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `declaration` | `Any` |  | The tool's `MCPToolDeclaration` (or any object/`None` exposing `max_result_tokens`). `None` or a `None` `max_result_tokens` falls through to `mount_config`. |
| `mount_config` | `Any` |  | The `AgentMCPMountConfig` (or any object/`None` exposing `max_result_tokens`). |

Returns: `int` — The per-tool cap when set, else the mount's cap, else `DEFAULT_MAX_RESULT_TOKENS`.

## Function `run_with_deadline`

Run `fn()` under `call_deadline_seconds`, naming `name` on timeout.

`run_with_deadline(fn: Callable[[], Awaitable[T]], deadline: float, name: str) -> T`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fn` | `Callable[[], Awaitable[T]]` |  | A zero-argument async callable (e.g. `lambda: adapter.execute(arguments)`). |
| `deadline` | `float` |  | Seconds before the call is aborted. Must stay strictly below the 300s client ceiling (`AgentMCPMountConfig` enforces this at construction time). |
| `name` | `str` |  | The tool/method name, surfaced in the timeout error so the caller knows exactly what timed out. |

Returns: `T` — `fn()`'s result, if it completes within `deadline`.

Raises:

- `MCPToolError` — If `fn()` does not complete within `deadline` — a
clean, message-only error naming `name`, never a bare
`asyncio.TimeoutError` traceback.
