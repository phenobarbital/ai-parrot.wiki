# parrot_tools.security.parsers.prowler

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/security/parsers/prowler.py)

Catalog-level Prowler JSON parser.

Parses Prowler's JSON-OCSF output (array of finding objects) into the
catalog's ``ParsedReport``.

## Alias `ParsedReport`

Re-exported from [`parrot_tools.security.parsers._types.ParsedReport`](API-Reference-parrot_tools.security.parsers._types).

## Class `ProwlerParser`

Catalog-level parser for Prowler JSON-OCSF reports.

Accepts either a JSON array ``[{...}, ...]`` or NDJSON format.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `parser_version` | `str` | Fixed at ``"1.0.0"`` for v1 of this catalog. |

### Method `ProwlerParser.parse`

Parse Prowler JSON-OCSF output into a ``ParsedReport``.

`parse(content: bytes | Path) -> ParsedReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `bytes \| Path` |  | Raw Prowler JSON bytes or path to the JSON file. |

Returns: `ParsedReport` — Deterministic ``ParsedReport``.

### Method `ProwlerParser.extract_section`

Extract a named section from the Prowler JSON report.

`extract_section(content: bytes | Path, section: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `bytes \| Path` |  | Raw Prowler JSON bytes or path to the JSON file. |
| `section` | `str` |  | One of ``"summary"``, ``"critical"``, ``"high"``, ``"medium"``, ``"low"``, ``"executive"``, ``"full"``. |

Returns: `dict` — Dictionary with section-specific content.

Raises:

- `ValueError` — If ``section`` is not in the supported set.

## Alias `load_bytes`

Re-exported from [`parrot_tools.security.parsers._types.load_bytes`](API-Reference-parrot_tools.security.parsers._types).

## Alias `sort_findings`

Re-exported from [`parrot_tools.security.parsers._types.sort_findings`](API-Reference-parrot_tools.security.parsers._types).

## Alias `validate_section`

Re-exported from [`parrot_tools.security.parsers._types.validate_section`](API-Reference-parrot_tools.security.parsers._types).
