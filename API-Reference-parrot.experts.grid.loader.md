# parrot.experts.grid.loader

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/experts/grid/loader.py)

Load scope grids from workspace and package-bundled YAML files (FEAT-890 M5).

## Attribute `BUNDLED_SCOPES_DIR`

Type: `Final[Path]`

## Alias `ScopeGrid`

Re-exported from [`parrot.experts.grid.models.ScopeGrid`](API-Reference-parrot.experts.grid.models).

## Alias `ScopeGridError`

Re-exported from [`parrot.experts.grid.models.ScopeGridError`](API-Reference-parrot.experts.grid.models).

## Alias `ScopeGridErrorCode`

Re-exported from [`parrot.experts.grid.models.ScopeGridErrorCode`](API-Reference-parrot.experts.grid.models).

## Function `load_scopes`

Load bundled scopes overlaid by workspace scopes with the same name.

`load_scopes(agents_dir: Path | None, *, bundled_dir: Path = BUNDLED_SCOPES_DIR) -> dict[str, ScopeGrid]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agents_dir` | `Path \| None` |  | Workspace agents directory or ``None``. |
| `bundled_dir` | `Path` | `BUNDLED_SCOPES_DIR` | Package directory containing bundled scope YAML files. |

Returns: `dict[str, ScopeGrid]` — Scope grids keyed by scope name, with workspace definitions taking precedence.
