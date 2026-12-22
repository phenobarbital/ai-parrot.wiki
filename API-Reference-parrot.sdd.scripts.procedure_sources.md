# parrot.sdd.scripts.procedure_sources

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/sdd/scripts/procedure_sources.py)

Stdlib-only source discovery shared by procedure builds and hooks.

## Attribute `DEFAULT_SKILL_DIRECTORIES`

## Function `skill_directories`

Read repository-relative skill directories, using defaults on invalid config.

`skill_directories(root: Path) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `list[str]`

## Function `skill_files`

Discover single-file and composite skills, including each learned directory.

`skill_files(root: Path, directories: list[str]) -> list[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `directories` | `list[str]` |  |  |

Returns: `list[Path]`

## Function `source_paths`

Return all inputs, including skills that may later acquire procedure metadata.

`source_paths(root: Path, directories: list[str]) -> list[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `directories` | `list[str]` |  |  |

Returns: `list[Path]`
