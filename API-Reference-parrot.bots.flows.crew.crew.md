# parrot.bots.flows.crew.crew

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/flows/crew/crew.py)

AgentCrew — Parallel, Sequential, Flow, and Loop-Based Execution.

Moved from ``parrot.bots.orchestration.crew`` to ``parrot.bots.flows.crew``
(FEAT-143). All result models have been migrated:
  - ``CrewResult`` → ``FlowResult``
  - ``AgentExecutionInfo`` → ``NodeExecutionInfo``
  - ``build_agent_metadata`` → ``build_node_metadata``
  - ``AgentResult`` → ``NodeResult``

The original ``orchestration/crew.py`` is left in place for review.

TASK-980: ``AgentContext`` removed; sequential/loop/parallel modes now use
``FlowContext`` for execution state tracking.

Module-level constant ``_INTERNAL_SHARED_KEYS`` lists keys that are placed
in ``FlowContext.shared_data`` for framework bookkeeping and must NOT be
forwarded as kwargs to agent calls.

## Class `AgentCrew`

Enhanced AgentCrew supporting multiple execution modes.

This crew orchestrator provides multiple ways to execute agents:

1. SEQUENTIAL (run_sequential): Agents execute in a pipeline, where each
agent processes the output of the previous agent. This is useful for
multi-stage processing where each stage refines or transforms the data.

2. PARALLEL (run_parallel): Multiple agents execute simultaneously on
different tasks using asyncio.gather(). This is useful when you have
multiple independent analyses or tasks that can be performed concurrently.

3. FLOW (run_flow): Agents execute based on a dependency graph (DAG),
automatically parallelizing independent agents while respecting dependencies.
This is the most flexible mode, supporting complex workflows like:
- One agent → multiple agents (fan-out/parallel processing)
- Multiple agents → one agent (fan-in/synchronization)
- Complex multi-stage pipelines with parallel branches

4. LOOP (run_loop): Agents execute sequentially in repeated iterations,
reusing the previous iteration's output as the next iteration's input until
an LLM-evaluated stopping condition is satisfied or a safety limit is
reached.

Features:
- Shared tool manager across agents
- Comprehensive execution logging
- Result aggregation and context passing
- Error handling and recovery
- Optional LLM for result synthesis
- Rate limiting with semaphores
- Circular dependency detection

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'AgentCrew'` | Name of the crew |
| `agents` | `List[Union[BasicAgent, AbstractBot]]` | `None` | List of agents to add to the crew |
| `shared_tool_manager` | `ToolManager` | `None` | Optional shared tool manager for all agents |
| `max_parallel_tasks` | `int` | `10` | Maximum number of parallel tasks (for rate limiting) |
| `llm` | `Optional[Union[str, AbstractClient]]` | `None` |  |
| `auto_configure` | `bool` | `True` |  |
| `truncation_length` | `Optional[int]` | `None` |  |
| `truncate_context_summary` | `bool` | `True` |  |
| `embedding_model` | `Any` | `None` |  |
| `enable_analysis` | `bool` | `False` |  |
| `dimension` | `int` | `384` |  |
| `index_type` | `str` | `'Flat'` |  |
| `agent_execution_timeout` | `float` | `600.0` |  |
| `persist_results` | `bool` | `True` | Opt-out for ALL result persistence (crew + per-agent). |
| `result_storage` | `Union[str, 'ResultStorage', None]` | `None` | Backend name/instance for ``ResultStorage`` resolution. |
| `persist_agent_results` | `bool` | `True` | Granular opt-out for per-agent incremental persistence only (FEAT-306); has no effect when ``persist_results`` is already ``False``. |
| `enable_execution_wiki` | `bool` | `True` | Granular opt-out for the execution wiki — a per-crew WikiStore SQLite plane recording the run, every intermediate agent result, and every tool-call result as searchable pages (BM25 + optional embeddings). Active only when ``persist_results`` is also ``True``. |
| `execution_wiki_path` | `Union[str, 'Path', None]` | `None` | Storage directory for the execution wiki (holds ``wiki.db``). Defaults to ``{cwd}/.parrot/crew_wiki/<crew-slug>``. |
| `tenant` | `Optional[str]` | `None` | Tenant identifier for multi-tenant isolation (FEAT-307). Persisted on every saved execution (see ``_save_result()`` call sites in ``run_*``). Defaults to ``"global"`` when not provided — matching ``CrewDefinition.tenant``'s own default. ``from_definition()`` wires this automatically from the definition's ``tenant`` field. |
| `generate_infographic` | `bool` | `False` | Opt-in for the end-of-run multi-tab infographic (FEAT-308). |
| `result_agent_name` | `str` | `'result-agent'` | Registered ResultAgent that authors the infographic's executive-summary tab. |
| `infographic_theme` | `Optional[str]` | `None` | Optional design-system theme name for that infographic (e.g. ``"light"``, ``"dark"``, ``"corporate"``). ``None``/empty keeps the ResultAgent's default. |
| `google_api_key` | `Optional[str]` | `None` | Gemini API key for every Google client this crew builds by default (orchestration LLM, run_loop / executive-summary fallbacks). None -> provider default (GOOGLE_API_KEY). |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `default_truncation_length` | `int` |  |
| `agents` | `Dict[str, Union[BasicAgent, AbstractBot]]` |  |
| `tools` | `List[AbstractTool]` |  |
| `execution_log` | `List[Dict[str, Any]]` |  |
| `workflow_graph` | `Dict[str, CrewAgentNode]` |  |
| `initial_agent` | `Optional[str]` |  |
| `final_agents` | `Set[str]` |  |
| `use_tqdm` | `bool` |  |
| `last_crew_result` | `Optional[FlowResult]` |  |
| `generate_infographic` | `bool` |  |
| `result_agent_name` | `str` |  |
| `infographic_theme` | `Optional[str]` |  |
| `agent_statuses` | `Dict[str, Dict[str, Any]]` | Get the status of all agents. |
| `execution_wiki` | `Optional['ExecutionWikiRecorder']` | The crew's execution wiki recorder (``None`` when disabled). |

### Method `AgentCrew.get_agent_status`

Get the status of a specific agent.

`get_agent_status(agent_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `AgentCrew.build_execution_document`

Assemble the document for the LAST run from in-process state (LLM-free).

Deterministic, LLM-free reconstruction (FEAT-306) built from
``self.execution_memory`` + ``self.last_crew_result`` — no storage
round-trip required.

`build_execution_document() -> Optional['CrewExecutionDocument']`

Returns: `Optional['CrewExecutionDocument']` — The ``CrewExecutionDocument`` for the most recent run, or ``None`` when no run has completed yet.

### Method `AgentCrew.on_complete`

Register a callback to fire when crew execution completes.

Fires for status ``'completed'`` and ``'partial'``. Callbacks receive
``(crew_name, result)`` and may be sync or async.

Hooks fire in registration order. If a hook raises, the exception is
caught and logged — it does **not** prevent the result from returning.

`on_complete(callback: CrewHookCallback) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `CrewHookCallback` |  | Callable with signature ``(crew_name: str, result: FlowResult) -> None``. |

### Method `AgentCrew.on_error`

Register a callback to fire when crew execution has errors.

Fires for status ``'failed'`` and ``'partial'``. Callbacks receive
``(crew_name, result)`` and may be sync or async.

Hooks fire in registration order. If a hook raises, the exception is
caught and logged — it does **not** prevent the result from returning.

`on_error(callback: CrewHookCallback) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `CrewHookCallback` |  | Callable with signature ``(crew_name: str, result: FlowResult) -> None``. |

### Method `AgentCrew.from_definition`

Create an AgentCrew from a CrewDefinition.

`from_definition(crew_def: 'CrewDefinition', *, class_resolver: Callable[[str], Optional[type]], tool_resolver: Optional[Callable[[str], Optional[AbstractTool]]] = None, google_api_key: Optional[str] = None, **kwargs) -> 'AgentCrew'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew_def` | `'CrewDefinition'` |  | The crew definition to build from. |
| `class_resolver` | `Callable[[str], Optional[type]]` |  | Callable that maps agent class name str to the concrete class. When it returns ``None`` the agent falls back to ``BasicAgent``. |
| `tool_resolver` | `Optional[Callable[[str], Optional[AbstractTool]]]` | `None` | Optional callable that maps tool name str to an ``AbstractTool`` instance. When ``None`` shared tools are skipped. |
| `google_api_key` | `Optional[str]` | `None` | When set, every Google agent without its own credential receives it, and it is forwarded to ``AgentCrew.__init__``. ``None`` -> today's behaviour (``GOOGLE_API_KEY``). |
| `**kwargs` |  | `{}` | Extra kwargs forwarded to ``AgentCrew.__init__`` (e.g. ``llm``, ``auto_configure``). |

Returns: `'AgentCrew'` — A fully configured ``AgentCrew`` instance.

### Method `AgentCrew.add_agent`

Add an agent to the crew.

`add_agent(agent: Union[BasicAgent, AbstractBot], agent_id: str = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `Union[BasicAgent, AbstractBot]` |  |  |
| `agent_id` | `str` | `None` |  |

### Method `AgentCrew.add_tool_node`

Add a deterministic tool-execution node as a crew member.

The node calls ``tool`` directly with the declared ``args``/``kwargs``
(template placeholders ``{input}`` and ``{nodes.<name>.output}`` are
resolved from prior results at execution time) — no LLM tokens are
spent. The result is wrapped so it behaves like any agent execution
result throughout the crew flow.

Registered into BOTH ``self.agents`` (so sequential/parallel/loop
modes pick it up — ``_execute_agent`` dispatches on isinstance) and
``self.workflow_graph`` (flow mode: the ToolNode is its own graph
node). Agent-only machinery is skipped: shared-tool distribution,
AgentTool wrapping, LLM tool registration and event listeners.

`add_tool_node(tool: AbstractTool, node_id: str, *, args: Optional[List[Any]] = None, kwargs: Optional[Dict[str, Any]] = None, description: Optional[str] = None) -> ToolNode`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `AbstractTool` |  | The ``AbstractTool`` instance to execute. |
| `node_id` | `str` |  | Unique identifier for the node within the crew. |
| `args` | `Optional[List[Any]]` | `None` | Positional arguments passed through to the tool. |
| `kwargs` | `Optional[Dict[str, Any]]` | `None` | Keyword arguments passed through to the tool. |
| `description` | `Optional[str]` | `None` | Optional human-readable description. |

Returns: `ToolNode` — The created ``ToolNode``.

Raises:

- `ValueError` — If ``node_id`` already exists in the crew.

### Method `AgentCrew.remove_agent`

Remove an agent (or tool node) from the crew.

`remove_agent(agent_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |

Returns: `bool`

### Method `AgentCrew.add_shared_tool`

Add a tool shared across all agents.

`add_shared_tool(tool: AbstractTool, tool_name: str = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool` | `AbstractTool` |  |  |
| `tool_name` | `str` | `None` |  |

### Method `AgentCrew.get_agent_statuses`

Get current status of all agents.

`get_agent_statuses() -> List[dict]`

Returns: `List[dict]`

### Method `AgentCrew.get_agent_result`

Return the most recent ``NodeResult`` for *agent_id*, or ``None``.

Queries ``ExecutionMemory`` first (covers all execution modes that
store results there).  Falls back to scanning ``last_crew_result``
for the agent's ``NodeExecutionInfo`` when memory is not available.

`get_agent_result(agent_id: str) -> Optional[NodeResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | The agent's registered identifier. |

Returns: `Optional[NodeResult]` — A ``NodeResult`` if the agent ran in the last execution, or ``None`` if no result is found.

### Method `AgentCrew.task_flow`

Define a task flow from source agent(s) to target agent(s).

This method builds the workflow graph by defining dependencies between agents.
It supports flexible configurations for different workflow patterns:

- Single to multiple (fan-out): One agent's output goes to multiple agents
  for parallel processing
- Multiple to single (fan-in): Multiple agents' outputs are aggregated by
  a single agent
- Single to single: Simple sequential dependency

The workflow graph is used by run_flow() to determine execution order and
identify opportunities for parallel execution.

`task_flow(source_agent: Any, target_agents: Any)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_agent` | `Any` |  | The agent (or list of agents) that must complete first |
| `target_agents` | `Any` |  | The agent (or list of agents) that depend on source completion |

### Method `AgentCrew.run_sequential`

Execute agents in sequence (pipeline pattern).

In sequential execution, agents form a pipeline where each agent processes
the output of the previous agent. This is like an assembly line where each
station performs its specific task on the work-in-progress before passing
it to the next station.

This mode is useful when:
- Each agent refines or transforms the previous agent's output
- You have a clear multi-stage process (e.g., research → summarize → format)
- Later agents need the complete context of all previous work

`run_sequential(query: str, user_id: str = None, session_id: str = None, pass_full_context: bool = True, generate_summary: bool = True, synthesis_prompt: Optional[str] = None, agent_sequence: List[str] = None, max_tokens: int = 8192, temperature: float = 0.1, model: Optional[str] = None, **kwargs) -> FlowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The initial query/task to start the pipeline |
| `user_id` | `str` | `None` | User identifier for tracking and logging |
| `session_id` | `str` | `None` | Session identifier for conversation history |
| `pass_full_context` | `bool` | `True` | If True, each agent sees all previous results; if False, each agent only sees the immediately previous result |
| `generate_summary` | `bool` | `True` | Whether to generate a summary of all results |
| `synthesis_prompt` | `Optional[str]` | `None` | Optional prompt to synthesize all results with LLM |
| `agent_sequence` | `List[str]` | `None` | Ordered list of agent IDs to execute (None = all agents in order) |
| `max_tokens` | `int` | `8192` | Max tokens for synthesis (if synthesis_prompt provided) |
| `temperature` | `float` | `0.1` | Temperature for synthesis LLM |
| `model` | `Optional[str]` | `None` | LLM model to use for synthesis (if synthesis_prompt provided) |
| `**kwargs` |  | `{}` | Additional arguments passed to each agent |

Returns: `FlowResult` — Dictionary containing:
- final_result: The output from the last agent
- execution_log: Detailed log of each agent's execution
- agent_results: Dictionary mapping agent_id to its result
- success: Whether all agents executed successfully

### Method `AgentCrew.run_loop`

Execute agents iteratively until the stopping condition is met.

Loop execution reuses the final output from each iteration as the input
for the next iteration. After every iteration the crew uses the
configured LLM to decide if the provided condition has been satisfied.

`run_loop(initial_task: str, condition: str, max_iterations: int = 2, user_id: str = None, session_id: str = None, agent_sequence: Optional[List[str]] = None, pass_full_context: bool = True, generate_summary: bool = True, synthesis_prompt: Optional[str] = None, model: Optional[str] = None, max_tokens: int = 8192, temperature: float = 0.1, **kwargs) -> FlowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `initial_task` | `str` |  | The initial task/question that triggers the loop. |
| `condition` | `str` |  | Natural language description of the success criteria. |
| `max_iterations` | `int` | `2` | Safety limit on number of iterations to run. |
| `user_id` | `str` | `None` | Optional identifier propagated to agents and LLM. |
| `session_id` | `str` | `None` | Optional identifier propagated to agents and LLM. |
| `agent_sequence` | `Optional[List[str]]` | `None` | Ordered list of agent IDs for each iteration (defaults to all registered agents in insertion order). |
| `pass_full_context` | `bool` | `True` | If True, downstream agents receive summaries of previous outputs from the current iteration. |
| `generate_summary` | `bool` | `True` | If True, downstream agents receive summaries of previous outputs from the current iteration. |
| `synthesis_prompt` | `Optional[str]` | `None` | Optional prompt to synthesize final results. |
| `model` | `Optional[str]` | `None` | Optional model override forwarded to each agent call. |
| `max_tokens` | `int` | `8192` | Token limit when synthesizing or evaluating condition. |
| `temperature` | `float` | `0.1` | Temperature used for synthesis or condition evaluation. |
| `**kwargs` |  | `{}` | Additional parameters forwarded to agent executions. |

Returns: `FlowResult` — CrewResult describing the entire loop execution history.

Raises:

- `ValueError` — If no agents are registered or no LLM is configured to
evaluate the stopping condition.

### Method `AgentCrew.run_parallel`

Execute multiple agents in parallel using asyncio.gather().

In parallel execution, all agents run simultaneously on their respective tasks.
This is like having multiple independent workers each handling their own job,
all working at the same time without waiting for each other.

This mode is useful when:
- You have multiple independent analyses to perform
- Agents don't depend on each other's results
- You want to maximize throughput and minimize total execution time
- Each agent is working on a different aspect of the same problem

`run_parallel(tasks: List[Dict[str, Any]], all_results: Optional[bool] = True, user_id: str = None, session_id: str = None, generate_summary: bool = True, synthesis_prompt: Optional[str] = None, max_tokens: int = 8192, temperature: float = 0.1, **kwargs) -> FlowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tasks` | `List[Dict[str, Any]]` |  | List of task dictionaries, each containing: - 'agent_id': ID of the agent to execute - 'query': The query/task for that agent |
| `all_results` | `Optional[bool]` | `True` | Whether to return all results or just the final result |
| `user_id` | `str` | `None` | User identifier for tracking |
| `session_id` | `str` | `None` | Session identifier |
| `generate_summary` | `bool` | `True` | Whether to generate a summary of all results |
| `synthesis_prompt` | `Optional[str]` | `None` | Optional prompt to synthesize all results with LLM |
| `max_tokens` | `int` | `8192` | Max tokens for synthesis (if synthesis_prompt provided) |
| `temperature` | `float` | `0.1` | Temperature for synthesis LLM |
| `**kwargs` |  | `{}` | Additional arguments passed to all agents |

Returns: `FlowResult` — Standardized execution payload containing outputs, metadata, and execution logs.

### Method `AgentCrew.run_flow`

Execute the workflow using the defined task flows (DAG-based execution).

Flow-based execution is the most sophisticated mode. It executes agents based
on a Directed Acyclic Graph (DAG) of dependencies, automatically parallelizing
independent agents while respecting dependencies.

Think of this like a project management system where:
- Some tasks can start immediately (no dependencies)
- Some tasks must wait for specific other tasks to complete (dependencies)
- When multiple tasks can run, they execute in parallel (optimization)
- The workflow completes when all final tasks are done

This mode is useful when:
- You have complex workflows with both sequential and parallel elements
- Different agents depend on specific other agents' outputs
- You want automatic parallelization wherever possible
- Your workflow follows patterns like:
  * Writer → [Editor1, Editor2] → Final Reviewer
  * [Research1, Research2, Research3] → Synthesizer
  * Complex multi-stage pipelines with branching and merging

The workflow execution follows these steps:
1. Start with agents that have no dependencies (initial agents)
2. Execute ready agents in parallel when possible
3. Wait for dependencies before executing dependent agents
4. Continue until all final agents complete
5. Handle errors and detect stuck workflows

`run_flow(initial_task: str, max_iterations: int = 100, generate_summary: bool = True, synthesis_prompt: Optional[str] = None, user_id: str = None, session_id: str = None, max_tokens: int = 8192, temperature: float = 0.1, on_agent_complete: Optional[Callable] = None, **kwargs) -> FlowResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `initial_task` | `str` |  | The initial task/prompt to start the workflow |
| `max_iterations` | `int` | `100` | Maximum number of execution rounds (safety limit to prevent infinite loops) |
| `generate_summary` | `bool` | `True` | If True, downstream agents receive summaries of previous outputs from the current iteration. |
| `synthesis_prompt` | `Optional[str]` | `None` | Optional prompt to synthesize all results with LLM |
| `user_id` | `str` | `None` | User identifier (used for synthesis) |
| `session_id` | `str` | `None` | Session identifier (used for synthesis) |
| `max_tokens` | `int` | `8192` | Max tokens for synthesis |
| `temperature` | `float` | `0.1` | Temperature for synthesis LLM |
| `on_agent_complete` | `Optional[Callable]` | `None` | Optional callback function called when an agent completes. Signature: async def callback(agent_name: str, result: Any, context: FlowContext) |
| `**kwargs` |  | `{}` | Additional keyword arguments to pass to the LLM. |

Returns: `FlowResult` — Standardized execution payload containing outputs, metadata, and execution logs.

Raises:

- `ValueError` — If no initial agent is found (no workflow defined)
- `RuntimeError` — If workflow gets stuck or exceeds max_iterations

### Method `AgentCrew.visualize_workflow`

Generate a text representation of the workflow graph.

This is useful for debugging and understanding the structure of your
workflow before executing it. It shows each agent, what it depends on,
and what depends on it.

Could be extended to use graphviz for visual diagrams.

`visualize_workflow() -> str`

Returns: `str`

### Method `AgentCrew.validate_workflow`

Validate the workflow for common issues.

This method checks for:
- Circular dependencies (agent A depends on B, B depends on A)
- Disconnected agents (agents not reachable from initial agents)

It's recommended to call this before executing run_flow() to catch
configuration errors early.

`validate_workflow() -> bool`

Returns: `bool` — True if workflow is valid

Raises:

- `ValueError` — If circular dependency is detected

### Method `AgentCrew.get_execution_summary`

Get a summary of the last execution.

This provides high-level metrics about the execution, useful for
monitoring and optimization.

`get_execution_summary() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `AgentCrew.run`

Execute all agents in parallel with a task, then synthesize results with LLM.

This is a simplified interface for the common pattern:
1. Multiple agents research/gather information in parallel
2. LLM synthesizes all findings into a coherent response

`run(task: Union[str, Dict[str, str]], synthesis_prompt: Optional[str] = None, user_id: str = None, session_id: str = None, max_tokens: int = 8192, temperature: float = 0.1, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `Union[str, Dict[str, str]]` |  | The task/prompt for agents. Can be: - str: Same prompt for all agents - dict: Custom prompt per agent {agent_id: prompt} |
| `synthesis_prompt` | `Optional[str]` | `None` | Prompt for LLM to synthesize results.             If None, uses default synthesis prompt.             Aliases: conclusion, summary_prompt, final_prompt |
| `user_id` | `str` | `None` | User identifier |
| `session_id` | `str` | `None` | Session identifier |
| `max_tokens` | `int` | `8192` | Max tokens for synthesis LLM |
| `temperature` | `float` | `0.1` | Temperature for synthesis LLM |
| `**kwargs` |  | `{}` | Additional arguments passed to LLM |

Returns: `AIMessage` — Synthesized response from the LLM

Raises:

- `ValueError` — If no LLM is configured for synthesis

### Method `AgentCrew.clear_memory`

Limpia execution memory y FAISS

`clear_memory(keep_summary=False)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `keep_summary` |  | `False` |  |

### Method `AgentCrew.get_memory_snapshot`

Retorna estado completo del memory para inspección

`get_memory_snapshot() -> Dict`

Returns: `Dict`

### Method `AgentCrew.search_execution`

Search the execution wiki — runs, intermediate agent results, and
tool-call results across ALL recorded runs of this crew.

Combines FTS5/BM25 lexical search with an embedding-cosine leg when
the crew was built with an ``embedding_model``.

`search_execution(query: str, top_k: int = 10, category: Optional[str] = None, execution_id: Optional[str] = None) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Natural-language query. |
| `top_k` | `int` | `10` | Maximum merged results. |
| `category` | `Optional[str]` | `None` | Optional filter — ``"crew_run"``, ``"agent_result"``, or ``"tool_result"``. |
| `execution_id` | `Optional[str]` | `None` | Optional filter to a single run. |

Returns: `List[Dict[str, Any]]` — Result dicts (``concept_id``, ``title``, ``category``, ``summary``, ``score`` in [0, 1], ...), best first. Empty list when the execution wiki is disabled.

### Method `AgentCrew.ask`

Interactive execution query against the crew's execution memory.

This method allows users to ask questions about the results of previous
agent executions. It combines semantic search over the execution memory
with textual search in the last CrewResult to build a context for the LLM.
The LLM then generates a response based on this context.

`ask(question: str, *, user_id: Optional[str] = None, session_id: Optional[str] = None, top_k: int = 5, score_threshold: float = 0.7, enable_agent_reexecution: bool = True, max_tokens: Optional[int] = None, temperature: Optional[float] = None, **llm_kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | User question about the results |
| `user_id` | `Optional[str]` | `None` | User identification (optional) |
| `session_id` | `Optional[str]` | `None` | Session identifier (optional) |
| `top_k` | `int` | `5` | number of top semantic results to retrieve |
| `score_threshold` | `float` | `0.7` | Score for semantic results |
| `enable_agent_reexecution` | `bool` | `True` | Allow re-executing agents via tools |
| `max_tokens` | `Optional[int]` | `None` | Maximum tokens for LLM response |
| `temperature` | `Optional[float]` | `None` | LLM Temperature |
| `**llm_kwargs` |  | `{}` | Additional arguments for LLM |

Returns: `AIMessage` — response of LLM.

Raises:

- `ValueError` — Error if LLM is not configured or not results.

### Method `AgentCrew.summary`

Genera reporte completo o executive summary de todos los resultados.

Dos modos de operación:

1. **full_report** (sin LLM):
- Itera en orden por execution_memory.execution_order
- Concatena todos los resultados formateados
- Retorna documento completo markdown
- Rápido, no requiere LLM

2. **executive_summary** (con LLM iterativo):
- Divide resultados en chunks (respetando max_tokens)
- LLM procesa cada chunk → genera mini-summary
- Combina mini-summaries → executive summary final
- Garantiza completitud sin truncamiento
- Usa progress feedback (tqdm si disponible)

Características:
- Respeta execution_order estrictamente
- Omite agentes con errores
- No incluye metadata por default (simplificado)
- Retorna markdown estructurado

`summary(mode: Literal['full_report', 'executive_summary'] = 'executive_summary', summary_prompt: Optional[str] = None, max_tokens_per_chunk: int = 4000, user_id: Optional[str] = None, session_id: Optional[str] = None, **llm_kwargs) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `Literal['full_report', 'executive_summary']` | `'executive_summary'` | Tipo de reporte ('full_report' o 'executive_summary') |
| `summary_prompt` | `Optional[str]` | `None` | Prompt personalizado para executive summary         (usa default si None) |
| `max_tokens_per_chunk` | `int` | `4000` | Tokens máximos por chunk para executive_summary |
| `user_id` | `Optional[str]` | `None` | User identifier |
| `session_id` | `Optional[str]` | `None` | Session identifier |
| `**llm_kwargs` |  | `{}` | Argumentos adicionales para LLM |

Returns: `str` — String markdown con el reporte completo

Raises:

- `ValueError` — Si mode='executive_summary' pero no hay LLM configurado
- `ValueError` — Si no hay resultados en execution_memory

## Attribute `AgentNode`

## Alias `AgentRef`

Re-exported from [`parrot.bots.flows.core.types.AgentRef`](API-Reference-parrot.bots.flows.core.types).

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](API-Reference-parrot.bots.flows.core.types).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.flows.core.types.PromptBuilder`](API-Reference-parrot.bots.flows.core.types).
