# parrot._imports

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/_imports.py)

Lazy Import Utility for AI-Parrot.

This module provides a canonical pattern for lazily importing optional
dependencies across the codebase. It replaces the ad-hoc try/except patterns
previously scattered across 40+ files.

Usage::

    from parrot._imports import lazy_import, require_extra

    # Import a module lazily — raises clear error if not installed
    weasyprint = lazy_import("weasyprint", extra="pdf")

    # Verify all modules for an extra are available
    require_extra("db", "querysource", "psycopg2")

This module uses only Python stdlib — no external dependencies.

## Function `lazy_import`

Import a module lazily, raising a clear error if not installed.

Imports ``module_path`` using ``importlib.import_module`` and returns the
module object on success. If the module is not installed, raises an
``ImportError`` with an actionable install instruction.

This function is thread-safe because ``importlib.import_module`` is
thread-safe (it uses the module import lock internally).

`lazy_import(module_path: str, package_name: str | None = None, extra: str | None = None) -> ModuleType`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `module_path` | `str` |  | Dotted Python module path to import, e.g. ``"weasyprint"`` or ``"sentence_transformers"``. |
| `package_name` | `str \| None` | `None` | Human-readable pip package name. If omitted, the first segment of ``module_path`` is used. Use this when the pip name differs from the module name, e.g. ``package_name="sentence-transformers"`` for ``module_path="sentence_transformers"``. |
| `extra` | `str \| None` | `None` | AI-Parrot extras group name. When provided, the error message will suggest ``pip install ai-parrot[<extra>]``. When omitted, the error message will suggest ``pip install <package_name>`` directly. |

Returns: `ModuleType` — The imported module object.

Raises:

- `ImportError` — If ``module_path`` cannot be imported, with a message that
includes the install instruction.

## Function `load_satellite_attr`

Resolve a public name from a satellite package, lazily.

Used by the core namespace stubs (``parrot.manager``, ``parrot.a2a``,
``parrot.mcp``, ...) whose public API is implemented in a sibling
distribution that merges into the same ``parrot.*`` namespace via PEP 420.

Only a genuinely absent satellite module produces the "install the
package" hint. Any other ``ImportError`` is re-raised **unchanged** —
same type, same message, same traceback — with a diagnostic note
attached. Masking those was how a version skew between ``ai-parrot`` and
``ai-parrot-server`` (a satellite module importing a core symbol that the
installed core does not have) surfaced as a misleading "install
ai-parrot-server", pointing at a package that was already installed.

`load_satellite_attr(name: str, module_path: str, *, install: str, attr: str | None = None) -> object`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Public name being resolved, as written by the caller. Used in the error message. |
| `module_path` | `str` |  | Dotted path of the satellite module implementing it, e.g. ``"parrot.manager.manager"``. |
| `install` | `str` |  | pip install target advertised when the satellite is absent, e.g. ``"ai-parrot-server"`` or ``"ai-parrot-server[scheduler]"``. |
| `attr` | `str \| None` | `None` | Attribute to read from the module. Defaults to ``name``. |

Returns: `object` — The resolved attribute.

Raises:

- `ImportError` — If the satellite module is not installed (with the
install hint), or — re-raised untouched — whatever the satellite
module's own import failed with.
- `AttributeError` — If the module imports cleanly but does not define
the requested attribute.

## Function `require_extra`

Verify that all required modules for an extras group are importable.

Iterates over ``modules`` and calls ``lazy_import`` on each. If any module
is not importable, raises an ``ImportError`` with the install instruction
for the given ``extra``.

Useful as a guard at the top of a class or function that requires a full
extras group, rather than doing per-module lazy imports inside each method.

`require_extra(extra: str, *modules: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `extra` | `str` |  | AI-Parrot extras group name, e.g. ``"db"``, ``"pdf"``, ``"ocr"``. Used in the error message: ``pip install ai-parrot[<extra>]``. |
| `*modules` | `str` | `()` | One or more dotted Python module paths to check. |

Raises:

- `ImportError` — If any of the listed modules cannot be imported, with a
message directing the user to install the extras group.
