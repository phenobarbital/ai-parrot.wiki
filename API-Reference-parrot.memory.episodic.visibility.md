# parrot.memory.episodic.visibility

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/memory/episodic/visibility.py)

Episodic recall visibility of one request.

One policy, shared by automatic recall (``UnifiedMemoryManager``) and by the agent-facing
tools (``EpisodicMemoryToolkit``): a request recalls its own episodes plus the agent-level
ones, and never another user's.

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Function `recall_scopes`

Return the namespace filters that make up one request's episodic recall visibility.

- an identified user: that user's episodes in every session;
- an anonymous request with a session: that session's episodes that carry no user;
- always: agent-level episodes, recorded with neither a user nor a session (explicit
  lessons and episodes written before request scoping existed).

Set room, crew and model dimensions keep narrowing every filter.

`recall_scopes(scope: Any) -> list[tuple[MemoryNamespace, tuple[str, ...]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `Any` |  | Request identity exposing ``tenant_id``, ``agent_id`` and the optional dimensions (a ``MemoryRequestScope``). |

Returns: `list[tuple[MemoryNamespace, tuple[str, ...]]]` — ``(namespace, null_dimensions)`` pairs for ``EpisodicMemoryStore.recall_similar``.

## Function `visible_to_scope`

Apply the visibility of :func:`recall_scopes` to one returned episode.

Callers re-check every episode a backend returns, so a backend that ignores a filter
cannot widen recall.

`visible_to_scope(episode: Any, scope: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `episode` | `Any` |  | A stored episode (``EpisodicMemory`` or a search result). |
| `scope` | `Any` |  | Request identity, as in :func:`recall_scopes`. |

Returns: `bool` — True when the request may read the episode.
