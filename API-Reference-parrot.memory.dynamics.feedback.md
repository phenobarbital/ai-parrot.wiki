# parrot.memory.dynamics.feedback

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/memory/dynamics/feedback.py)

Import historical coder feedback without inventing grades or losing retractions.

## Alias `CoderFeedbackStore`

Re-exported from [`parrot.knowledge.wiki.ledger.coder_feedback.CoderFeedbackStore`](API-Reference-parrot.knowledge.wiki.ledger.coder_feedback).

## Alias `EpisodeCategory`

Re-exported from [`parrot.memory.episodic.models.EpisodeCategory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodeOutcome`

Re-exported from [`parrot.memory.episodic.models.EpisodeOutcome`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemory`

Re-exported from [`parrot.memory.episodic.models.EpisodicMemory`](API-Reference-parrot.memory.episodic.models).

## Alias `EpisodicMemoryStore`

Re-exported from [`parrot.memory.episodic.store.EpisodicMemoryStore`](API-Reference-parrot.memory.episodic.store).

## Alias `FEEDBACK_IMPORT_NAMESPACE`

Re-exported from [`parrot.memory.episodic.models.FEEDBACK_IMPORT_NAMESPACE`](API-Reference-parrot.memory.episodic.models).

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Function `import_feedback`

Idempotently import legacy lessons and retractions with stable IDs and provenance.

Existing import IDs are preserved in their exact namespace. New IDs include
all namespace dimensions so separate scopes cannot collide in write-once stores.

`import_feedback(root: Path, *, store: EpisodicMemoryStore, namespace: MemoryNamespace) -> dict[str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | A checkout path used to resolve the shared SDD ledger. |
| `store` | `EpisodicMemoryStore` |  | Episodic store receiving imported feedback records. |
| `namespace` | `MemoryNamespace` |  | Scope assigned to every imported record. |

Returns: `dict[str, int]` — Counts of newly imported, already-present, and newly tombstoned records.

Raises:

- `OSError` — If the shared feedback ledger cannot be read. An outage is
deliberately not represented as an empty import.
- `RuntimeError` — If concurrent writes prevent a complete compatibility scan.
Retry the import after the writer load subsides.
