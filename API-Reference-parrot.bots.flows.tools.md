# parrot.bots.flows.tools

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/flows/tools.py)

Flow Tools — ResultRetrievalTool.

Moved from ``parrot.bots.flow.tools`` to the canonical ``flows/`` location.
Updated to import ``ExecutionMemory`` from the shared ``flows.core.storage``
rather than the old ``bots/flow/storage``.

The original ``bots/flow/tools.py`` is NOT modified — it remains for any
remaining consumers until they are migrated.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `ExecutionMemory`

Re-exported from [`parrot.bots.flows.core.storage.memory.ExecutionMemory`](API-Reference-parrot.bots.flows.core.storage.memory).

## Class `ResultRetrievalTool`

Retrieval Tool for flows (AgentCrew, AgentsFlow).

Allows agents to look up detailed execution results from the
``ExecutionMemory`` of a running flow.  Supports five actions:

- ``list_agents``: List all agents with available results.
- ``get_agent_result``: Retrieve the full result text for a specific agent.
- ``search_results``: Semantic search across stored results (requires
    FAISS to be configured on the ``ExecutionMemory``).
- ``search_research``: BM25 (+ optional embedding) search across the
    crew's execution wiki — runs, intermediate agent results, and raw
    tool-call results from ALL recorded runs (requires an execution
    wiki to be enabled on the crew).
- ``read_research_page``: Read one execution-wiki page in full by its
    ``concept_id`` (progressive disclosure after ``search_research``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `memory` | `ExecutionMemory` |  | The ``ExecutionMemory`` instance to query. |
| `*args` |  | `()` |  |
| `wiki_provider` | `Optional[Callable[[], Any]]` | `None` | Optional zero-arg callable returning the crew's ``ExecutionWikiRecorder`` (or ``None``). A callable — not the recorder itself — because the recorder is created lazily by the crew. |
| `**kwargs` |  | `{}` |  |

### Method `ResultRetrievalTool.get_schema`

Return the JSON schema for this tool's parameters.

`get_schema() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Dict describing the tool's name, description, and parameter schema.
