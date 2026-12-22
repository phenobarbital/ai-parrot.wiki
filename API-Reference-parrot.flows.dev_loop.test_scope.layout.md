# parrot.flows.dev_loop.test_scope.layout

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/layout.py)

Python source-layout detection for test selection (FEAT-916). Stdlib only.

Three layouts are recognised:

* ``packages/<dist>/src/<top>/…`` — ai-parrot's uv workspace, always on; its tests live under
  ``packages/<dist>/tests``;
* ``src/<pkg>/…`` — a repository-root ``src`` layout;
* ``<pkg>/…`` — a flat layout, where ``<pkg>`` is the normalized ``[project].name`` of the repository-root
  ``pyproject.toml``.

Sources of the src and flat layouts belong to the single ``root`` distribution, whose tests live under the
repository-root ``tests/`` tree.

## Class `PythonLayout`

Where a tree's importable Python sources live (FEAT-916).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src_packages` | `tuple[str, ...]` | `()` |  |
| `flat_packages` | `tuple[str, ...]` | `()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `src_packages` | `tuple[str, ...]` | `()` | Top-level packages under a repository-root ``src/`` directory. |
| `flat_packages` | `tuple[str, ...]` | `()` | Top-level package directories at the repository root. |

### Method `PythonLayout.detect`

Detect the src and flat packages of ``worktree``; never raises for missing or invalid files.

`detect(worktree: Path) -> PythonLayout`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree` | `Path` |  | Repository root. |

Returns: `PythonLayout` — The detected layout. ``packages/<dist>/src`` needs no detection and is always recognised.

### Method `PythonLayout.module_name`

Return the dotted module of a source ``.py`` path (``__init__.py`` → its package).

`module_name(path: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | A repo-relative path. |

Returns: `str | None` — The dotted module name, or None for a non-source or non-Python path.

### Method `PythonLayout.distribution`

Return the distribution owning a source path.

`distribution(path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | A repo-relative path. |

Returns: `str` — ``<dist>`` for ``packages/<dist>/src/…``, ``root`` for src and flat sources.

Raises:

- `ValueError` — When the path is not a source path of this layout.

### Method `PythonLayout.tests_root`

Return the repo-relative tests root of a distribution.

`tests_root(distribution: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `distribution` | `str` |  | A distribution name, or ``root``. |

Returns: `str` — ``tests`` for the root distribution, else ``packages/<dist>/tests``.

### Method `PythonLayout.source_globs`

Return glob patterns, relative to the repository root, covering every source file of this layout.

`source_globs() -> tuple[str, ...]`

Returns: `tuple[str, ...]` — ``packages/*/src/**/*.py``, then one pattern per src package, then one per flat package.

### Method `PythonLayout.pythonpath`

Return the existing import roots of ``checkout``, in import-precedence order.

`pythonpath(checkout: Path, *, first: str | None = None) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `checkout` | `Path` |  | Root of the tree whose code must be imported. |
| `first` | `str \| None` | `None` | Distribution whose ``packages/<first>/src`` goes first, when it exists. |

Returns: `list[str]` — ``packages/<first>/src``, every other ``packages/*/src`` (sorted), ``src`` when this layout has src packages, and ``checkout`` itself when it has flat packages; missing directories are dropped.

## Attribute `ROOT_DISTRIBUTION`

Type: `str`
