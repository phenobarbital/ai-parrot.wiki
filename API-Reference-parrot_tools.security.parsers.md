# parrot_tools.security.parsers

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/security/parsers/__init__.py)

Catalog-level scanner parser registry.

Usage::

    from parrot_tools.security.parsers import get_report_parser, ParsedReport, ReportParser

    parser = get_report_parser("trivy")
    report = parser.parse(b"...trivy json...")
    summary = report.severity_summary
    top10 = report.top_findings

## Alias `AggregatorParser`

Re-exported from [`parrot_tools.security.parsers.aggregator.AggregatorParser`](ref:parrot_tools.security.parsers.aggregator).

## Alias `CheckovParser`

Re-exported from [`parrot_tools.security.parsers.checkov.CheckovParser`](ref:parrot_tools.security.parsers.checkov).

## Alias `CloudSploitParser`

Re-exported from [`parrot_tools.security.parsers.cloudsploit.CloudSploitParser`](ref:parrot_tools.security.parsers.cloudsploit).

## Alias `ParsedReport`

Re-exported from [`parrot_tools.security.parsers._types.ParsedReport`](ref:parrot_tools.security.parsers._types).

## Alias `ProwlerParser`

Re-exported from [`parrot_tools.security.parsers.prowler.ProwlerParser`](ref:parrot_tools.security.parsers.prowler).

## Alias `ReportParser`

Re-exported from [`parrot_tools.security.parsers._types.ReportParser`](ref:parrot_tools.security.parsers._types).

## Alias `TrivyParser`

Re-exported from [`parrot_tools.security.parsers.trivy.TrivyParser`](ref:parrot_tools.security.parsers.trivy).

## Function `get_report_parser`

Return the parser registered for the given scanner name.

`get_report_parser(scanner: str) -> ReportParser`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scanner` | `str` |  | One of ``"trivy"``, ``"cloudsploit"``, ``"prowler"``, ``"checkov"``, ``"aggregator"``. |

Returns: `ReportParser` — class:`ReportParser` instance for the requested scanner.

Raises:

- `ValueError` — If no parser is registered for the given scanner name.
