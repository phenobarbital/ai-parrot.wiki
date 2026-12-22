# parrot.memory.agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/memory/agent.py)

Simple in-memory storage for agent question/answer pairs keyed by turn_id.

## Attribute `AgentMemory`

## Class `AnswerMemory`

Store and retrieve question/answer interactions by turn identifier.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |

### Method `AnswerMemory.store_interaction`

Persist a question/answer pair under the provided turn identifier.

`store_interaction(turn_id: str, question: str, answer: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `str` |  |  |
| `question` | `str` |  |  |
| `answer` | `Any` |  |  |

### Method `AnswerMemory.get`

Retrieve a stored interaction by turn identifier.

`get(turn_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn_id` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`
