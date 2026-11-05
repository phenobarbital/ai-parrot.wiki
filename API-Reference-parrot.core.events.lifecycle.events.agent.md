# parrot.core.events.lifecycle.events.agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/core/events/lifecycle/events/agent.py)

Agent lifecycle events.

FEAT-176 — Lifecycle Events System.

Covers: agent initialization, configuration, tool-manager readiness,
and status changes.

## Class `AgentConfiguredEvent`

Emitted at the end of AbstractBot.configure().

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` |  |
| `llm_provider` | `str` | `''` |  |
| `llm_model` | `str` | `''` |  |
| `has_vector_store` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` | Name of the configured agent. |
| `llm_provider` | `str` | `''` | String identifying the LLM provider (e.g., ``"anthropic"``). |
| `llm_model` | `str` | `''` | Model name/identifier used by the configured LLM. |
| `has_vector_store` | `bool` | `False` | True if a vector store is wired to the agent. |

## Class `AgentInitializedEvent`

Emitted at the end of AbstractBot.__init__.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` |  |
| `agent_class` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` | Name of the initialized agent. |
| `agent_class` | `str` | `''` | Fully-qualified class name of the concrete bot. |

## Class `AgentStatusChangedEvent`

Emitted when the agent's status property changes.

old_status / new_status hold the AgentStatus enum member name
(uppercase string, e.g., ``"IDLE"``, ``"WORKING"``, ``"COMPLETED"``,
``"FAILED"``).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` |  |
| `old_status` | `str` | `''` |  |
| `new_status` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` | Name of the agent whose status changed. |
| `old_status` | `str` | `''` | Previous status as uppercase enum name. |
| `new_status` | `str` | `''` | New status as uppercase enum name. |

## Class `ToolManagerReadyEvent`

Emitted after the ToolManager is fully populated.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` |  |
| `tool_count` | `int` | `0` |  |
| `tool_names` | `tuple` | `()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` | `''` | Name of the agent whose ToolManager is ready. |
| `tool_count` | `int` | `0` | Number of tools registered. |
| `tool_names` | `tuple` | `()` | Immutable tuple of registered tool names. |
