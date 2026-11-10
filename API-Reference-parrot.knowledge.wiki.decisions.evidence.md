# parrot.knowledge.wiki.decisions.evidence

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/evidence.py)

ADR citations, evidence refs and freshness checks (FEAT-578 Module 3).

Citation extraction is Python-only and deliberately narrow: comment tokens
from :mod:`tokenize` and docstrings from :mod:`ast`. An executable string
literal is data, not rationale, so ``x = "see ADR-42"`` is never a citation
(spec §2).

## Alias `ADR_PARSE_FAILED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_PARSE_FAILED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_PATH_OUTSIDE_ROOT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_PATH_OUTSIDE_ROOT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_SOURCE_UNAVAILABLE`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_SOURCE_UNAVAILABLE`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Class `Citation`

One canonical ADR alias reference in a Python source file.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `alias` | `str` |  |  |
| `rel_path` | `str` |  |  |
| `line` | `int` |  |  |
| `page_id` | `str` |  |  |
| `qualname` | `str \| None` |  |  |
| `start_line` | `int` |  |  |
| `end_line` | `int` |  |  |
| `kind` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `alias` | `str` |  |  |
| `rel_path` | `str` |  |  |
| `line` | `int` |  |  |
| `page_id` | `str` |  |  |
| `qualname` | `str \| None` |  |  |
| `start_line` | `int` |  |  |
| `end_line` | `int` |  |  |
| `kind` | `str` |  |  |

## Alias `DecisionDiagnostic`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDiagnostic`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `EvidenceRef`

Re-exported from [`parrot.knowledge.wiki.decisions.models.EvidenceRef`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Attribute `FRESHNESS_CURRENT`

## Attribute `FRESHNESS_MISSING`

## Attribute `FRESHNESS_STALE`

## Attribute `FRESHNESS_UNVERIFIED`

## Function `build_evidence`

Construct one ``EvidenceRef`` over a 1-based inclusive line span.

`build_evidence(rel_path: str, source: str, page_id: str, start_line: int, end_line: int, kind: str) -> EvidenceRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  |  |
| `source` | `str` |  |  |
| `page_id` | `str` |  |  |
| `start_line` | `int` |  |  |
| `end_line` | `int` |  |  |
| `kind` | `str` |  |  |

Returns: `EvidenceRef`

## Function `extract_python_citations`

Find configured ADR aliases in comments and docstrings of one Python file.

Module-level comments attach to the file and are reported as file scope
(``page_id='file:<rel>'``, ``qualname=None``) — spec §2.

`extract_python_citations(rel_path: str, source: str, known_prefixes: frozenset[str] | None = None) -> tuple[list[Citation], list[DecisionDiagnostic]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rel_path` | `str` |  |  |
| `source` | `str` |  |  |
| `known_prefixes` | `frozenset[str] \| None` | `None` |  |

Returns: `tuple[list[Citation], list[DecisionDiagnostic]]` — ``(citations, diagnostics)``. A file that cannot be tokenized or parsed yields an ``ADR_PARSE_FAILED`` diagnostic and no citations, never an exception: one bad file must not abort a whole sync.

## Attribute `logger`

## Alias `normalize_adr_alias`

Re-exported from [`parrot.knowledge.wiki.decisions.parser.normalize_adr_alias`](API-Reference-parrot.knowledge.wiki.decisions.parser).

## Function `sha1_of_span`

SHA-1 of the exact bytes an evidence span was read from.

`sha1_of_span(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `str`

## Alias `sym_concept_id`

Re-exported from [`parrot.knowledge.wiki.symbols.sym_concept_id`](API-Reference-parrot.knowledge.wiki.symbols).

## Function `verify_freshness`

Check one evidence span against the current bytes on disk.

`verify_freshness(root: Path | None, evidence: EvidenceRef) -> tuple[str, DecisionDiagnostic | None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path \| None` |  | Local project root, or ``None`` for a store-only/remote namespace. ``None`` yields ``unverified`` — spec §2: "If no project root is available, report unverified, never current." |
| `evidence` | `EvidenceRef` |  |  |

Returns: `tuple[str, DecisionDiagnostic | None]` — ``(freshness, diagnostic_or_None)``. A changed hash is ``stale``, an absent file is ``missing``; neither rewrites the stored record — reads never mutate review status (spec §2).
