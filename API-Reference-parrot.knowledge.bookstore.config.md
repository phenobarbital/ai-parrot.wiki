# parrot.knowledge.bookstore.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/bookstore/config.py)

Library directory resolution for the Bookstore.

Precedence (first match becomes the ``project`` scope):

1. ``PARROT_LIBRARY_DIR`` environment variable — explicit override.
2. ``<git root>/.parrot/library`` — repo-local library.
3. ``parrot_home()/library`` (``~/.parrot/library``, relocatable via
   ``PARROT_HOME``) — always appended as the ``global`` scope.

Environment variables are read on every call — never cached at import
time — so test ``monkeypatch.setenv`` is always seen (same contract as
:func:`parrot.knowledge.wiki.project.parrot_home`).

## Attribute `DB_FILENAME`

## Attribute `ENV_LIBRARY_DIR`

## Attribute `LIBRARY_SUBPATH`

## Class `LibraryLocation`

One resolved library directory with its precedence scope.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `Scope` |  | ``"project"`` (wins collisions) or ``"global"``. |
| `root` | `Path` |  | The ``.../library`` directory itself. |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `Scope` |  |  |
| `root` | `Path` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `db_path` | `Path` | Path of the catalog database (``library.db``). |
| `trees_dir` | `Path` | PageIndex ``storage_dir`` for this location (``trees/``). |

### Method `LibraryLocation.exists`

Whether this location holds an initialized catalog.

`exists() -> bool`

Returns: `bool`

## Attribute `Scope`

## Attribute `TREES_DIRNAME`

## Function `resolve_locations`

Resolve the ordered list of library locations.

`resolve_locations(cwd: Optional[Path] = None, include_global: bool = True, require_exists: bool = False) -> list[LibraryLocation]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `Optional[Path]` | `None` | Directory to resolve the project scope from (defaults to the process CWD). |
| `include_global` | `bool` | `True` | Append the ``~/.parrot/library`` global scope. |
| `require_exists` | `bool` | `False` | Drop locations without an initialized ``library.db`` (used by the read-only MCP server). |

Returns: `list[LibraryLocation]` — Ordered locations, project scope first. May be empty when ``require_exists=True`` and no catalog exists anywhere.
