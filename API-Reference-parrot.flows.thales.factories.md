# parrot.flows.thales.factories

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/thales/factories.py)

Research agent & node factories for the "Thales" research flow (FEAT-425).

Module 2: builds the per-run research agents for the three v1 sources —
web search, deep research, arxiv — registers them in an ephemeral per-run
:class:`~parrot.registry.registry.AgentRegistry` so
``AgentsFlow.from_definition`` (TASK-2231) can resolve them, and normalizes
each source's raw output (plus grounding/groundedness metadata) into
``Finding``/``SourceClaim`` lists (spec §2 Overview, §6 Codebase Contract).

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Alias `Agent`

Re-exported from [`parrot.bots.agent.Agent`](API-Reference-parrot.bots.agent).

## Alias `AgentRegistry`

Re-exported from [`parrot.registry.registry.AgentRegistry`](API-Reference-parrot.registry.registry).

## Attribute `DEFAULT_DEEP_RESEARCH_LLM`

## Alias `Finding`

Re-exported from [`parrot.flows.thales.models.Finding`](API-Reference-parrot.flows.thales.models).

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Alias `ResearchAngle`

Re-exported from [`parrot.flows.thales.models.ResearchAngle`](API-Reference-parrot.flows.thales.models).

## Alias `SourceClaim`

Re-exported from [`parrot.flows.thales.models.SourceClaim`](API-Reference-parrot.flows.thales.models).

## Alias `ThalesConfig`

Re-exported from [`parrot.flows.thales.models.ThalesConfig`](API-Reference-parrot.flows.thales.models).

## Alias `WebSearchAgent`

Re-exported from [`parrot.bots.search.WebSearchAgent`](API-Reference-parrot.bots.search).

## Function `arxiv_to_findings`

Normalize an ``ArxivTool._execute()`` result dict into ``Finding``s.

Each returned paper maps 1:1 onto one ``Finding``/``SourceClaim`` pair:
``title``/``authors``/``published``/``pdf_url``/``journal_ref`` carry
over directly; ``published`` is never invented — papers without a
publication date keep ``published_date=None``.

`arxiv_to_findings(execute_result: dict[str, Any], *, accessed_date: str, config: ThalesConfig, groundedness_report: Optional[dict[str, Any]] = None) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `execute_result` | `dict[str, Any]` |  | The dict returned by ``ArxivTool._execute()`` (keys: ``"query"``, ``"count"``, ``"papers"``, ``"message"``). |
| `accessed_date` | `str` |  | ISO date this source was retrieved. |
| `config` | `ThalesConfig` |  | The run's :class:`ThalesConfig` (paragraph cap). |
| `groundedness_report` | `Optional[dict[str, Any]]` | `None` | Optional ``GroundednessReport`` dump (see :func:`extract_groundedness_report`). When present, claims are labeled ``"groundedness"``; otherwise ``"unverified"`` (tool calls carry real ``ToolCall.result`` evidence, so this is never ``"provider_grounding"``). |

Returns: `list[Finding]` — class:`Finding` per paper in ``execute_result["papers"]``.

## Function `build_agent_registry`

Build an ephemeral per-run ``AgentRegistry`` holding all research agents.

Registers one agent per ``(angle, source)`` pair (for the agent-backed
sources — ``web`` and ``arxiv``; deep research has no agent of its own,
see :func:`build_deep_research_caller`) under a deterministic name
(``thales-<source>-<angle_id>``) as a singleton, so downstream
flow-definition assembly (TASK-2231) can eagerly resolve them via
``AgentsFlow.from_definition(agent_registry=...)``.

`build_agent_registry(angles: list[ResearchAngle], config: ThalesConfig) -> AgentRegistry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `angles` | `list[ResearchAngle]` |  | All research angles for this run. |
| `config` | `ThalesConfig` |  | The run's :class:`ThalesConfig`; ``config.sources`` selects which per-angle agents get registered. |

Returns: `AgentRegistry` — A populated, ephemeral ``AgentRegistry`` (not yet eagerly resolved — left to the caller / TASK-2231).

## Function `build_arxiv_agent`

Build a per-angle arxiv research agent.

`build_arxiv_agent(angle: ResearchAngle, config: ThalesConfig) -> Agent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `angle` | `ResearchAngle` |  | The research angle this agent investigates. |
| `config` | `ThalesConfig` |  | The run's :class:`ThalesConfig`. |

Returns: `Agent` — class:`Agent` carrying :class:`ArxivTool` with groundedness scoring enabled.

## Function `build_deep_research_caller`

Build an async callable wrapping a client's ``ask(deep_research=True)``.

``deep_research`` is a cross-provider flag on the ``AbstractClient.ask()``
contract (``clients/base.py:1631``): Google routes to the background
Deep Research interactions agent, Anthropic applies an enhanced research
system prompt, OpenAI resolves to deep-research models, and Bedrock
**logs and ignores** the flag — degrading to a plain ask rather than
raising. The returned callable never special-cases any provider: every
client's ``ask()`` implementation accepts the flag.

`build_deep_research_caller(config: ThalesConfig, *, llm: str = DEFAULT_DEEP_RESEARCH_LLM) -> Callable[[str], Awaitable[AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `ThalesConfig` |  | The run's :class:`ThalesConfig` (reserved for future per-run client overrides). |
| `llm` | `str` | `DEFAULT_DEEP_RESEARCH_LLM` | The ``"provider:model"`` string identifying the client to use. Defaults to Google, per spec ("Default client: Google"). |

Returns: `Callable[[str], Awaitable[AIMessage]]` — An async callable ``(prompt: str) -> AIMessage``.

## Function `build_web_agent`

Build a per-angle web-search research agent.

`build_web_agent(angle: ResearchAngle, config: ThalesConfig) -> WebSearchAgent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `angle` | `ResearchAngle` |  | The research angle this agent investigates. |
| `config` | `ThalesConfig` |  | The run's :class:`ThalesConfig`. |

Returns: `WebSearchAgent` — class:`WebSearchAgent` using Gemini's built-in search (``use_builtin_search=True``), contrastive search, and groundedness scoring — required for anti-hallucination provenance (spec G2/G3).

## Function `deep_research_to_findings`

Normalize a deep-research ``ask()`` response into ``Finding``s.

Deep Research is provider-native background research (Google) or an
enhanced system prompt (Anthropic/OpenAI) — it yields no
``ToolCall.result`` evidence, so claims are labeled
``"provider_grounding"`` (resolved in brainstorm), same as built-in
search.

`deep_research_to_findings(message: AIMessage, *, accessed_date: str, config: ThalesConfig) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `AIMessage` |  | The deep-research caller's response (see :func:`build_deep_research_caller`). |
| `accessed_date` | `str` |  | ISO date this source was retrieved. |
| `config` | `ThalesConfig` |  | The run's :class:`ThalesConfig` (paragraph cap). |

Returns: `list[Finding]` — A list with a single :class:`Finding`, or ``[]`` when the response carries no text.

## Function `extract_groundedness_report`

Extract the ``GroundednessReport`` dump from an ``AIMessage``, if present.

Per contract, the report lands at
``AIMessage.metadata["guardrails"]["groundedness"]`` (FLAG-only guardrail
output) — never at the top level of ``metadata``.

`extract_groundedness_report(message: AIMessage) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `AIMessage` |  | The agent/tool response to inspect. |

Returns: `Optional[dict[str, Any]]` — The report dict, or ``None`` when no groundedness scoring ran.

## Function `websearch_to_findings`

Normalize a ``WebSearchAgent.ask()`` response into ``Finding``s.

Gemini's built-in search yields no ``ToolCall.result`` evidence for the
deterministic groundedness scorer, so claims are labeled
``"provider_grounding"`` (resolved in brainstorm).

`websearch_to_findings(message: AIMessage, *, accessed_date: str, config: ThalesConfig) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `AIMessage` |  | The agent's response. |
| `accessed_date` | `str` |  | ISO date this source was retrieved. Never invented by this function — the caller supplies the run date. |
| `config` | `ThalesConfig` |  | The run's :class:`ThalesConfig` (paragraph cap). |

Returns: `list[Finding]` — A list with a single :class:`Finding`, or ``[]`` when the response carries no text.
