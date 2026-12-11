# parrot_tools.procedures.agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/procedures/agent.py)

ProceduresAgent — a gated transport adapter over ProceduresAnswerService (FEAT-601 M11, R3).

## Alias `AnswerOutcome`

Re-exported from [`parrot_tools.procedures.service.AnswerOutcome`](API-Reference-parrot_tools.procedures.service).

## Alias `AuthorizationDenied`

Re-exported from [`parrot_tools.procedures.retrieval.AuthorizationDenied`](API-Reference-parrot_tools.procedures.retrieval).

## Alias `Clarification`

Re-exported from [`parrot_tools.procedures.retrieval.Clarification`](API-Reference-parrot_tools.procedures.retrieval).

## Attribute `PROCEDURES_SYSTEM_PROMPT`

## Class `ProceduresAgent`

ReAct-capable agent whose every channel entrypoint passes the procedures release gate.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `ProceduresAnswerService` |  | The shared release service, which is the sole answer path. |
| `context_factory` | `Callable[[dict[str, Any]], RequestContext]` |  | Builds a trusted context from platform-session keyword arguments. |
| `**kwargs` | `Any` | `{}` | Forwarded to :class:`~parrot.bots.Agent`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent_id` | `str` |  |

### Method `ProceduresAgent.agent_tools`

Expose the procedures toolkit's tools to the ReAct loop.

`agent_tools() -> list[Any]`

Returns: `list[Any]`

### Method `ProceduresAgent.ask`

Release an answer through the service using only a trusted session context.

`ask(question: str, *args: Any, **kwargs: Any) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AIMessage`

### Method `ProceduresAgent.ask_stream`

Stream released content only; the service buffers before release.

`ask_stream(question: str, *args: Any, **kwargs: Any) -> AsyncIterator[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AsyncIterator[str]`

### Method `ProceduresAgent.invoke`

Use the same gate as :meth:`ask`, refusing an absent trusted session.

`invoke(*args: Any, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Any`

### Method `ProceduresAgent.render`

Render a released answer deterministically without model draft text.

`render(outcome: AnswerOutcome | Clarification) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `outcome` | `AnswerOutcome \| Clarification` |  | A released service outcome or a request for clarification. |

Returns: `str` — Chat-safe text constructed exclusively from released fields.

## Alias `ProceduresAnswerService`

Re-exported from [`parrot_tools.procedures.service.ProceduresAnswerService`](API-Reference-parrot_tools.procedures.service).

## Alias `ProceduresToolkit`

Re-exported from [`parrot_tools.procedures.toolkit.ProceduresToolkit`](API-Reference-parrot_tools.procedures.toolkit).

## Alias `RequestContext`

Re-exported from [`parrot_tools.procedures.retrieval.RequestContext`](API-Reference-parrot_tools.procedures.retrieval).

## Class `UngatedAnswerRefused`

An entrypoint was called without the session data needed to build a trusted context.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entrypoint` | `str` |  |  |

## Attribute `logger`
