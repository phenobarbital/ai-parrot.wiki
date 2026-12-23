# parrot.knowledge.graphindex.backends

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/graphindex/backends.py)

GraphIndex persistence backend registry — the only composition root (FEAT-540 M7).

## Alias `CommitReceipt`

Re-exported from [`parrot.knowledge.graphindex.schema.CommitReceipt`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `GraphBackendSpec`

Registry entry: lazy factory path, required options, declared capabilities.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registry key. |
| `factory` | `str` |  | ``"module:callable"`` — imported on first use. |
| `required_options` | `tuple[str, ...]` | `()` | Option names ``create_graph_persistence`` must receive (non-``None``). |
| `capabilities` | `tuple[str, ...]` | `()` | Declared optional capabilities (``incremental`` \| ``source_coherence`` \| ``temporal`` \| ``embeddings`` \| ``hybrid``). |
| `extra` | `str \| None` | `None` | pip extra named in the ImportError message when a driver is absent. |
| `project_options` | `str \| None` | `None` | Optional ``"module:callable"`` mapping a project config to factory options. |

## Alias `GraphPersistence`

Re-exported from [`parrot.knowledge.graphindex.protocols.GraphPersistence`](API-Reference-parrot.knowledge.graphindex.protocols).

## Class `NullPersistence`

In-memory no-op backend (promoted from ``graphindex/loader.py:_NullPersistence``).

The full pipeline runs against it without a database; nothing is stored and every read is empty.

### Method `NullPersistence.persist_graph`

Accept and discard a full graph.

`persist_graph(ctx: Any, nodes: list[Any], edges: list[Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `nodes` | `list[Any]` |  |  |
| `edges` | `list[Any]` |  |  |

Returns: `dict[str, Any]`

### Method `NullPersistence.replace_document_slice`

Accept and discard a document slice.

`replace_document_slice(ctx: Any, document_uri: str, nodes: list[Any], edges: list[Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `document_uri` | `str` |  |  |
| `nodes` | `list[Any]` |  |  |
| `edges` | `list[Any]` |  |  |

Returns: `dict[str, Any]`

### Method `NullPersistence.load_graph`

Return the (always empty) current graph.

`load_graph(ctx: Any) -> tuple[list[Any], list[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |

Returns: `tuple[list[Any], list[Any]]`

### Method `NullPersistence.apply_update`

Discard the update and return a receipt with a fresh commit id.

`apply_update(ctx: Any, update: Any) -> CommitReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `update` | `Any` |  |  |

Returns: `CommitReceipt`

### Method `NullPersistence.get_commit`

Return ``None`` — nothing is recorded.

`get_commit(ctx: Any, commit_id: str) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `commit_id` | `str` |  |  |

Returns: `dict[str, Any] | None`

### Method `NullPersistence.list_commits`

Return an empty history.

`list_commits(ctx: Any, *, run_id: str | None = None, agent_id: str | None = None, limit: int = 50) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `run_id` | `str \| None` | `None` |  |
| `agent_id` | `str \| None` | `None` |  |
| `limit` | `int` | `50` |  |

Returns: `list[dict[str, Any]]`

### Method `NullPersistence.revert_commit`

Refuse every revert — no commit is ever stored.

`revert_commit(ctx: Any, commit_id: str, *, agent_id: str = '', run_id: str | None = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `commit_id` | `str` |  |  |
| `agent_id` | `str` | `''` |  |
| `run_id` | `str \| None` | `None` |  |

Returns: `dict[str, Any]`

### Method `NullPersistence.close`

No-op: nothing to release.

`close() -> None`

## Function `create_graph_persistence`

Resolve ``backend`` through the registry and build it.

`create_graph_persistence(backend: str, **options: Any) -> GraphPersistence`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str` |  | Registered backend name. |
| `**options` | `Any` | `{}` | Backend options; every ``required_options`` entry must be present and non-``None``. |

Returns: `GraphPersistence` — The constructed persistence.

Raises:

- `ValueError` — Unknown backend or a missing required option (named).
- `ImportError` — A driver is absent; the message names the pip extra.

## Function `graph_backend_names`

Return the registered backend names in registration order.

`graph_backend_names() -> tuple[str, ...]`

Returns: `tuple[str, ...]`

## Function `graph_backend_spec`

Return the spec registered under ``name``.

`graph_backend_spec(name: str) -> GraphBackendSpec`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Backend name. |

Returns: `GraphBackendSpec` — The registered spec.

Raises:

- `ValueError` — When ``name`` is unknown; the message lists the known backends.

## Alias `lazy_import`

Re-exported from [`parrot._imports.lazy_import`](API-Reference-parrot._imports).

## Attribute `logger`

## Function `register_graph_backend`

Register or replace a backend spec.

`register_graph_backend(spec: GraphBackendSpec) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `GraphBackendSpec` |  | The backend entry to store under ``spec.name``. |
