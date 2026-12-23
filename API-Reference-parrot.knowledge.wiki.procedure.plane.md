# parrot.knowledge.wiki.procedure.plane

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/procedure/plane.py)

The procedure plane: a wiki store plus compiled index (FEAT-891).

## Attribute `CATEGORY`

## Alias `PLANE_DIR`

Re-exported from [`parrot.knowledge.wiki.procedure.models.PLANE_DIR`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Alias `ProbeCost`

Re-exported from [`parrot.knowledge.wiki.procedure.models.ProbeCost`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Class `ProcedurePlane`

wiki.db + procedures.json under ``<shared-root>/.parrot/procedure``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  |  |

### Method `ProcedurePlane.for_root`

Return the shared-root plane, or None outside a repository.

`for_root(start: Path | None = None) -> 'ProcedurePlane | None'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `start` | `Path \| None` | `None` |  |

Returns: `'ProcedurePlane | None'`

### Method `ProcedurePlane.build`

Rebuild the store, then publish the index last.

`build(specs: Sequence[ProcedureSpec], sources: Sequence[Path], *, root: Path, probe_costs: Mapping[str, ProbeCost], skill_dirs: list[str] | None = None) -> dict[str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `specs` | `Sequence[ProcedureSpec]` |  |  |
| `sources` | `Sequence[Path]` |  |  |
| `root` | `Path` |  |  |
| `probe_costs` | `Mapping[str, ProbeCost]` |  |  |
| `skill_dirs` | `list[str] \| None` | `None` |  |

Returns: `dict[str, int]` — Counts for pages, edges, and supplied manifest sources.

### Method `ProcedurePlane.specs`

Read every node back from the store, sorted by id.

`specs() -> list[ProcedureSpec]`

Returns: `list[ProcedureSpec]`

## Alias `ProcedureSpec`

Re-exported from [`parrot.knowledge.wiki.procedure.models.ProcedureSpec`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Attribute `SOURCE_PREFIX`

## Alias `SQLiteWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.SQLiteWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Attribute `STORE_FILE`

## Attribute `WIKI_NAME`

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Alias `compile_index`

Re-exported from [`parrot.knowledge.wiki.procedure.index.compile_index`](API-Reference-parrot.knowledge.wiki.procedure.index).

## Alias `create_wiki_store`

Re-exported from [`parrot.knowledge.wiki.store.create_wiki_store`](API-Reference-parrot.knowledge.wiki.store).

## Alias `find_shared_root`

Re-exported from [`parrot.knowledge.wiki.project.find_shared_root`](API-Reference-parrot.knowledge.wiki.project).

## Alias `publish_index`

Re-exported from [`parrot.knowledge.wiki.procedure.index.publish_index`](API-Reference-parrot.knowledge.wiki.procedure.index).
