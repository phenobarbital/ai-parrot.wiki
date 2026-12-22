# parrot.knowledge.graphindex.publish

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/graphindex/publish.py)

GraphPublisher — the durable write path for agent graph memory.

Implements the "publish pattern" for knowledge graphs used as persistent
shared agent memory: workers submit a validated :class:`GraphUpdate`
(nodes + edges + attribution), the publisher stamps assertion metadata
onto every unattributed item, and the persistence backend applies the
whole batch in one audited, revertible transaction.

The publisher is duck-typed over its ``persistence`` dependency — any
backend exposing ``apply_update`` / ``get_commit`` / ``list_commits`` /
``revert_commit`` works (``SQLitePersistence`` today; the ArangoDB
``ArangoPersistence`` can implement the same protocol later).

## Alias `AssertionMeta`

Re-exported from [`parrot.knowledge.graphindex.schema.AssertionMeta`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `CommitReceipt`

Re-exported from [`parrot.knowledge.graphindex.schema.CommitReceipt`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `GraphPersistence`

Re-exported from [`parrot.knowledge.graphindex.protocols.GraphPersistence`](API-Reference-parrot.knowledge.graphindex.protocols).

## Class `GraphPublisher`

Validate, attribute, and durably commit agent graph writes.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `persistence` | `'GraphPersistence'` |  | Backend implementing the commit protocol (``apply_update``, ``get_commit``, ``list_commits``, ``revert_commit``). ``SQLitePersistence`` satisfies it. |
| `ctx` | `TenantContext` |  | Tenant context identifying the target graph. |

### Method `GraphPublisher.publish`

Stamp attribution onto the update and commit it durably.

`publish(update: GraphUpdate) -> CommitReceipt`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `update` | `GraphUpdate` |  | The validated batch of graph writes. |

Returns: `CommitReceipt` — class:`CommitReceipt` recorded by the backend.

### Method `GraphPublisher.get_commit`

Fetch one recorded commit (payload + items) by id.

`get_commit(commit_id: str) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `commit_id` | `str` |  | The commit identifier. |

Returns: `Optional[dict[str, Any]]` — The commit dict, or ``None`` when unknown.

### Method `GraphPublisher.list_commits`

List recorded commits, newest first.

`list_commits(run_id: Optional[str] = None, agent_id: Optional[str] = None, limit: int = 50) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `Optional[str]` | `None` | Optional filter on the producing run. |
| `agent_id` | `Optional[str]` | `None` | Optional filter on the producing agent. |
| `limit` | `int` | `50` | Maximum rows returned. |

Returns: `list[dict[str, Any]]` — Commit summary dicts.

### Method `GraphPublisher.revert_commit`

Revert a commit by restoring its captured pre-images.

`revert_commit(commit_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `commit_id` | `str` |  | The commit to revert. |

Returns: `dict[str, Any]` — ``{"status": "reverted", ...}`` or ``{"error": ...}``.

## Alias `GraphUpdate`

Re-exported from [`parrot.knowledge.graphindex.schema.GraphUpdate`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `Provenance`

Re-exported from [`parrot.knowledge.graphindex.schema.Provenance`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Attribute `logger`
