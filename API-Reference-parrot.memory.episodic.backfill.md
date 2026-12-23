# parrot.memory.episodic.backfill

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/memory/episodic/backfill.py)

Explicit, resumable vector backfill outside conversation requests.

Run with ``python -m parrot.memory.episodic.backfill --help``.

## Alias `EpisodeEmbeddingProvider`

Re-exported from [`parrot.memory.episodic.embedding.EpisodeEmbeddingProvider`](API-Reference-parrot.memory.episodic.embedding).

## Alias `EpisodicEmbeddingConfig`

Re-exported from [`parrot.memory.episodic.local_embedding.EpisodicEmbeddingConfig`](API-Reference-parrot.memory.episodic.local_embedding).

## Alias `SQLiteEpisodeBackend`

Re-exported from [`parrot.memory.episodic.backends.sqlite.SQLiteEpisodeBackend`](API-Reference-parrot.memory.episodic.backends.sqlite).

## Alias `SharedEpisodeEmbeddingProvider`

Re-exported from [`parrot.memory.episodic.local_embedding.SharedEpisodeEmbeddingProvider`](API-Reference-parrot.memory.episodic.local_embedding).

## Function `backfill_embeddings`

Fill missing or mismatched vectors in bounded pages without rewriting source memories.

`backfill_embeddings(backend: SQLiteEpisodeBackend, provider: EpisodeEmbeddingProvider, namespace_filter: dict[str, Any], *, embedding_identity: str, batch_size: int = 16) -> dict[str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `SQLiteEpisodeBackend` |  | Configured SQLite backend, owned by the caller. |
| `provider` | `EpisodeEmbeddingProvider` |  | Loaded embedding provider, owned by the caller. |
| `namespace_filter` | `dict[str, Any]` |  | Explicit tenant and agent, optionally further scoped. |
| `embedding_identity` | `str` |  | Vector-space identity to persist with each successful update. |
| `batch_size` | `int` | `16` | Maximum number of episodes encoded per batch. |

Returns: `dict[str, int]` — Counts of updated episodes and concurrent changes skipped; skips can be retried.

## Attribute `logger`

## Function `main`

Parse the explicit maintenance scope and run the offline backfill.

`main() -> None`
