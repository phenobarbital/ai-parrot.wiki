# parrot.knowledge.wiki.serve

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/serve.py)

`wikitoolkit serve` — configuration, static bearer gate and actor propagation (FEAT-569).

Server-stack imports (ai-parrot-server) are LAZY: importing this module must work
on a client that only has core installed.

## Attribute `ACTOR_RE`

## Attribute `INSTALL_HINT`

## Class `WikiServerConfig`

`server.yaml` for `wikitoolkit serve`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `str` | `'127.0.0.1'` |  |
| `port` | `int` | `8765` |  |
| `base_path` | `str` | `'/mcp'` |  |
| `token_env` | `str` | `'WIKITOOLKIT_SERVER_TOKEN'` |  |
| `default_actor` | `str` | `'agent:unknown'` |  |
| `allowed_origins` | `list[str] \| None` | `None` |  |
| `ssl_cert_path` | `Path \| None` | `None` |  |
| `ssl_key_path` | `Path \| None` | `None` |  |
| `session_ttl` | `int` | `3600` |  |
| `allow_sqlite_for_tests` | `bool` | `False` |  |
| `wikis` | `dict[str, WikiServerEntry]` |  |  |

### Method `WikiServerConfig.from_yaml`

Load and validate a ``server.yaml`` file.

`from_yaml(path: Path) -> 'WikiServerConfig'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |

Returns: `'WikiServerConfig'`

## Class `WikiServerEntry`

One wiki served by `wikitoolkit serve`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `env` | `str \| None` | `None` |  |
| `ledger_dir` | `Path \| None` | `None` |  |
| `description` | `str` | `''` |  |

## Function `actor_middleware`

Bind `X-Wiki-Actor` (or the configured default) to the request context; malformed -> 400.

`actor_middleware(request: web.Request, handler: Any) -> web.StreamResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |
| `handler` | `Any` |  |  |

Returns: `web.StreamResponse`

## Alias `actor_scope`

Re-exported from [`parrot.knowledge.wiki.actor.actor_scope`](API-Reference-parrot.knowledge.wiki.actor).

## Function `build_key_store`

Return an `APIKeyStore` that accepts exactly one static token (`Bearer <t>` or `<t>`), constant-time.

`build_key_store(token: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |

Returns: `Any`

## Function `build_server_app`

Validate config and mount one Streamable HTTP MCP server per wiki.

`build_server_app(config: WikiServerConfig) -> web.Application`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `WikiServerConfig` |  |  |

Returns: `web.Application`

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `logger`

## Function `run_server`

Serve one process until SIGTERM or SIGINT, then clean up gracefully.

`run_server(config: WikiServerConfig, *, host: str | None = None, port: int | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `WikiServerConfig` |  |  |
| `host` | `str \| None` | `None` |  |
| `port` | `int \| None` | `None` |  |

## Alias `validate_namespace_name`

Re-exported from [`parrot.knowledge.wiki.project.validate_namespace_name`](API-Reference-parrot.knowledge.wiki.project).
