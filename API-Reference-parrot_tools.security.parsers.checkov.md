# parrot_tools.security.parsers.checkov

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/security/parsers/checkov.py)

Catalog-level Checkov JSON parser.

Parses Checkov's ``check_type`` / ``results`` JSON format into the catalog's
``ParsedReport``.

## Class `CheckovParser`

Catalog-level parser for Checkov JSON reports.

Accepts both single-check-type ``{check_type, results, ...}`` and a
list of per-check-type objects (Checkov can produce either).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `parser_version` | `str` | Fixed at ``"1.0.0"`` for v1 of this catalog. |

### Method `CheckovParser.parse`

Parse Checkov JSON into a ``ParsedReport``.

`parse(content: bytes | Path) -> ParsedReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `bytes \| Path` |  | Raw Checkov JSON bytes or path to the JSON file. |

Returns: `ParsedReport` — Deterministic ``ParsedReport``.

### Method `CheckovParser.extract_section`

Extract a named section from the Checkov JSON report.

`extract_section(content: bytes | Path, section: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `bytes \| Path` |  | Raw Checkov JSON bytes or path to the JSON file. |
| `section` | `str` |  | One of ``"summary"``, ``"critical"``, ``"high"``, ``"medium"``, ``"low"``, ``"executive"``, ``"full"``. |

Returns: `dict` — Dictionary with section-specific content.

Raises:

- `ValueError` — If ``section`` is not in the supported set.

## Alias `ParsedReport`

Re-exported from [`parrot_tools.security.parsers._types.ParsedReport`](API-Reference-parrot_tools.security.parsers._types).

## Alias `load_bytes`

Re-exported from [`parrot_tools.security.parsers._types.load_bytes`](API-Reference-parrot_tools.security.parsers._types).

## Alias `sort_findings`

Re-exported from [`parrot_tools.security.parsers._types.sort_findings`](API-Reference-parrot_tools.security.parsers._types).

## Alias `validate_section`

Re-exported from [`parrot_tools.security.parsers._types.validate_section`](API-Reference-parrot_tools.security.parsers._types).
