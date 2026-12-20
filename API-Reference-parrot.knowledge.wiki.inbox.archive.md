# parrot.knowledge.wiki.inbox.archive

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/inbox/archive.py)

Date-stamped original archiving and git index bookkeeping.

## Alias `ArchiveResult`

Re-exported from [`parrot.knowledge.wiki.inbox.models.ArchiveResult`](API-Reference-parrot.knowledge.wiki.inbox.models).

## Alias `SourceCollectionManager`

Re-exported from [`parrot.knowledge.wiki.sources.SourceCollectionManager`](API-Reference-parrot.knowledge.wiki.sources).

## Function `archive_destination`

Choose a free date-stamped filename, adding -N before the extension.

`archive_destination(archive_dir: Path, source: Path, *, rejected: bool, rejected_subdir: str, date_format: str, today: date) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `archive_dir` | `Path` |  | Archive root directory. |
| `source` | `Path` |  | Original file being archived. |
| `rejected` | `bool` |  | Whether to place the file under ``rejected_subdir``. |
| `rejected_subdir` | `str` |  | Subdirectory name for rejected originals. |
| `date_format` | `str` |  | ``strftime`` format for the date stamp. |
| `today` | `date` |  | Date used for the stamp. |

Returns: `Path` — A destination path that does not exist yet.

Raises:

- `ValueError` — If the date stamp or ``rejected_subdir`` is unsafe.

## Function `archive_original`

Move without overwrite, verify destination, then optionally stage removal.

``rejected`` is returned as False; the caller sets it from its triage decision.

`archive_original(root: Path, source: Path, destination: Path, *, stage_git: bool) -> ArchiveResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `source` | `Path` |  | Original file. |
| `destination` | `Path` |  | Target path from :func:`archive_destination`. |
| `stage_git` | `bool` |  | Whether to stage the deletion of a tracked original. |

Returns: `ArchiveResult` — class:`ArchiveResult`.

Raises:

- `FileExistsError` — If ``destination`` already exists.
- `FileNotFoundError` — If the destination is missing after the move.

## Function `is_git_tracked`

Check ``git ls-files --error-unmatch``; return False if git cannot run.

`is_git_tracked(root: Path, path: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `path` | `Path` |  | File to check. |

Returns: `bool` — True only when git runs successfully and tracks the file.

## Attribute `logger`

## Function `repoint_source`

Repoint the manifest, logging recoverable source errors without undoing the move.

`repoint_source(sources: SourceCollectionManager, source_id: str, destination: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sources` | `SourceCollectionManager` |  | Source manifest manager. |
| `source_id` | `str` |  | Tracked source to repoint. |
| `destination` | `Path` |  | Archived file location. |

## Function `stage_git_removal`

Stage only an index deletion after the move; never raise or commit.

`stage_git_removal(root: Path, path: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `path` | `Path` |  | Original (now moved) path. |

Returns: `bool` — True when ``git rm --cached`` succeeded.
