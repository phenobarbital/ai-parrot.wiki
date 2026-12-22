# parrot.bots.flows.agents.orchestrator

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/flows/agents/orchestrator.py)

Orchestrator agent for coordinating multiple specialized agents.

Moved from ``parrot.bots.orchestration.agent`` to
``parrot.bots.flows.agents.orchestrator`` (FEAT-143).

Import paths are recalculated for the new package depth
(``flows/agents/`` is two levels deep under ``bots/``).
All class signatures are preserved; no API changes.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `AgentContext`

Re-exported from [`parrot.tools.agent.AgentContext`](API-Reference-parrot.tools.agent).

## Alias `AgentTool`

Re-exported from [`parrot.tools.agent.AgentTool`](API-Reference-parrot.tools.agent).

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](API-Reference-parrot.bots.agent).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.basic.CompletionUsage`](API-Reference-parrot.models.basic).

## Alias `ConferenceResult`

Re-exported from [`parrot.models.conference.ConferenceResult`](API-Reference-parrot.models.conference).

## Alias `ConferenceRound`

Re-exported from [`parrot.models.conference.ConferenceRound`](API-Reference-parrot.models.conference).

## Alias `NodeResult`

Re-exported from [`parrot.bots.flows.core.result.NodeResult`](API-Reference-parrot.bots.flows.core.result).

## Class `OrchestratorAgent`

An orchestrator agent that can coordinate multiple specialized agents.

This agent decides which specialists to consult and synthesizes their
responses.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'OrchestratorAgent'` |  |
| `orchestration_prompt` | `str` | `None` |  |
| `agent_names` | `Optional[List[str]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent_tools` | `Dict[str, AgentTool]` |  |
| `specialist_agents` | `Dict[str, Union[BasicAgent, AbstractBot]]` |  |

### Method `OrchestratorAgent.configure`

Configure the OrchestratorAgent and register specialist agents.

`configure(app=None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` |  | `None` |  |

### Method `OrchestratorAgent.register_specialist_agents`

Hook method for registering specialist agents.

This method should be overridden by subclasses to create and add
specialist agents to the orchestrator.

`register_specialist_agents()`

### Method `OrchestratorAgent.add_agent`

Add a specialized agent to this orchestrator.

`add_agent(agent: Union[BasicAgent, AbstractBot], tool_name: str = None, description: str = None, use_conversation_method: bool = True, context_filter: Optional[Callable[[AgentContext], AgentContext]] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `Union[BasicAgent, AbstractBot]` |  | The specialized agent to add. |
| `tool_name` | `str` | `None` | Custom name for the tool (optional). |
| `description` | `str` | `None` | Description of what this agent handles. |
| `use_conversation_method` | `bool` | `True` | Whether to use conversation() or invoke(). |
| `context_filter` | `Optional[Callable[[AgentContext], AgentContext]]` | `None` | Optional function to filter context before passing to the agent. |

### Method `OrchestratorAgent.add_agent_by_name`

Resolve an agent by name from AgentRegistry and add it as a specialist.

`add_agent_by_name(agent_name: str, tool_name: str = None, description: str = None, **kwargs) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | The registered name of the agent in the AgentRegistry. |
| `tool_name` | `str` | `None` | Optional custom name for the tool exposed to the LLM. |
| `description` | `str` | `None` | Optional description of what this agent handles. |
| `**kwargs` |  | `{}` | Additional arguments forwarded to add_agent(). |

Raises:

- `ValueError` — If the agent is not found in the registry.

### Method `OrchestratorAgent.ask`

Ask with automatic pass-through or synthesis based on agent responses.

`ask(question: str, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `AIMessage`

### Method `OrchestratorAgent.remove_agent`

Remove a specialized agent from this orchestrator.

`remove_agent(agent_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |

### Method `OrchestratorAgent.list_agents`

List all registered specialist agents.

`list_agents() -> List[str]`

Returns: `List[str]`

### Method `OrchestratorAgent.get_orchestration_stats`

Get statistics about agent usage in orchestration.

`get_orchestration_stats() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `OrchestratorAgent.confer`

Run a deterministic multi-party conference over the specialists.

Unlike :meth:`ask` (the LLM-driven ReAct loop), ``confer`` broadcasts the
same question to every selected specialist, cross-pollinates their
answers anonymously, and lets each agent vote. The consensus is resolved
by confidence-weighted tally (no extra LLM synthesis). The loop iterates
until the winning agent stabilizes between consecutive rounds or
``max_rounds`` is reached.

`confer(question: str, agents: Optional[List[str]] = None, max_rounds: int = 3, until_convergence: bool = True, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | The shared question for the panel. |
| `agents` | `Optional[List[str]]` | `None` | Optional subset of specialist names; ``None`` = all. |
| `max_rounds` | `int` | `3` | Hard cap on the number of vote rounds (default 3). |
| `until_convergence` | `bool` | `True` | Stop early when the winner repeats (default True). |
| `**kwargs` |  | `{}` |  |

Returns: `AIMessage` — class:`AIMessage` whose ``content`` is the final answer and whose ``structured_output`` is a :class:`ConferenceResult` (``is_structured=True``). Each round is persisted to ``self._execution_memory``.

Raises:

- `ValueError` — If ``max_rounds`` < 1, or no specialist is available
to answer.

## Alias `PeerVote`

Re-exported from [`parrot.models.conference.PeerVote`](API-Reference-parrot.models.conference).

## Alias `agent_registry`

Re-exported from [`parrot.registry.agent_registry`](API-Reference-parrot.registry).

## Alias `merge_source_documents`

Re-exported from [`parrot.tools.sources.merge_source_documents`](API-Reference-parrot.tools.sources).
