# parrot.knowledge.bookstore.agentic_eval

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/bookstore/agentic_eval.py)

Host evaluation for Bookstore agentic retrieval; persist metrics, never source text.

## Attribute `BASELINE`

## Attribute `BASELINE_ROWS`

## Alias `Bookstore`

Re-exported from [`parrot.knowledge.bookstore.library.Bookstore`](API-Reference-parrot.knowledge.bookstore.library).

## Alias `BookstoreError`

Re-exported from [`parrot.knowledge.bookstore.library.BookstoreError`](API-Reference-parrot.knowledge.bookstore.library).

## Class `EvalQuestion`

Question provenance and exactly one pinned gold address.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `question_id` | `str` |  |  |
| `book_id` | `str` |  |  |
| `question` | `str` |  |  |
| `provenance` | `Literal['handwritten', 'generated']` |  |  |
| `doc_id` | `str` |  |  |
| `revision` | `str` |  |  |
| `generation` | `int` |  |  |
| `gold_kind` | `Literal['seq', 'node', 'page']` |  |  |
| `gold_seq` | `Optional[int]` | `None` |  |
| `gold_node_id` | `Optional[str]` | `None` |  |
| `gold_page` | `Optional[int]` | `None` |  |

## Class `EvalSettings`

Validated corpus paths and experiment settings.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `library` | `Path` |  |  |
| `questions` | `Path` |  |  |
| `llm` | `str` | `'google:gemini-3.5-flash-lite'` |  |
| `concurrency` | `int` | `1` |  |
| `out_dir` | `Path` | `Path('artifacts/logs/bookstore_agentic_eval')` |  |

## Attribute `FAILED_STOPS`

## Attribute `HANDWRITTEN_ROWS`

## Alias `LibraryLocation`

Re-exported from [`parrot.knowledge.bookstore.config.LibraryLocation`](API-Reference-parrot.knowledge.bookstore.config).

## Attribute `MAX_GENERATED`

## Attribute `MAX_PROBES_PER_BOOK`

## Attribute `MAX_TOOL_CALLS`

## Attribute `MIN_COMPLETED_HANDWRITTEN`

## Attribute `MIN_COMPLETED_TOTAL`

## Attribute `MIN_SEGMENT_TOKENS`

## Attribute `QUESTIONS_PER_BOOK`

## Attribute `SEED`

## Attribute `SWEEPS`

Type: `tuple[tuple[str, int, int], ...]`

## Attribute `TIMEOUT_S`

## Attribute `TOTAL_ROWS`

## Function `build_metrics`

Assemble the metric-only report payload (no excerpts, prompts, answers or provider text).

`build_metrics(rows: list[dict[str, Any]], books: dict[str, dict[str, Any]], fixture_sha256: str, settings: EvalSettings) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `list[dict[str, Any]]` |  |  |
| `books` | `dict[str, dict[str, Any]]` |  |  |
| `fixture_sha256` | `str` |  |  |
| `settings` | `EvalSettings` |  |  |

Returns: `dict[str, Any]`

## Function `build_plan`

Return the frozen plan: baseline for every question, then four sweeps for handwritten ones.

`build_plan(questions: list[EvalQuestion]) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `questions` | `list[EvalQuestion]` |  |  |

Returns: `list[dict[str, Any]]`

## Function `error_category`

Map an exception to a safe category; the message is never used.

`error_category(exc: BaseException) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exc` | `BaseException` |  |  |

Returns: `str`

## Function `evaluate_library`

Run the frozen 140-row plan and return numeric report paths and recommendation.

`evaluate_library(settings: EvalSettings) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `settings` | `EvalSettings` |  |  |

Returns: `dict[str, Any]`

## Function `generate_questions`

Generate questions once from known >=40-token segments without saving source text.

`generate_questions(settings: EvalSettings) -> list[EvalQuestion]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `settings` | `EvalSettings` |  |  |

Returns: `list[EvalQuestion]`

## Function `gold_hit`

Apply the spec's gold-hit rule against validated citations.

`gold_hit(question: EvalQuestion, citations: list[dict[str, Any]], ctx: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `EvalQuestion` |  |  |
| `citations` | `list[dict[str, Any]]` |  |  |
| `ctx` | `dict[str, Any]` |  |  |

Returns: `bool`

## Function `is_stale`

Whether the pinned address no longer matches the live book.

`is_stale(question: EvalQuestion, ctx: dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `EvalQuestion` |  |  |
| `ctx` | `dict[str, Any]` |  |  |

Returns: `bool`

## Function `load_questions`

Load and validate a fixture; return the questions and the fixture file hash.

`load_questions(path: Path) -> tuple[list[EvalQuestion], str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |

Returns: `tuple[list[EvalQuestion], str]`

## Attribute `logger`

## Function `main`

Run library/questions/llm/concurrency options or explicit generate-questions mode.

`main(argv: Optional[list[str]] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Optional[list[str]]` | `None` |  |

Returns: `int`

## Function `render_report`

Render a numeric-only markdown report.

`render_report(metrics: dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `metrics` | `dict[str, Any]` |  |  |

Returns: `str`

## Alias `resolve_adapter`

Re-exported from [`parrot.knowledge.bookstore._llm.resolve_adapter`](API-Reference-parrot.knowledge.bookstore._llm).

## Function `select_recommendation`

Apply the fixed coverage gate, quality gate and tie-break rule to the 140 rows.

Returns ``{"status": "insufficient_coverage" | "retain_baseline" | "candidate", "setting": ...}``.
A candidate whose handwritten coverage is below 17/21 cannot qualify; independently winning
knobs are never combined because only the five frozen settings are ever considered.

`select_recommendation(rows: list[dict[str, Any]]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `list[dict[str, Any]]` |  |  |

Returns: `dict[str, Any]`

## Function `setting_stats`

Counts and medians for a group of rows; missing/error rows count as zero quality.

`setting_stats(rows: list[dict[str, Any]]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `list[dict[str, Any]]` |  |  |

Returns: `dict[str, Any]`

## Function `tree_snapshot`

Return text-free tree shape metrics, per-node owned ranges and a snapshot hash.

`tree_snapshot(tree: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`
