# parrot.knowledge.wiki.repo_build

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/repo_build.py)

Killable repository wiki builds and completion markers.

## Alias `BuildOutcome`

Re-exported from [`parrot.knowledge.wiki.repo_cache.BuildOutcome`](API-Reference-parrot.knowledge.wiki.repo_cache).

## Attribute `LAST_GOOD_FILENAME`

## Class `WikiBuildRunner`

Run ``wikitoolkit build`` over a clone, into an external plane.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `executable` | `str` | `'wikitoolkit'` |  |
| `timeout` | `float` | `900.0` |  |
| `logger` | `Optional[logging.Logger]` | `None` |  |

### Method `WikiBuildRunner.run`

Spawn the build subprocess and mark a completed plane only on success.

`run(clone_dir: Path, plane_dir: Path, *, quiet: bool = True, force: bool = False) -> BuildOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `clone_dir` | `Path` |  |  |
| `plane_dir` | `Path` |  |  |
| `quiet` | `bool` | `True` |  |
| `force` | `bool` | `False` |  |

Returns: `BuildOutcome`

### Method `WikiBuildRunner.mark_build_started`

Record that a build is in flight, before spawning it.

`mark_build_started(plane_dir: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  |  |

### Method `WikiBuildRunner.mark_last_good`

Flip the marker to complete after a successful build.

`mark_last_good(plane_dir: Path, outcome: BuildOutcome) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  |  |
| `outcome` | `BuildOutcome` |  |  |

### Method `WikiBuildRunner.last_good`

Return the UTC completion time of a complete build, else ``None``.

`last_good(plane_dir: Path) -> Optional[datetime]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  |  |

Returns: `Optional[datetime]`

### Method `WikiBuildRunner.needs_force`

Return whether the previous plane state is incomplete or corrupt.

`needs_force(plane_dir: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  |  |

Returns: `bool`
