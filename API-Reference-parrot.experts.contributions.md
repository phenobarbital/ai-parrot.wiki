# parrot.experts.contributions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/experts/contributions.py)

Expert contribution models and JSON I/O (FEAT-890 M8).

## Class `Contribution`

The findings one expert produced for one document.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `expert` | `str` |  |  |
| `tier` | `str` |  |  |
| `doc_path` | `str` |  |  |
| `doc_digest` | `str` |  |  |
| `feature_id` | `str \| None` | `None` |  |
| `created_at` | `str` |  |  |
| `knowledge_degraded` | `bool` | `False` |  |
| `stale` | `bool` | `False` |  |
| `findings` | `list[Finding]` |  |  |

## Class `Finding`

One expert finding about a document.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `severity` | `Literal['info', 'minor', 'major', 'critical']` |  |  |
| `section` | `str` |  |  |
| `statement` | `str` |  |  |
| `evidence` | `list[str]` |  |  |
| `status` | `Literal['pending', 'confirm', 'reject', 'escalate']` | `'pending'` |  |
| `reason` | `str` | `''` |  |

## Function `contribution_dir`

Return the directory holding contributions for a feature or, lacking one, a document.

`contribution_dir(repo_root: Path, *, feature_id: str | None, doc_slug: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_root` | `Path` |  | Repository root. |
| `feature_id` | `str \| None` |  | Feature id (``FEAT-NNN``) or ``None``. |
| `doc_slug` | `str` |  | Slug of the document, used when there is no feature id. |

Returns: `Path` — ``sdd/state/<FEAT>/contributions`` or ``sdd/state/.contributions/<doc-slug>``.

## Function `load_contribution`

Load a contribution from a JSON file.

`load_contribution(path: Path) -> Contribution`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |

Returns: `Contribution`

## Function `save_contribution`

Write a contribution as JSON, creating parent directories.

`save_contribution(path: Path, c: Contribution) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |
| `c` | `Contribution` |  |  |
