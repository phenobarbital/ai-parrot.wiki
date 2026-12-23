# parrot.clients.amazon.budget

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-client-amazon/src/parrot/clients/amazon/budget.py)

Bedrock (and, appended by TASK-3142, Mantle) question-budget adapters (FEAT-550, spec §3 M4/M5).

Counting is a local estimate unless a strict qualification matches; usage normalization
follows spec §2.2 (all input categories summed once, provider totals ignored).

## Class `BedrockBudgetAdapter`

Prepared-payload counting and usage normalization for Runtime text APIs.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `counter` | `Optional[TokenCounter]` | `None` |  |
| `method` | `Optional[str]` | `None` |  |

### Method `BedrockBudgetAdapter.count_input`

Estimate locally or require an exact qualified Runtime counting path.

`count_input(payload: dict[str, Any], *, route: str, mode: str, registry: tuple[QualificationRecord, ...] = STRICT_QUALIFICATIONS, endpoint: str = '') -> TokenEstimate`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `dict[str, Any]` |  |  |
| `route` | `str` |  |  |
| `mode` | `str` |  |  |
| `registry` | `tuple[QualificationRecord, ...]` | `STRICT_QUALIFICATIONS` |  |
| `endpoint` | `str` | `''` |  |

Returns: `TokenEstimate`

### Method `BedrockBudgetAdapter.normalize_usage`

Normalize disjoint cache/input/output categories; reject missing usage.

`normalize_usage(raw: dict[str, Any], *, route: str) -> BudgetUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `dict[str, Any]` |  |  |
| `route` | `str` |  |  |

Returns: `BudgetUsage`

### Method `BedrockBudgetAdapter.prepare_finalization`

Preserve completed evidence as text and remove tool-generation fields.

`prepare_finalization(frame: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `frame` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

## Attribute `FINALIZATION_INSTRUCTION`

## Class `MantleBudgetAdapter`

Chat Completions (Bedrock Mantle) counting and usage normalization; estimated mode only until qualified (spec §3 M5).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `counter` | `Optional[TokenCounter]` | `None` |  |
| `method` | `Optional[str]` | `None` |  |

### Method `MantleBudgetAdapter.count_input`

Count the prepared wire body (messages, tools, response_format) — never a Python type object.

`count_input(payload: dict[str, Any], *, route: str = 'chat_completions', mode: str = 'estimated', registry: tuple[QualificationRecord, ...] = STRICT_QUALIFICATIONS, endpoint: str = '') -> TokenEstimate`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `dict[str, Any]` |  |  |
| `route` | `str` | `'chat_completions'` |  |
| `mode` | `str` | `'estimated'` |  |
| `registry` | `tuple[QualificationRecord, ...]` | `STRICT_QUALIFICATIONS` |  |
| `endpoint` | `str` | `''` |  |

Returns: `TokenEstimate`

### Method `MantleBudgetAdapter.normalize_usage`

prompt_tokens/completion_tokens are complete aggregates; cached/reasoning details are retained, never re-added (spec §2.2).

`normalize_usage(raw: Any, *, route: str = 'chat_completions') -> BudgetUsage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `Any` |  |  |
| `route` | `str` | `'chat_completions'` |  |

Returns: `BudgetUsage`

### Method `MantleBudgetAdapter.prepare_finalization`

Drop tools/tool_choice, render tool protocol as text, keep response_format, append the finalization instruction.

`prepare_finalization(frame: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `frame` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

## Function `canonical_json`

Deterministic JSON for counting and fingerprints (spec §2.2).

`canonical_json(obj: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `obj` | `Any` |  |  |

Returns: `str`

## Function `fingerprint`

sha256 over canonical token-bearing fields + route + model id.

`fingerprint(payload: dict[str, Any], *, route: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `dict[str, Any]` |  |  |
| `route` | `str` |  |  |

Returns: `str`

## Function `local_counter`

Return (counter, method_name); prefer an already-available tiktoken encoding, never download.

Mirrors ``parrot.memory.compaction.tokens.resolve_default_counter()`` —
``TiktokenCounter.__init__`` only records the encoding name (it never
loads anything), so a bare ``TiktokenCounter(...)`` construction can
never raise and never proves the encoding is actually available. This
eagerly calls ``tiktoken.get_encoding(...)`` (which tiktoken caches
per-process) so a load/download failure is caught HERE, with a clean
fallback to the heuristic counter, instead of surfacing later as an
unhandled exception from `count_input()`'s hot path (code-reviewer
finding, FEAT-550 wrap-up).

`local_counter() -> tuple[TokenCounter, str]`

Returns: `tuple[TokenCounter, str]`
