# parrot.sdd.scripts.migrate_index

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/sdd/scripts/migrate_index.py)

One-shot migration: monolithic ``sdd/tasks/.index.json`` → per-spec index files.

The script reads the legacy monolith, groups tasks by their ``feature`` slug
(NOT ``feature_id`` — multiple specs share a numeric ID in the wild, so the
slug is the disambiguator), and writes one JSON file per feature into
``sdd/tasks/index/<feature>.json``. Tasks without a resolvable feature go to
``_orphans.json`` with a stderr warning per orphan.

The script is **idempotent** — re-running on the same input produces
byte-equivalent output. It NEVER modifies or deletes the source monolith;
removing the source is a separate, explicit step performed by a human after
verifying the migration.

## Alias `SddConfig`

Re-exported from [`parrot.sdd.config.SddConfig`](API-Reference-parrot.sdd.config).

## Alias `SddConfigError`

Re-exported from [`parrot.sdd.config.SddConfigError`](API-Reference-parrot.sdd.config).

## Alias `default_sdd_config`

Re-exported from [`parrot.sdd.config.default_sdd_config`](API-Reference-parrot.sdd.config).

## Alias `find_repo_root`

Re-exported from [`parrot.sdd.config.find_repo_root`](API-Reference-parrot.sdd.config).

## Alias `load_sdd_config`

Re-exported from [`parrot.sdd.config.load_sdd_config`](API-Reference-parrot.sdd.config).

## Function `main`

CLI entry point. Adds ``--root PATH`` (default: discovered from ``--source``).

Prints ``ERROR: <message>`` on stderr and returns ``2`` on ``SddConfigError``.

`main(argv: list[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `list[str] \| None` | `None` |  |

Returns: `int`

## Function `migrate`

Split the monolithic ``source`` index into per-spec files under ``dest``.

`migrate(source: Path, dest: Path, dry_run: bool = False, *, root: Path | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Path` |  | Path to the legacy ``sdd/tasks/.index.json``. |
| `dest` | `Path` |  | Directory where per-spec ``<feature>.json`` files are written (created if missing). |
| `dry_run` | `bool` | `False` | Write nothing. Print one line per planned file on stdout: ``PLAN <file>: feature_id=<id\|null> base_branch=<branch> spec=<path\|null> tasks=<n>``. Orphan warnings are still emitted on stderr. |
| `root` | `Path \| None` | `None` | Repository root holding ``sdd/config.json`` and ``sdd/specs/``. ``None`` means ``find_repo_root(source.resolve().parent)``. When that is ``None`` too, no spec lookup happens and ``default_sdd_config()`` supplies the base, never the current directory's repository. |

Returns: `int` — Process exit code: ``0`` on success.

Raises:

- `SddConfigError` — ``sdd/config.json`` exists but is invalid. Raised before any file is written.

## Alias `read_declared_base_branch`

Re-exported from [`parrot.knowledge.wiki.ledger.sdd_meta.read_declared_base_branch`](API-Reference-parrot.knowledge.wiki.ledger.sdd_meta).
