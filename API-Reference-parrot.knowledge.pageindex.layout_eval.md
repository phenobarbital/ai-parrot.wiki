# parrot.knowledge.pageindex.layout_eval

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/pageindex/layout_eval.py)

Deterministic evaluation of layout-built PDF structure against LLM-built reference trees (FEAT-845).

## Alias `CandidateScore`

Re-exported from [`parrot.knowledge.pageindex.layout_structure.CandidateScore`](API-Reference-parrot.knowledge.pageindex.layout_structure).

## Attribute `DEFAULT_OUT`

## Class `EvalPair`

A PDF and reference-tree pair to evaluate.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |
| `pdf` | `Path` |  |  |
| `reference` | `Path` |  |  |
| `internal` | `bool` | `False` |  |

## Class `EvalReport`

Complete deterministic layout-evaluation report.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `created_at` | `str` |  |  |
| `min_confidence` | `float` |  |  |
| `recall_floor` | `float` |  |  |
| `results` | `list[EvalResult]` |  |  |
| `suggested_min_confidence` | `Optional[float]` |  |  |

## Class `EvalResult`

Metrics from evaluating one PDF/reference pair.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |
| `internal` | `bool` |  |  |
| `pages` | `int` |  |  |
| `structure_source` | `str` |  |  |
| `chosen_confidence` | `Optional[float]` |  |  |
| `candidates` | `list[CandidateScore]` |  |  |
| `reference_nodes` | `int` |  |  |
| `layout_nodes` | `int` |  |  |
| `recall_top` | `float` |  |  |
| `recall_all` | `float` |  |  |
| `page_agreement` | `float` |  |  |
| `seconds` | `float` |  |  |
| `unmatched_titles` | `list[str]` |  |  |

## Alias `build_page_index`

Re-exported from [`parrot.knowledge.pageindex.builder.build_page_index`](API-Reference-parrot.knowledge.pageindex.builder).

## Function `evaluate_pair`

Build a layout-only PageIndex tree and compare it with a reference tree.

`evaluate_pair(pair: EvalPair, *, min_confidence: float) -> EvalResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pair` | `EvalPair` |  |  |
| `min_confidence` | `float` |  |  |

Returns: `EvalResult`

## Attribute `logger`

## Function `main`

Run layout evaluation and write timestamped JSON and markdown reports.

`main(argv: Optional[list[str]] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Optional[list[str]]` | `None` |  |

Returns: `int`

## Alias `normalize_title`

Re-exported from [`parrot.knowledge.pageindex.segments.normalize_title`](API-Reference-parrot.knowledge.pageindex.segments).

## Function `suggest_threshold`

Suggest a threshold that separates pairs above and below the recall floor.

`suggest_threshold(results: Sequence[EvalResult], *, recall_floor: float = 0.8) -> Optional[float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `results` | `Sequence[EvalResult]` |  |  |
| `recall_floor` | `float` | `0.8` |  |

Returns: `Optional[float]`
