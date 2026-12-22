# parrot.outputs.a2ui.recipes.migrate

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/outputs/a2ui/recipes/migrate.py)

Recipe schema migration — v1 -> v2 ``LayoutSpec`` (Module 6, FEAT-470 TASK-2542).

A v1 recipe's ``layout`` is exactly the legacy single-component shape
(``{"component": ..., "properties": {...}}``, nested ``{"$bind": ...}``
bindings) that :mod:`parrot.outputs.a2ui.compat` already knows how to
promote to the A2UI v1.0 wire shape (top-level props, ``{"path": ...}``
bindings) for a single :class:`~parrot.outputs.a2ui.models.Component` dict.
:func:`migrate_layout` reuses that exact transform — a v2 ``LayoutSpec`` IS
that same promoted shape.

:func:`migrate_store` sweeps an :class:`~parrot.outputs.a2ui.recipes.store.AbstractRecipeStore`,
re-saving every recipe still at ``schema_version < SUPPORTED_SCHEMA_VERSION``
(idempotent — a v2 recipe is a no-op) and reporting a :class:`MigrationReport`.

One-way import rule (G8): this module imports only a2ui core (``compat``)
plus sibling ``recipes`` modules — never ``parrot.bots``/``parrot.clients``/
``DatasetManager``.

## Class `MigrationReport`

Outcome of a :func:`migrate_store` sweep.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dry_run` | `bool` | `False` | Whether this sweep only inspected recipes without writing. |
| `migrated` | `list[str]` |  | Names of recipes actually migrated (or that WOULD be, under ``dry_run``). |
| `already_current` | `list[str]` |  | Names of recipes already at ``SUPPORTED_SCHEMA_VERSION`` on disk (idempotent no-ops). |
| `errors` | `dict[str, str]` |  | ``{name: error message}`` for recipes that failed to load or migrate — a single failure never aborts the sweep. |

## Function `migrate_layout`

Migrate a single recipe ``layout`` mapping from ``from_version`` to v2.

`migrate_layout(layout: dict[str, Any], *, from_version: int) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `layout` | `dict[str, Any]` |  | The raw ``layout`` mapping (before ``LayoutSpec`` validation), e.g. ``{"component": "Infographic", "properties": {...}}`` (v1) or an already-v2-shaped mapping. |
| `from_version` | `int` |  | The recipe's declared ``schema_version``. |

Returns: `dict[str, Any]` — The equivalent v2 layout mapping (component name + top-level props, ``{"path"}`` bindings — nested composite-descriptor ``properties`` wrappers, e.g. inside an ``Infographic``'s ``sections[].components[]``, are untouched: that is the composite's OWN authored-descriptor shape, not the wire ``Component`` shape ``LayoutSpec`` mirrors). Already-v2 input (``from_version >= SUPPORTED_SCHEMA_VERSION``) is returned as a shallow copy, unchanged.

Raises:

- `ValueError` — If ``from_version`` is outside ``[1, SUPPORTED_SCHEMA_VERSION]``.

## Function `migrate_store`

Migrate every recipe in ``store`` to ``SUPPORTED_SCHEMA_VERSION`` (idempotent).

Sweeps the unscoped (``owner=None``) recipe scope — the same scope
``store.list(owner=None)`` exposes; a caller with multiple known owner
scopes calls this once per owner. A recipe already at
``SUPPORTED_SCHEMA_VERSION`` on disk is a no-op (idempotent — checked via
``store._raw_schema_version``, NOT ``store.get()``, since `get()` always
returns an in-memory-migrated recipe and would otherwise make every
recipe look current). Each recipe is read, migrated, and re-saved with
its own ``store.get()``/``store.save()`` call — ``DBRecipeStore.save()``
is a single atomic ``SET`` per recipe (spec: "transacción por receta"),
so one recipe's failure never partially-writes another.

`migrate_store(store: AbstractRecipeStore, *, dry_run: bool = False) -> MigrationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `AbstractRecipeStore` |  | The recipe store to migrate in place. |
| `dry_run` | `bool` | `False` | If ``True``, only inspects recipes and reports what WOULD be migrated — never calls ``store.save``. |

Returns: `MigrationReport` — class:`MigrationReport` summarizing the sweep.
