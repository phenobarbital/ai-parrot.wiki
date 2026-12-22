# parrot.knowledge.wiki.languages

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/languages/__init__.py)

Suffix registry for pluggable per-language wiki repo scanners.

Scanners are registered explicitly below (no entry-point discovery — see
the spec's rejected "external plugin packages" option). Each new
language plugin task adds one instantiation to :data:`_SCANNERS` and its
suffixes become part of :func:`scanned_suffixes`.

## Alias `LanguageOutline`

Re-exported from [`parrot.knowledge.wiki.languages.base.LanguageOutline`](API-Reference-parrot.knowledge.wiki.languages.base).

## Alias `LanguageScanner`

Re-exported from [`parrot.knowledge.wiki.languages.base.LanguageScanner`](API-Reference-parrot.knowledge.wiki.languages.base).

## Function `all_scanners`

Return the full registry, keyed by scanner name.

`all_scanners() -> dict[str, LanguageScanner]`

Returns: `dict[str, LanguageScanner]` — A shallow copy of the name -> scanner mapping.

## Function `get_scan_root`

Return the repository root set by :func:`set_scan_root`, if any.

`get_scan_root() -> Path | None`

Returns: `Path | None` — The absolute repository root, or ``None`` if no scan has set one yet (e.g. a scanner method called directly in a unit test).

## Function `scanned_suffixes`

Return the union of every registered scanner's suffixes.

`scanned_suffixes() -> frozenset[str]`

Returns: `frozenset[str]` — A frozenset of all claimed file suffixes.

## Function `scanner_for`

Return the registered scanner claiming ``suffix``, if any.

`scanner_for(suffix: str) -> LanguageScanner | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `suffix` | `str` |  | A file suffix including the leading dot (e.g. ``".php"``). |

Returns: `LanguageScanner | None` — The matching :class:`LanguageScanner`, or ``None`` when no scanner is registered for it.

## Function `set_scan_root`

Record the repository root of the scan currently in progress.

`set_scan_root(root: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Absolute repository root, as resolved by ``scan_repository()``. |
