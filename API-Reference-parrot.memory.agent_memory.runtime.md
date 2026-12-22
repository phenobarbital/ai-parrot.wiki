# parrot.memory.agent_memory.runtime

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/agent_memory/runtime.py)

Request-local persistent-memory scope.

## Alias `MemoryRequestScope`

Re-exported from [`parrot.memory.agent_memory.models.MemoryRequestScope`](API-Reference-parrot.memory.agent_memory.models).

## Function `bind_memory_exposure`

Bind a runtime-minted final-delivery ID, or clear it for a nested invocation.

`bind_memory_exposure(exposure_id: str | None) -> Token`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exposure_id` | `str \| None` |  |  |

Returns: `Token`

## Function `bind_memory_scope`

Bind trusted scope and return the token required to restore its predecessor.

`bind_memory_scope(scope: MemoryRequestScope) -> Token`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `MemoryRequestScope` |  |  |

Returns: `Token`

## Function `current_memory_exposure`

Return only the final-delivery ID bound in this execution context.

`current_memory_exposure() -> str | None`

Returns: `str | None`

## Function `current_memory_scope`

Return this execution context's scope without consulting shared agent state.

`current_memory_scope() -> MemoryRequestScope | None`

Returns: `MemoryRequestScope | None`

## Function `reset_memory_exposure`

Restore the prior attempt's exposure binding in finally (tolerates a token from another ``Context``).

`reset_memory_exposure(token: Token) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `Token` |  |  |

## Function `reset_memory_scope`

Restore the prior scope, including after nested invocation or cancellation.

A token created in a different ``Context`` (for example an async generator closed from another task) cannot be
reset there; that binding does not exist in the current context, so the error is not allowed to skip the caller's
remaining cleanup.

`reset_memory_scope(token: Token) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `Token` |  |  |
