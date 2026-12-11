# parrot.models.crew_definition

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/models/crew_definition.py)

Core crew definition models.

Defines the data structures used to describe an AgentCrew: execution modes,
agent definitions, flow relations, and complete crew definitions.

These models are intentionally placed in ``parrot/models/`` (not in the HTTP
handler layer) so they can be imported from any part of the framework —
including ``parrot/bots/`` — without creating circular dependencies.

## Class `AgentDefinition`

Definition of an agent in a crew.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | Unique identifier for the agent within this crew. |
| `agent_class` | `str` | `'BaseAgent'` | Agent class name used to resolve the concrete class (e.g. "BaseAgent", "Chatbot", "WebSearchAgent"). |
| `name` | `Optional[str]` | `None` | Human-readable display name for the agent. Falls back to ``agent_id`` when not provided. |
| `config` | `Dict[str, Any]` |  | Arbitrary agent configuration forwarded as ``**kwargs`` to the agent constructor (e.g. ``llm``, ``model``, ``temperature``, provider-specific options). |
| `tools` | `List[str]` |  | List of tool names that this agent has access to. |
| `system_prompt` | `Optional[str]` | `None` | Optional system prompt to set on the agent after construction. |

## Class `CrewDefinition`

Complete definition of an AgentCrew.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `crew_id` | `str` |  | Unique identifier for this crew definition (auto-generated). |
| `tenant` | `str` | `'global'` | Tenant identifier for crew isolation in multi-tenant deployments. |
| `name` | `str` |  | Display name of the crew. |
| `description` | `Optional[str]` | `None` | Optional human-readable description of the crew's purpose. |
| `execution_mode` | `ExecutionMode` | `ExecutionMode.SEQUENTIAL` | How the crew should execute its agents. |
| `agents` | `List[AgentDefinition]` |  | Ordered list of agent definitions. |
| `tool_nodes` | `List[ToolNodeDefinition]` |  | Deterministic tool-execution nodes (no LLM) that participate in the crew alongside agents. |
| `flow_relations` | `List[FlowRelation]` |  | Directed dependency edges used when ``execution_mode`` is ``FLOW``. Ignored for other modes. |
| `shared_tools` | `List[str]` |  | Tool names that are shared across all agents. |
| `max_parallel_tasks` | `int` | `10` | Semaphore limit for concurrent agent executions. |
| `generate_infographic` | `bool` | `False` | Opt-in flag (FEAT-308) that, when ``True``, has the crew build an end-of-run multi-tab infographic artifact and attach it to ``FlowResult.infographic``. Wired through to ``AgentCrew`` by ``from_definition``. |
| `result_agent_name` | `str` | `'result-agent'` | Registered name of the ResultAgent used to author the infographic's executive-summary tab. Only relevant when ``generate_infographic`` is ``True``. |
| `infographic_theme` | `Optional[str]` | `None` | Optional design-system theme name (as listed by the infographic themes API, e.g. ``"light"``, ``"dark"``, ``"corporate"``) applied to the end-of-run infographic. ``None`` (or an empty string, which the crew builder UI sends when no theme is picked) leaves the renderer's default in place. |
| `enable_execution_wiki` | `bool` | `True` | Opt-out for the searchable per-crew execution wiki (runs + intermediate results + tool-call results). Wired through to ``AgentCrew`` by ``from_definition``. |
| `execution_wiki_path` | `Optional[str]` | `None` | Optional storage directory for the execution wiki's ``wiki.db``. |
| `metadata` | `Dict[str, Any]` |  | Arbitrary extra data attached to the definition. |
| `created_at` | `datetime` |  | Timestamp when this definition was created. |
| `updated_at` | `datetime` |  | Timestamp of the most recent update. |

### Method `CrewDefinition.member_names`

Return the names ``flow_relations`` may reference.

``AgentCrew.from_definition`` keys ``crew.agents`` by
``AgentDefinition.name or agent_id`` for agents, and by ``node_id``
for tool nodes. Relations are resolved against that same mapping, so
this is the authoritative set of referenceable members.

`member_names() -> List[str]`

Returns: `List[str]` — Every effective member name, in declaration order.

### Method `CrewDefinition.member_aliases`

Map every accepted member reference to its effective display name.

``AgentCrew.from_definition`` keys ``crew.agents`` by ``name or
agent_id``, but an agent that sets both is perfectly legitimately
referred to by its ``agent_id`` — and definitions written that way
have been stored for a long time. Rather than reject them (which
makes historical rows unloadable) or accept them blindly (which
re-opens the silent edge-drop this validator exists to close), the
alias is normalised to the canonical name before the crew is built.

Canonical display names always win: if one agent's ``agent_id``
happens to equal another agent's ``name``, the reference resolves to
the agent that owns the ``name``.

`member_aliases() -> Dict[str, str]`

Returns: `Dict[str, str]` — ``{reference: canonical_display_name}`` for every accepted form.

### Method `CrewDefinition.validate_flow_relations`

Reject relations that reference an unknown crew member.

``AgentCrew._resolve_agents_by_ids`` skips ids it cannot find, and
``from_definition`` only calls ``task_flow`` when *both* sides
resolve — so a typo did not fail, it silently deleted an edge and
produced a crew that quietly skipped a step. Checking here makes the
typo loud while it is still cheap to fix.

Note the naming trap this closes: ``crew.agents`` is keyed by the
**effective display name** (``name`` when set, otherwise
``agent_id``). A relation written against ``agent_id`` on an agent
that also has a ``name`` used to resolve to nothing and lose the
edge; it is now accepted and rewritten to the canonical name, so the
edge is actually wired instead of silently disappearing. Only genuine
typos — references matching neither form — still raise.

`validate_flow_relations() -> 'CrewDefinition'`

Returns: `'CrewDefinition'` — ``self``, with every relation reference normalised to its canonical display name.

Raises:

- `ValueError` — If any relation names a non-member.

### Method `CrewDefinition.validate_acyclic`

Reject cyclic ``flow_relations`` via Kahn's algorithm.

Mirrors ``FlowDefinition._validate_acyclic``. A crew has no
conditional edges, so — unlike a flow — there is no ``on_condition``
exemption: every cycle here is a deadlock, since ``run_flow`` waits
for dependencies that can never complete.

Runs after ``validate_flow_relations`` (Pydantic executes ``after``
validators in declaration order) so dangling references surface
first; cycle detection assumes referential integrity.

`validate_acyclic() -> 'CrewDefinition'`

Returns: `'CrewDefinition'` — ``self`` unchanged.

Raises:

- `ValueError` — If the relation graph contains a cycle.

## Class `ExecutionMode`

Execution modes for AgentCrew.

## Class `FlowRelation`

Defines a dependency relationship between agents in flow mode.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Union[str, List[str]]` |  | The display name (or list of names) of the agent(s) that must complete first.  Must match ``AgentDefinition.name`` when set, or ``AgentDefinition.agent_id`` when ``name`` is ``None``. |
| `target` | `Union[str, List[str]]` |  | The display name (or list of names) of the agent(s) that depend on ``source`` completion before they can execute.  Same naming convention as ``source``. |

## Class `ToolNodeDefinition`

Definition of a deterministic tool-execution node in a crew.

A tool node is NOT an LLM agent: it invokes the referenced tool
directly with the declared ``args``/``kwargs`` (pass-through) and wraps
the result as an agent-execution result, so it participates in every
crew execution mode without spending LLM tokens.

String values inside ``args``/``kwargs`` may contain template
placeholders resolved deterministically at execution time:

- ``{input}`` — the node's input (previous output / initial task).
- ``{nodes.<node_name>.output}`` — a previously completed node's output.

Avoid dots in ``node_id``: they are ambiguous inside the
``{nodes.<node_name>.output}`` placeholder syntax.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | Unique identifier for the tool node within this crew. |
| `tool` | `str` |  | Tool name/slug resolved via the tool resolver. |
| `name` | `Optional[str]` | `None` | Human-readable display name (defaults to ``node_id``). |
| `description` | `Optional[str]` | `None` | Optional description of the node's purpose. |
| `args` | `List[Any]` |  | Positional arguments passed through to the tool. |
| `kwargs` | `Dict[str, Any]` |  | Keyword arguments passed through to the tool. |

### Method `ToolNodeDefinition.validate_node_id`

Reject a ``node_id`` containing a dot.

``{nodes.<node_name>.output}`` is parsed by splitting on dots, so a
dotted id makes the placeholder ambiguous. This was documented as
"avoid" but never enforced, which meant the ambiguity only surfaced
as a silently unresolved template at execution time.

`validate_node_id(value: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str` |  | The declared node id. |

Returns: `str` — ``value`` unchanged.

Raises:

- `ValueError` — If ``value`` contains a dot or is blank.
