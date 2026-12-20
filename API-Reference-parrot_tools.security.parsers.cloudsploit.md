# parrot_tools.security.parsers.cloudsploit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/security/parsers/cloudsploit.py)

Catalog-level CloudSploit JSON parser.

Parses CloudSploit's scan JSON output (``findings`` + ``summary``) into the
catalog's ``ParsedReport``. Accepts both the raw CloudSploit JSON format and
the ``parrot_tools.cloudsploit.models.ScanResult`` serialized shape.

## Class `CloudSploitParser`

Catalog-level parser for CloudSploit scan JSON reports.

Accepts the CloudSploit native JSON format as emitted by its CLI as
well as the ``parrot_tools.cloudsploit.models.ScanResult`` serialized
shape.  Both have a ``findings`` list; the parser normalizes either.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `parser_version` | `str` | Fixed at ``"1.0.0"`` for v1 of this catalog. |

### Method `CloudSploitParser.parse`

Parse CloudSploit JSON into a ``ParsedReport``.

`parse(content: bytes | Path) -> ParsedReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `bytes \| Path` |  | Raw CloudSploit JSON bytes or path to the JSON file. |

Returns: `ParsedReport` — Deterministic ``ParsedReport`` with severity summary and top 10 findings sorted by severity desc, then finding_id asc.

### Method `CloudSploitParser.extract_section`

Extract a named section from the CloudSploit JSON report.

`extract_section(content: bytes | Path, section: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `bytes \| Path` |  | Raw CloudSploit JSON bytes or path to the JSON file. |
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
