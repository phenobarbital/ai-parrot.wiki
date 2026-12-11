# parrot.flows.dev_loop.test_scope.runners.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/runners/registry.py)

Runner registry: built-ins merged with `.parrot/test_runners.toml` (FEAT-709 M1). Stdlib only.

## Attribute `BUILTIN_MODULES`

Type: `Mapping[str, str]`

## Attribute `CONFIG_PATH`

Type: `str`

## Alias `DEFAULT_TIMEOUTS`

Re-exported from [`parrot.flows.dev_loop.test_scope.runners.base.DEFAULT_TIMEOUTS`](API-Reference-parrot.flows.dev_loop.test_scope.runners.base).

## Alias `RunnerAdapter`

Re-exported from [`parrot.flows.dev_loop.test_scope.runners.base.RunnerAdapter`](API-Reference-parrot.flows.dev_loop.test_scope.runners.base).

## Class `RunnerRegistry`

Resolve adapters by kind or argv; carries per-kind settings.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapters` | `Mapping[str, RunnerAdapter]` |  |  |
| `settings` | `Mapping[str, Mapping[str, str]]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `binaries` | `tuple[str, ...]` | Return sorted executable names for every currently loadable adapter. |

### Method `RunnerRegistry.adapter_for_kind`

Return the adapter for ``kind`` or raise KeyError listing known kinds.

`adapter_for_kind(kind: str) -> RunnerAdapter`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |

Returns: `RunnerAdapter`

### Method `RunnerRegistry.normalize`

Strip env assignments and launcher chains (``uv run``, ``python -m``, ``pnpm``/``npm``/``yarn``/``npx``).

Adapters match and parse the *normalized* argv, so callers that go on to ask an adapter for
``operands``/``is_broad`` must pass this result, not the raw declared command. Idempotent.

`normalize(argv: Sequence[str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `list[str]`

### Method `RunnerRegistry.adapter_for_argv`

Normalise the launcher chain, then return its first matching adapter.

`adapter_for_argv(argv: Sequence[str]) -> RunnerAdapter | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  |  |

Returns: `RunnerAdapter | None`

### Method `RunnerRegistry.settings_for`

Return a copy of the configured settings for ``kind``.

`settings_for(kind: str) -> Mapping[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |

Returns: `Mapping[str, str]`

### Method `RunnerRegistry.tiers_for`

Return configured eligible tiers, rejecting tiers outside adapter support.

`tiers_for(kind: str) -> frozenset[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |

Returns: `frozenset[str]`

### Method `RunnerRegistry.timeout_for`

Return the configured or built-in timeout in seconds.

`timeout_for(kind: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  |  |

Returns: `int`

## Alias `TIERS`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.TIERS`](API-Reference-parrot.flows.dev_loop.test_scope.policy).

## Function `load_registry`

Load TOML settings and extensions, failing closed for every invalid input.

`load_registry(worktree: Path, *, ref: str | None = None) -> RunnerRegistry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  | Checkout the registry belongs to. |
| `ref` | `str \| None` | `None` | When set, read the TOML committed at this git ref instead of the working tree. Callers in the engine process pass the attempt base, so a file a coder seat wrote is never read or imported. |

Returns: `RunnerRegistry`

Raises:

- `ValueError` — invalid configuration, or an unusable ``ref`` (never a fallback to the working tree).

## Alias `normalize_launcher_argv`

Re-exported from [`parrot.flows.dev_loop.test_scope.runners.base.normalize_launcher_argv`](API-Reference-parrot.flows.dev_loop.test_scope.runners.base).
