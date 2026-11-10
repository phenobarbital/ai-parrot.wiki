# parrot.flows.dev_loop.factories

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/factories.py)

Node factories that bind live dependencies into the declarative dev-loop.

:func:`build_dev_loop_node_factories` returns the ``{node_type: factory}`` map
consumed by ``AgentsFlow.from_definition(..., node_factories=...)`` (FEAT-250
TASK-001). Each factory closes over the live dependencies (dispatcher,
toolkits, redis url, repo specs) that a plain ``NodeDefinition.config`` dict
cannot carry, constructs the node with ``node_id == node_def.id``, and stamps
the ``dependencies``/``successors`` the materializer derived from the edges.

Importing this module also triggers ``@register_node`` registration of every
``dev_loop.*`` node type (the node classes are imported here).

## Function `build_dev_loop_node_factories`

Return the ``{dev_loop.* type: factory}`` map binding live deps.

`build_dev_loop_node_factories(*, dispatcher: Any, jira_toolkit: Any, redis_url: str, development_dispatcher: Optional[Any] = None, development_profile: Optional[Any] = None, development_pool_config: Optional[Any] = None, development_dispatcher_builder: Optional[Any] = None, development_pool_max: int = 4, git_toolkit: Optional[Any] = None, log_toolkits: Optional[Dict[str, Any]] = None, log_fetch_mode: Optional[str] = None, repos: Optional[List[RepoSpec]] = None, codereview_dispatcher: Optional[Any] = None, require_deployment_approval: bool = False, wiki_toolkit: Optional[Any] = None, wiki_search: Optional[Any] = None, graph_memory: Optional[Any] = None, require_plan_approval: bool = False, skip_qa: bool = False, research_coordinator: Optional[ComplementaryResearchCoordinator] = None, research_mcp_servers: Optional[Dict[str, Any]] = None, research_mcp_tools: Optional[List[str]] = None) -> Dict[str, NodeFactory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatcher` | `Any` |  | Shared dispatcher for Research/QA and the default Development path. |
| `jira_toolkit` | `Any` |  | Service-account JiraToolkit. |
| `redis_url` | `str` |  | Redis URL for the intake nodes' event streams. |
| `development_dispatcher` | `Optional[Any]` | `None` | Optional dispatcher used only by ``DevelopmentNode``. Defaults to ``dispatcher``. |
| `development_profile` | `Optional[Any]` | `None` | Optional dispatch profile passed only to ``DevelopmentNode``. |
| `development_pool_config` | `Optional[Any]` | `None` | Optional :class:`DevAgentPoolConfig` (FEAT-323) passed to ``DevelopmentNode``. A ``WorkBrief.dev_agents`` found in shared state at run time always takes priority over this. ``None`` (default) preserves the single-agent behaviour exactly. |
| `development_dispatcher_builder` | `Optional[Any]` | `None` | Optional ``(DevAgentSpec) -> (dispatcher, profile)`` callable (FEAT-323, see ``agent_builder.build_dispatcher``) used to materialize pool workers and the conflict resolver's claude-code fallback. |
| `development_pool_max` | `int` | `4` | Hard cap on total pool workers (FEAT-323, ``DEV_LOOP_DEV_POOL_MAX``). Defaults to ``4``. |
| `git_toolkit` | `Optional[Any]` | `None` | Optional ``GitToolkit`` for repo provisioning (FEAT-250). |
| `log_toolkits` | `Optional[Dict[str, Any]]` | `None` | Optional ``{source_kind: toolkit}`` map for ResearchNode. |
| `log_fetch_mode` | `Optional[str]` | `None` | Remote-log-fetch policy forwarded to ``ResearchNode`` — ``"auto"`` / ``"always"`` / ``"never"``. ``None`` (default) resolves ``DEV_LOOP_LOG_FETCH_MODE`` (itself defaulting to ``"auto"``: CloudWatch/Elasticsearch are queried for ``kind == "bug"`` runs only). |
| `repos` | `Optional[List[RepoSpec]]` | `None` | Optional ``RepoSpec`` list cloned/pulled before Development. |
| `codereview_dispatcher` | `Optional[Any]` | `None` | Optional ``AbstractCodeReviewDispatcher`` (FEAT-270) used by ``QANode`` for the code-review gate. Defaults to ``None``, in which case ``QANode`` auto-wraps ``dispatcher`` in a ``ClaudeCodeReviewDispatcher`` (backward compat). |
| `require_deployment_approval` | `bool` | `False` | FEAT-322 — forwarded to ``DeploymentHandoffNode``. Defaults to ``False`` (today's behavior, unchanged); set ``True`` to require a ``deployment_approval`` HITL gate (resolved via the REST command layer, TASK-1855) before the Jira "Ready to Deploy" transition. This was previously reachable only by reaching into an already-constructed node from a test — code review flagged it as dead-end wiring with no real activation path. |
| `wiki_toolkit` | `Optional[Any]` | `None` | FEAT-378 — optional pre-wired ``LLMWikiToolkit`` used by ``FeatureHandoffNode``'s docs-page ingest (feature-mode only; ``None`` degrades that ingest step with a warning). |
| `wiki_search` | `Optional[Any]` | `None` |  |
| `graph_memory` | `Optional[Any]` | `None` | FEAT-377 TASK-1915 — an optional ``DevLoopGraphMemory`` (built via ``DevLoopGraphMemory. from_config()``) forwarded to ``ResearchNode``, ``QANode``, ``DevLoopCloseNode`` and ``FailureHandlerNode``. ``None`` (default) makes every graph-memory seam in those nodes a strict no-op — byte-identical to pre-TASK-1914 behavior. |
| `require_plan_approval` | `bool` | `False` | FEAT-377 TASK-1916 (G5) — forwarded to ``DevelopmentNode``. Defaults to ``False`` (today's behavior, unchanged); set ``True`` to require a ``plan_approval`` HITL gate (opened by ``DevelopmentNode`` on its first entry — the earliest point after ``ResearchNode`` where a node can block the engine's dispatch of the next step, mirroring ``require_deployment_approval``'s node-side shape) before the agent fleet dispatches. Only takes effect when the run also has a ``SessionHost``. |
| `skip_qa` | `bool` | `False` | When ``True``, ``QANode`` returns a synthetic passing ``QAReport`` without running deterministic checks or code review. Useful for trivial fixes where QA overhead exceeds the research + development cycle. Defaults to ``False``. |
| `research_coordinator` | `Optional[ComplementaryResearchCoordinator]` | `None` | Optional :class:`ComplementaryResearchCoordinator` (FEAT-482) injected into ``ResearchNode``. ``None`` (default) builds a fresh one — itself an inert no-op until ``DEV_FLOW_RESEARCH_PARTNER`` is configured, so omitting this kwarg preserves the pure-addition guarantee. Mirrors ``dev_flow.factories.build_dev_flow_node_factories``'s equivalent kwarg for ``IdeationNode`` (D1: one shared mechanism serves both seats). |
| `research_mcp_servers` | `Optional[Dict[str, Any]]` | `None` | Optional explicit MCP server configs forwarded to ``ResearchNode`` (wikitoolkit graph search, FEAT-485 ``parrot mcp-local`` toolkit servers, ...). ``None`` (default) keeps the research dispatch profile byte-identical. |
| `research_mcp_tools` | `Optional[List[str]]` | `None` | Optional explicit ``mcp__...`` allow rules for those servers; ``None`` derives server-level ``mcp__<name>`` rules. See :class:`ResearchNode`. |

Returns: `Dict[str, NodeFactory]` — A mapping suitable for ``node_factories=`` on ``AgentsFlow.from_definition``.
