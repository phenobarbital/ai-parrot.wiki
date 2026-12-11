# parrot.knowledge.pageindex.agentic

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/pageindex/agentic.py)

PageIndex stage-2 agentic retrieval (FEAT-843): bounded read loop with validated citations.

## Class `AgenticAnswer`

Structured final answer proposed by the retrieval model.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `answer` | `Optional[str]` | `None` |  |
| `citations` | `list[ProposedCitation]` |  |  |

## Class `AgenticRetriever`

Runs the bounded stage-2 loop on a dedicated client holding only ledger-wrapped read tools.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `AbstractClient` |  |  |
| `model` | `Optional[str]` |  |  |
| `read_tools` | `Sequence[AbstractTool]` |  |  |
| `load_revision` | `Callable[[str, str], Optional[DocumentRevision]]` |  |  |

### Method `AgenticRetriever.run`

Run the supervised stage-2 loop under the caller-provided absolute deadline.

Termination semantics callers must size for:

* **Cap-fill ends the loop immediately.** The controller sets its stop event as soon
  as the last admitted tool call completes, so a model that uses *exactly*
  ``max_tool_calls`` reads returns ``stopped="max_tool_calls"`` with no answer. Size
  ``max_tool_calls`` one above the read count you expect.
* **A provider-done / stop tie resolves to ``max_tool_calls``.** When the provider
  finishes in the same tick the cap is reached, ``asyncio.wait`` reports both and the
  stop branch wins, discarding a completed answer.
* **A provider failure is not raised.** It returns ``stopped="provider_error"`` with
  ``answer=None`` and the reads already charged against the budget.

`run(*, tree_name: str, query: str, candidates: list[dict[str, Any]], outline: dict[str, Any], generation: Optional[int], budget_chars: int, max_reads: int, max_tool_calls: int, deadline: float, draft_answer: bool) -> EvidenceBundle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `query` | `str` |  |  |
| `candidates` | `list[dict[str, Any]]` |  |  |
| `outline` | `dict[str, Any]` |  |  |
| `generation` | `Optional[int]` |  |  |
| `budget_chars` | `int` |  |  |
| `max_reads` | `int` |  |  |
| `max_tool_calls` | `int` |  |  |
| `deadline` | `float` |  |  |
| `draft_answer` | `bool` |  |  |

Returns: `EvidenceBundle`

### Method `AgenticRetriever.parse_answer`

Parse the first fenced or balanced JSON object in ``text`` into an answer.

`parse_answer(text: str) -> Optional[AgenticAnswer]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `Optional[AgenticAnswer]`

## Attribute `BUDGET_MESSAGE`

## Class `EvidenceBundle`

Evidence and outcome accumulated by one agentic retrieval request.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `query` | `str` |  |  |
| `generation` | `Optional[int]` | `None` |  |
| `candidates` | `list[dict[str, Any]]` |  |  |
| `reads` | `list[LedgerEntry]` |  |  |
| `citations` | `list[Citation]` |  |  |
| `rejected` | `list[RejectedCitation]` |  |  |
| `answer` | `Optional[str]` | `None` |  |
| `grounded` | `bool` | `False` |  |
| `tool_calls` | `int` | `0` |  |
| `chars_read` | `int` | `0` |  |
| `stopped` | `StopReason` | `'answered'` |  |
| `usage` | `dict[str, int]` |  |  |
| `rendered_citations` | `str` | `''` |  |

## Attribute `SYSTEM_PROMPT`

## Function `clip_read_result`

Return ``result`` cut to at most ``allowance`` stored-text characters.

`clip_read_result(result: ReadResult, allowance: int) -> ReadResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `ReadResult` |  |  |
| `allowance` | `int` |  |  |

Returns: `ReadResult`

## Function `clone_for_tools`

Shallow-copy ``client`` with an isolated tool registry.

Credentials, the SDK-client cache, and the session remain shared while the
cloned client receives a fresh manager with no registered tools.

`clone_for_tools(client: AbstractClient) -> AbstractClient`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `AbstractClient` |  |  |

Returns: `AbstractClient`

## Function `require_tool_loop`

Raise ``ValueError`` naming the client when it declares ``supports_tool_loop = False``.

FEAT-848: agentic retrieval needs a client whose text ``ask()`` executes tool calls. The flag is
read with a ``True`` default, so a duck-typed client without the attribute keeps today's behaviour.

`require_tool_loop(client: AbstractClient) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `AbstractClient` |  |  |

Raises:

- `ValueError` — ``client`` declares that its ``ask()`` runs no tool loop.
