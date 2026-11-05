# parrot.flows.dev_loop.test_scope.impact

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/impact.py)

Import-impact selector and core detector (FEAT-563, spec Module 2).

Stdlib-only: one AST pass builds a reverse import index for test modules and
for source modules, used by the merge tier (impacted tests) and by the merge
and feature tiers (core detection by transitive source fan-in).

## Alias `CoreHit`

Re-exported from [`parrot.flows.dev_loop.test_scope.datatypes.CoreHit`](API-Reference-parrot.flows.dev_loop.test_scope.datatypes).

## Attribute `INDEX_CACHE_PREFIX`

Type: `str`

## Class `ImportIndex`

Reverse import index over one worktree.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `by_module` | `dict[str, set[str]]` | `dict()` |  |
| `src_importers` | `dict[str, set[str]]` | `dict()` |  |
| `module_dist` | `dict[str, str]` | `dict()` |  |
| `skipped` | `list[str]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `by_module` | `dict[str, set[str]]` | `field(default_factory=dict)` |  |
| `src_importers` | `dict[str, set[str]]` | `field(default_factory=dict)` |  |
| `module_dist` | `dict[str, str]` | `field(default_factory=dict)` |  |
| `skipped` | `list[str]` | `field(default_factory=list)` |  |

### Method `ImportIndex.build`

Parse every test and source module under `worktree` once.

`build(worktree: Path) -> 'ImportIndex'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |

Returns: `'ImportIndex'`

### Method `ImportIndex.load_or_build`

Reuse a cache keyed by `git rev-parse HEAD^{tree}` in the per-worktree git dir.

`load_or_build(worktree: Path) -> 'ImportIndex'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  |  |

Returns: `'ImportIndex'`

## Alias `ScopePolicy`

Re-exported from [`parrot.flows.dev_loop.test_scope.policy.ScopePolicy`](API-Reference-parrot.flows.dev_loop.test_scope.policy).

## Function `detect_core`

CoreHit per changed source file with fan-in ≥ threshold or listed in `policy.core_paths`.

`detect_core(index: ImportIndex, changed: Sequence[str], *, policy: ScopePolicy) -> list[CoreHit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `index` | `ImportIndex` |  |  |
| `changed` | `Sequence[str]` |  |  |
| `policy` | `ScopePolicy` |  |  |

Returns: `list[CoreHit]`

## Alias `distribution_of`

Re-exported from [`parrot.flows.dev_loop.test_scope.mirror.distribution_of`](API-Reference-parrot.flows.dev_loop.test_scope.mirror).

## Function `impacted_tests`

Test files importing a changed module directly, or via ≤ `depth` source-module hops. Sorted.

`impacted_tests(index: ImportIndex, changed: Sequence[str], *, worktree: Path, depth: int) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `index` | `ImportIndex` |  |  |
| `changed` | `Sequence[str]` |  |  |
| `worktree` | `Path` |  |  |
| `depth` | `int` |  |  |

Returns: `list[str]`

## Function `module_aliases`

Return `module` plus its meta_path alias (`parrot.tools.x` ↔ `parrot_tools.x`).

`module_aliases(module: str) -> tuple[str, ...]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `module` | `str` |  |  |

Returns: `tuple[str, ...]`

## Function `module_name_for`

Map `packages/<dist>/src/<top>/a/b.py` to `<top>.a.b` (`__init__.py` → package).

A `parrot/tools/<x>` source path yields its dotted name; callers that need the
`parrot_tools.<x>` alias use `module_aliases`. Returns None for non-source paths.

`module_name_for(path: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `str | None`

## Function `source_fanin`

Count of source modules importing `module` DIRECTLY, and their distributions.

Direct, not transitive (FEAT-620). A transitive walk inherits the upstream
closure of any hub the module happens to be imported by, which saturates:
measured on dev@76a7d7b22 the self-contained leaf
`parrot/outputs/a2ui/linked/dsl.py` scored 1041 against `parrot/clients/base.py`'s
1024 - the leaf ranked higher than genuine core. Direct importers separate
those cases by ~15x (2 vs 35).

The module's own distribution is NOT included - `detect_core` unions it.

`source_fanin(index: ImportIndex, module: str) -> tuple[int, frozenset[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `index` | `ImportIndex` |  |  |
| `module` | `str` |  |  |

Returns: `tuple[int, frozenset[str]]`
