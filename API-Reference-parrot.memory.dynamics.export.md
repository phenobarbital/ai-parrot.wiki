# parrot.memory.dynamics.export

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/memory/dynamics/export.py)

Deterministic export of committed review evidence.

## Attribute `EXPORT_FORMAT_VERSION`

## Alias `EpisodicMemoryStore`

Re-exported from [`parrot.memory.episodic.store.EpisodicMemoryStore`](API-Reference-parrot.memory.episodic.store).

## Class `ExportError`

Raised when a review archive cannot be written safely.

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Function `export_reviews`

Export the configured store's committed reviews as a replayable archive.

`export_reviews(*, namespace: MemoryNamespace, destination: Path, store: EpisodicMemoryStore | None = None, clock: Callable[[], datetime] | None = None) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `namespace` | `MemoryNamespace` |  | Exact namespace whose committed reviews are exported. |
| `destination` | `Path` |  | Archive path to atomically replace. |
| `store` | `EpisodicMemoryStore \| None` | `None` | Configured episodic store containing the authoritative reviews. |
| `clock` | `Callable[[], datetime] \| None` | `None` | Optional aware clock for deterministic archive tests. |

Returns: `dict[str, Any]` — Metadata about the written archive.

Raises:

- `ValueError` — If no configured episodic store is supplied or the clock is naive.
- `ExportError` — If the archive cannot be written safely.
