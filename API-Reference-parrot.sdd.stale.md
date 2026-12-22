# parrot.sdd.stale

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/sdd/stale.py)

Stale SDD files: hand-copied, retired or no-longer-shipped files left in a repository (FEAT-795 M1).

Read-only: computes the stale set and the source-checkout guard; never writes or deletes.

## Alias `RECEIPT_PATH`

Re-exported from [`parrot.sdd.installer.RECEIPT_PATH`](API-Reference-parrot.sdd.installer).

## Attribute `RECEIPT_ROOTS`

Type: `tuple[str, ...]`

## Attribute `RETIRED_PATTERNS`

Type: `tuple[tuple[str, tuple[str, ...], str], ...]`

## Attribute `SDD_PREFIX_DIRS`

Type: `tuple[tuple[str, tuple[str, ...]], ...]`

## Attribute `SOURCE_CHECKOUT_MARKER`

## Alias `SUPPORTED_HOSTS`

Re-exported from [`parrot.sdd.installer.SUPPORTED_HOSTS`](API-Reference-parrot.sdd.installer).

## Class `StaleEntry`

One stale file: repo-relative ``path``, ``reason``, human ``detail``, ``symlink`` (never followed).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `reason` | `StaleReason` |  |  |
| `detail` | `str` |  |  |
| `symlink` | `bool` | `False` |  |

## Attribute `StaleReason`

## Function `find_stale`

Return stale SDD files for ``hosts``, ordered by repository-relative path.

`find_stale(root: Path, hosts: Sequence[str] = SUPPORTED_HOSTS) -> list[StaleEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `hosts` | `Sequence[str]` | `SUPPORTED_HOSTS` |  |

Returns: `list[StaleEntry]`

Raises:

- `ValueError` — If a requested host is unsupported.

## Function `has_symlinked_ancestor`

Return whether a folder between ``root`` and ``rel_path`` (exclusive) is a symlink.

`has_symlinked_ancestor(root: Path, rel_path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `rel_path` | `str` |  |  |

Returns: `bool`

## Function `is_safe_receipt_target`

Return whether a receipt entry is a clean relative path inside a folder the installer writes to.

The receipt is committed to the repository, so it is untrusted input: absolute paths, ``..``/``.``
segments, backslashes and paths outside :data:`RECEIPT_ROOTS` are rejected.

`is_safe_receipt_target(target: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |

Returns: `bool`

## Function `is_source_checkout`

Return whether ``root`` is the ai-parrot monorepo.

`is_source_checkout(root: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `bool`

## Alias `load_manifest`

Re-exported from [`parrot.sdd.installer.load_manifest`](API-Reference-parrot.sdd.installer).

## Alias `load_receipt`

Re-exported from [`parrot.sdd.installer.load_receipt`](API-Reference-parrot.sdd.installer).

## Attribute `logger`
