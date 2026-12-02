# parrot.knowledge.wiki.mcp_server

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/mcp_server.py)

WikiToolkit MCP server entry point (FEAT-403 Module 6).

Wires the six wiki `AbstractTool` wrappers (`parrot.knowledge.wiki.tools`)
into a core `StdioMCPServer` (`parrot.mcp.local_server`) so `wikitoolkit
mcp` exposes the codebase knowledge graph as a first-class MCP tool —
equal standing with Grep/Read at tool-selection time (see the spec's
Problem Statement for why the Bash-invoked CLI alone was not enough).

## Alias `OperationDescriptor`

Re-exported from [`parrot.knowledge.wiki.transport.OperationDescriptor`](API-Reference-parrot.knowledge.wiki.transport).

## Alias `WikiConfigError`

Re-exported from [`parrot.knowledge.wiki.project.WikiConfigError`](API-Reference-parrot.knowledge.wiki.project).

## Alias `WikiOperationContext`

Re-exported from [`parrot.knowledge.wiki.transport.WikiOperationContext`](API-Reference-parrot.knowledge.wiki.transport).

## Class `WikiToolBundle`

Everything a transport needs to register for one wiki (FEAT-569).

``descriptors`` (and the stores) are built without any framework import.
The framework ``AbstractTool`` wrappers in ``tools`` / ``vault_tools`` are
built lazily from ``context`` on first access, so only the framework
transport pays for (or requires) ``parrot.tools`` / ``parrot_tools``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `list[Any] \| None` | `None` |  |
| `vault_tools` | `list[Any] \| None` | `None` |  |
| `description` | `str` | `''` |  |
| `store` | `Any` | `None` |  |
| `read_store` | `Any` | `None` |  |
| `ledger_service` | `Any \| None` | `None` |  |
| `namespace_handles` | `list[Any] \| None` | `None` |  |
| `descriptors` | `list[OperationDescriptor] \| None` | `None` |  |
| `context` | `WikiOperationContext \| None` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tools` | `list[Any]` | Framework ``AbstractTool`` wrappers for the mounted operations (lazy). |
| `vault_tools` | `list[Any]` | Obsidian vault management tools plus ``vault_ingest`` (lazy, framework only). |

## Function `abuild_wiki_tools`

Assemble the wiki tool surface on the current event loop.

`abuild_wiki_tools(root: Path, config: Any, *, ledger_dir: Path | None = None, read_repair: bool = True, include_bulk_tools: bool = False) -> WikiToolBundle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Wiki project root (repo root, or the server-side wiki directory). |
| `config` | `Any` |  | Effective ``WikiProjectConfig``. |
| `ledger_dir` | `Path \| None` | `None` | Explicit ledger directory, or ``None`` for stdio root discovery. |
| `read_repair` | `bool` | `True` | Whether structural tools may repair from local source files. |
| `include_bulk_tools` | `bool` | `False` | Whether to include server-only bulk and sync tools. |

Returns: `WikiToolBundle` — The assembled bundle; callers own :func:`close_bundle`.

## Function `build_framework_tools`

Build the framework ``AbstractTool`` wrappers for the framework transport.

Imports ``parrot_tools.wiki`` and ``parrot.tools``; the SDK transport never
calls this.

`build_framework_tools(context: WikiOperationContext) -> tuple[list[Any], list[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `WikiOperationContext` |  | Transport-neutral operation context. |

Returns: `tuple[list[Any], list[Any]]` — ``(tools, vault_tools)``: the wiki/structural/bulk/decision/schema tools, and the Obsidian toolkit tools plus ``vault_ingest`` (empty when the project has no vault).

## Alias `build_operation_descriptors`

Re-exported from [`parrot.knowledge.wiki.transport.build_operation_descriptors`](API-Reference-parrot.knowledge.wiki.transport).

## Function `build_wiki_tools`

Synchronously assemble wiki tools for the stdio transport.

`build_wiki_tools(root: Path, config: Any, *, ledger_dir: Path | None = None, read_repair: bool = True, include_bulk_tools: bool = False) -> WikiToolBundle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Wiki project root. |
| `config` | `Any` |  | Effective project configuration. |
| `ledger_dir` | `Path \| None` | `None` | Optional explicit ledger directory. |
| `read_repair` | `bool` | `True` | Whether structural tools may repair local source data. |
| `include_bulk_tools` | `bool` | `False` | Whether to include server-only bulk and sync tools. |

Returns: `WikiToolBundle` — The assembled wiki tool bundle.

## Function `close_bundle`

Close every store the bundle owns, logging failures without raising.

`close_bundle(bundle: WikiToolBundle) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bundle` | `WikiToolBundle` |  | Bundle whose stores should be closed. |

## Function `create_proxy_mcp_server`

Build a stdio server that forwards MCP requests to a remote wiki.

`create_proxy_mcp_server(remote: Any, *, transport: Literal['auto', 'framework', 'sdk'] = 'auto') -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `remote` | `Any` |  |  |
| `transport` | `Literal['auto', 'framework', 'sdk']` | `'auto'` |  |

Returns: `Any`

## Function `create_wiki_mcp_server`

Build the wiki stdio MCP server on the selected transport.

`create_wiki_mcp_server(root: Path, *, transport: Literal['auto', 'framework', 'sdk'] = 'auto') -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Wiki project root (directory containing `.parrot/wiki.json`, or the nearest `.git` root — see `find_project_root()`). |
| `transport` | `Literal['auto', 'framework', 'sdk']` | `'auto'` | ``sdk`` builds from the operation descriptors with the MCP SDK and imports no framework module; ``framework`` registers the ``AbstractTool`` wrappers on ``StdioMCPServer``; ``auto`` prefers the framework and falls back to the SDK only when ``parrot.mcp`` cannot be imported. |

Returns: `Any` — A framework or SDK MCP server with all mounted wiki operations.

## Alias `create_wiki_store`

Re-exported from [`parrot.knowledge.wiki.store.create_wiki_store`](API-Reference-parrot.knowledge.wiki.store).

## Alias `find_project_root`

Re-exported from [`parrot.knowledge.wiki.project.find_project_root`](API-Reference-parrot.knowledge.wiki.project).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Function `main`

CLI/module entry point for `wikitoolkit mcp` — logs to stderr only.

stdout is reserved for the JSON-RPC channel, so logging is configured
to stderr before anything else runs.

`main() -> None`

## Alias `sqlite_policy_from_config`

Re-exported from [`parrot.knowledge.wiki.project.sqlite_policy_from_config`](API-Reference-parrot.knowledge.wiki.project).

## Function `to_sdk_server`

Build a low-level MCP SDK stdio server for operation descriptors.

`to_sdk_server(descriptors: list[OperationDescriptor], *, name: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `descriptors` | `list[OperationDescriptor]` |  | Transport-neutral operations to expose. |
| `name` | `str` |  | MCP server name. |

Returns: `Any` — A lazily-imported MCP SDK server with a ``start`` coroutine.
