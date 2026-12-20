# parrot.clients.google.gemini4_runtime

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-client-google/src/parrot/clients/google/gemini4_runtime.py)

Shared request, tool-loop, streaming and lifecycle engine for the Gemini 4 client.

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.CompletionUsage`](API-Reference-parrot.models).

## Class `Gemini4Call`

Mutable state of one public client call, spanning all of its provider rounds.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  |  |
| `usage` | `CompletionUsage` | `CompletionUsage()` |  |
| `tool_calls` | `List[ToolCall]` | `list()` |  |
| `media` | `List[Dict[str, Any]]` | `list()` |  |
| `text` | `List[str]` | `list()` |  |
| `reasoning` | `List[str]` | `list()` |  |
| `pending_text` | `str` | `''` |  |
| `counted_usage` | `Set[str]` | `set()` |  |
| `finish_reason` | `Optional[str]` | `None` |  |
| `partial` | `Any` | `None` |  |
| `continuation_steps` | `List[Dict[str, Any]]` | `list()` |  |
| `message` | `Optional[AIMessage]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  |  |
| `usage` | `CompletionUsage` | `field(default_factory=CompletionUsage)` |  |
| `tool_calls` | `List[ToolCall]` | `field(default_factory=list)` |  |
| `media` | `List[Dict[str, Any]]` | `field(default_factory=list)` |  |
| `text` | `List[str]` | `field(default_factory=list)` |  |
| `reasoning` | `List[str]` | `field(default_factory=list)` |  |
| `pending_text` | `str` | `''` |  |
| `counted_usage` | `Set[str]` | `field(default_factory=set)` |  |
| `finish_reason` | `Optional[str]` | `None` |  |
| `partial` | `Any` | `None` |  |
| `continuation_steps` | `List[Dict[str, Any]]` | `field(default_factory=list)` |  |
| `message` | `Optional[AIMessage]` | `None` |  |

## Class `Gemini4RuntimeMixin`

Engine shared by every request path of ``GeminiClient``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `TRUNCATED_FINISH_REASONS` | `FrozenSet[str]` |  |

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.render.HistoryMessage`](API-Reference-parrot.memory.render).

## Alias `HitlAuditUnavailable`

Re-exported from [`parrot.human.journal.HitlAuditUnavailable`](API-Reference-parrot.human.journal).

## Alias `HumanInteractionInterrupt`

Re-exported from [`parrot.core.exceptions.HumanInteractionInterrupt`](API-Reference-parrot.core.exceptions).

## Alias `InvokeError`

Re-exported from [`parrot.exceptions.InvokeError`](API-Reference-parrot.exceptions).

## Alias `MediaInput`

Re-exported from [`parrot.clients.google.gemini4_io.MediaInput`](API-Reference-parrot.clients.google.gemini4_io).

## Class `StreamRound`

Events collected from one streamed provider request.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `Optional[str]` | `None` |  |
| `status` | `Optional[str]` | `None` |  |
| `interaction` | `Any` | `None` |  |
| `calls` | `Dict[str, Dict[str, Any]]` | `dict()` |  |
| `order` | `List[str]` | `list()` |  |
| `fragments` | `Dict[str, List[str]]` | `dict()` |  |
| `text` | `List[str]` | `list()` |  |
| `signatures` | `List[str]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `Optional[str]` | `None` |  |
| `status` | `Optional[str]` | `None` |  |
| `interaction` | `Any` | `None` |  |
| `calls` | `Dict[str, Dict[str, Any]]` | `field(default_factory=dict)` |  |
| `order` | `List[str]` | `field(default_factory=list)` |  |
| `fragments` | `Dict[str, List[str]]` | `field(default_factory=dict)` |  |
| `text` | `List[str]` | `field(default_factory=list)` |  |
| `signatures` | `List[str]` | `field(default_factory=list)` |  |

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `ToolCall`

Re-exported from [`parrot.models.ToolCall`](API-Reference-parrot.models).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Alias `gemini4_io`

Re-exported from [`parrot.clients.google.gemini4_io`](API-Reference-parrot.clients.google).
