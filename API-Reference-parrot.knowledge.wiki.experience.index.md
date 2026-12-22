# parrot.knowledge.wiki.experience.index

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/experience/index.py)

Generation-backed retrieval index for experience-memory lessons.

## Alias `ExperienceConfig`

Re-exported from [`parrot.knowledge.wiki.experience.models.ExperienceConfig`](API-Reference-parrot.knowledge.wiki.experience.models).

## Class `ExperienceIndex`

The reduced experience index for one shared repository plane.

A publication is selected only by ``index.json``.  All data for a new
generation is complete before that marker is atomically replaced, so a
failed rebuild leaves readers on the preceding generation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  | Shared repository ``.parrot/experience`` directory. |
| `config` | `ExperienceConfig \| None` | `None` | Effective project experience configuration. |
| `read_only` | `bool` | `False` | Refuse rebuilds while still permitting published reads. |

### Method `ExperienceIndex.sources`

Return repository segments, global, and primary-checkout definition logs.

The two append-only logs are included even when absent so deleting a
previously indexed source is observable by :meth:`is_stale`.

`sources() -> list[Path]`

Returns: `list[Path]`

### Method `ExperienceIndex.is_stale`

Return whether the selected generation differs from current sources.

`is_stale() -> bool`

Returns: `bool`

### Method `ExperienceIndex.rebuild`

Build and atomically publish one reduced generation.

`rebuild() -> int`

Returns: `int` — Number of reduced lessons, ``0`` when a concurrent builder already published the same snapshot, or ``-1`` when writing is disabled, unsafe, contended, or the source snapshot cannot be stabilized.

### Method `ExperienceIndex.search`

Search the selected generation's pitfall pages with BM25.

`search(query: str, limit: int = 10) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | User-supplied full-text query. |
| `limit` | `int` | `10` | Maximum number of result stubs. |

Returns: `list[dict[str, Any]]` — Ranking-only FTS result stubs, or an empty list without a valid published generation.

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `create_wiki_store`

Re-exported from [`parrot.knowledge.wiki.store.create_wiki_store`](API-Reference-parrot.knowledge.wiki.store).

## Alias `find_shared_root`

Re-exported from [`parrot.knowledge.wiki.project.find_shared_root`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `logger`

## Alias `parrot_home`

Re-exported from [`parrot.launcher.parrot_home`](API-Reference-parrot.launcher).

## Function `published_generation_dir`

Resolve the generation directory selected by the published marker.

The marker is trusted only when it names a well-formed generation whose
directory and ``wiki.db`` are real, non-symlink filesystem entries.

`published_generation_dir(plane_dir: Path) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  | Shared repository ``.parrot/experience`` directory. |

Returns: `Path | None` — The selected generation directory, or ``None`` when the marker is absent, malformed, oversized, untrusted, or its database is missing.

## Alias `reduce_events`

Re-exported from [`parrot.knowledge.wiki.experience.reducer.reduce_events`](API-Reference-parrot.knowledge.wiki.experience.reducer).

## Alias `safe_open`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.safe_open`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `validate_event`

Re-exported from [`parrot.knowledge.wiki.experience.models.validate_event`](API-Reference-parrot.knowledge.wiki.experience.models).
