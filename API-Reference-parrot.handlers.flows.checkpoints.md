# parrot.handlers.flows.checkpoints

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/flows/checkpoints.py)

HTTP ops handlers for AgentsFlow state checkpointing (FEAT-399, TASK-2055).

Thin HTTP layer over the `CheckpointStore` contract and
`AgentsFlow.resume()` — parses requests, calls the ephemeral/durable
stores or `resume()`, and maps exceptions to HTTP status codes. Follows
the same `BaseView` + `.configure()`/`app.router.add_view()` pattern as
`parrot.handlers.crew.execution_history_handler.CrewExecutionHistoryHandler`
(closest sibling: list / detail / action-on-id / delete over the same
kind of store-backed record).

## Alias `AgentsFlow`

Re-exported from [`parrot.bots.flows.flow.flow.AgentsFlow`](API-Reference-parrot.bots.flows.flow.flow).

## Alias `CheckpointNotFoundError`

Re-exported from [`parrot.bots.flows.core.checkpoint.errors.CheckpointNotFoundError`](API-Reference-parrot.bots.flows.core.checkpoint.errors).

## Alias `CheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.base.CheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint.store.base).

## Alias `FLOW_CHECKPOINT_DURABLE_STORE`

Re-exported from [`parrot.conf.FLOW_CHECKPOINT_DURABLE_STORE`](API-Reference-parrot.conf).

## Class `FlowCheckpointHandler`

REST API handler for the AgentsFlow checkpoint ops surface.

No new auth mechanism — reuses the existing `is_authenticated`/
`user_session` decorators, same as `CrewToolCatalogHandler`/
`InfographicTalk` (spec resolved OQ5).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `path` | `str` |  |
| `app` | `WebApp` |  |
| `store` | `CheckpointStore` | Lazily resolve the ephemeral `CheckpointStore` (env fallback). |
| `durable_store` | `CheckpointStore \| None` | Lazily resolve the durable `CheckpointStore`, if configured. |
| `bot_manager` |  | Get the BotManager instance registered on the app (or None). |

### Method `FlowCheckpointHandler.configure`

Register routes on the aiohttp `Application`.

`configure(app: WebApp = None, path: str | None = None, **kwargs) -> WebApp`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `WebApp` | `None` | The aiohttp `Application` (or `BaseApplication`) to register on. |
| `path` | `str \| None` | `None` | Route path prefix; defaults to `cls.path`. |
| `**kwargs` |  | `{}` | Unused; kept for signature parity with sibling handlers. |

Returns: `WebApp`

### Method `FlowCheckpointHandler.get`

List recoverable flows, or checkpoint history if `flow_id` is set.

`get()`

### Method `FlowCheckpointHandler.post`

Resume a flow (only action route: `{flow_id}/resume`).

`post()`

### Method `FlowCheckpointHandler.delete`

Delete a flow's checkpoints from both tiers.

`delete()`

## Alias `FlowLockedError`

Re-exported from [`parrot.bots.flows.core.checkpoint.errors.FlowLockedError`](API-Reference-parrot.bots.flows.core.checkpoint.errors).

## Alias `get_checkpoint_store`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.factory.get_checkpoint_store`](API-Reference-parrot.bots.flows.core.checkpoint.store.factory).
