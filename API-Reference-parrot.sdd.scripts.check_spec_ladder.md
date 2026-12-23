# parrot.sdd.scripts.check_spec_ladder

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/sdd/scripts/check_spec_ladder.py)

``check_spec_ladder.py`` — deterministic check of a spec's Necessity Ladder (FEAT-909).

Exit matrix: 0 pass|skipped · 1 fail (at least one error finding) · 2 invalid (unparseable table or spec).

## Attribute `EXIT_BY_STATUS`

Type: `dict[str, int]`

## Attribute `LADDER_HEADING`

Type: `str`

## Class `LadderFinding`

One problem found in a ladder table.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `level` | `str` |  |  |
| `code` | `str` |  |  |
| `modules` | `list[str]` |  |  |
| `message` | `str` |  |  |

## Class `LadderReport`

Result of checking one spec.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `str` |  |  |
| `status` | `str` |  |  |
| `rows` | `list[LadderRow]` |  |  |
| `deferred` | `int` | `0` |  |
| `ladder_line` | `str` | `''` |  |
| `findings` | `list[LadderFinding]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `errors` | `list[LadderFinding]` | Findings that fail the check. |

## Class `LadderRow`

One row of a spec's `#### Necessity Ladder` table.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `module` | `str` |  |  |
| `name` | `str` |  |  |
| `rung` | `str` |  |  |
| `reuses` | `str` |  |  |
| `serves` | `str` |  |  |
| `new_code` | `str` |  |  |
| `est_loc` | `int \| None` |  |  |

## Attribute `MANIFEST_GLOBS`

Type: `tuple[str, ...]`

## Attribute `RUNGS`

Type: `tuple[str, ...]`

## Function `check_ladder`

Run L1–L5, L9 and the Totals check over one spec.

Never raises for a bad spec: an unreadable file or a ValueError from `parse_ladder` yields
status "invalid" with one error finding (`unreadable-spec` / `malformed-table`).
Module ids are normalized ("### Module 3: X" and "M3: X" both → "M3").
Evidence citations are every `path:NN` inside backticks in the "Reuses" cell.
Manifests are the tracked files matching MANIFEST_GLOBS (`git ls-files` with cwd=root);
when git fails, L5 is skipped with the `manifests-unreadable` warning.

`check_ladder(spec_path: Path, root: Path) -> LadderReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec_path` | `Path` |  |  |
| `root` | `Path` |  |  |

Returns: `LadderReport`

## Function `format_report`

Render status, findings in error-first order and the computed Ladder line.

`format_report(report: LadderReport) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `LadderReport` |  |  |

Returns: `str`

## Function `main`

CLI entry point: `<spec> [--root .] [--json]`; returns EXIT_BY_STATUS[report.status].

`main(argv: list[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `list[str] \| None` | `None` |  |

Returns: `int`

## Function `parse_ladder`

Rows of the `#### Necessity Ladder` table, in order.

Returns None when the spec has no such heading. The table is the first run of `|` lines after the
heading; HTML comments, the header row and the separator row are skipped.

`parse_ladder(spec_md: str) -> list[LadderRow] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec_md` | `str` |  |  |

Returns: `list[LadderRow] | None`

Raises:

- `ValueError` — The heading exists but a row does not have six cells, or there are no rows.
