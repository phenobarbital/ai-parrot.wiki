# parrot.knowledge.wiki.actor

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/actor.py)

Request-scoped write identity for the wiki tools (FEAT-569).

The MCP tools used to hardcode ``"agent:mcp"``. The remote server sets the
caller's ``X-Wiki-Actor`` here per request; the local stdio server sets
nothing and keeps the historical default.

## Attribute `DEFAULT_ACTOR`

## Function `actor_scope`

Set the actor for the enclosed block; ``None`` leaves the context untouched.

`actor_scope(actor: str | None) -> Iterator[None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `actor` | `str \| None` |  | Identity to assert, or ``None`` for a no-op scope. |

Returns: `Iterator[None]`

## Function `current_actor`

Return the identity asserting the current write.

`current_actor(default: str = DEFAULT_ACTOR) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `default` | `str` | `DEFAULT_ACTOR` | Value when no actor was set for this context. |

Returns: `str` — The actor string, e.g. ``"human:jlara"`` or ``"agent:mcp"``.

## Function `scoped_actor`

Return the request actor set by :func:`actor_scope`, or ``None`` when no scope is active.

`scoped_actor() -> str | None`

Returns: `str | None`
