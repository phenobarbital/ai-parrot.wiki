# parrot.memory.agent_memory.toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/memory/agent_memory/toolkit.py)

Explicitly configured core memory toolkit with lazy resource ownership.

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `AgentMemoryConfig`

Re-exported from [`parrot.memory.agent_memory.models.AgentMemoryConfig`](API-Reference-parrot.memory.agent_memory.models).

## Class `AgentMemoryToolkit`

Expose scoped memory operations over the same stores as agents.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `dict[str, Any]` |  | Explicit agent-memory configuration from trusted YAML. |
| `namespace` | `dict[str, Any]` |  | Trusted tenant and agent scope from trusted YAML. |
| `**kwargs` | `Any` | `{}` | Common toolkit configuration. |

### Method `AgentMemoryToolkit.memory_status`

Report enabled capabilities, durable pending reviews and degraded state.

`memory_status() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `AgentMemoryToolkit.memory_recall`

Recall episodic and explicitly enabled user memory in the configured scope.

`memory_recall(query: str, limit: int = 5) -> dict[str, list[dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Literal query text. |
| `limit` | `int` | `5` | Maximum results returned by each enabled memory plane. |

Returns: `dict[str, list[dict[str, Any]]]` — Serialized, source-separated results for the trusted namespace.

### Method `AgentMemoryToolkit.memory_cite`

Cite delivered episodic references without assigning a review grade.

`memory_cite(memory_ids: list[str], exposure_id: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `memory_ids` | `list[str]` |  | Delivered episode identifiers. |
| `exposure_id` | `str` |  | Runtime-minted final-delivery exposure identifier. |

Returns: `dict[str, Any]` — The validated structured citation.

### Method `AgentMemoryToolkit.memory_review`

Apply trusted outcome evidence to previously cited episodic references.

`memory_review(memory_ids: list[str], signal: dict[str, Any], exposure_id: str) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `memory_ids` | `list[str]` |  | Episode identifiers already cited for the exposure. |
| `signal` | `dict[str, Any]` |  | A validated trusted-evidence signal; caller-supplied grades are forbidden. |
| `exposure_id` | `str` |  | Runtime-minted final-delivery exposure identifier. |

Returns: `list[dict[str, Any]]` — Durable review receipts, including explicit ignored or unavailable states.

### Method `AgentMemoryToolkit.memory_forget`

Forget one user fact through the authorized scoped suppression service.

The fact's source episodes that belong to this user are marked ``forgotten``: the agent's brain
never consolidates them again and removes the pages it already derived from them.

`memory_forget(command: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `dict[str, Any]` |  | Revision-checked forget command. Scope is never accepted from this payload. |

Returns: `dict[str, Any]` — The durable user-memory receipt.

### Method `AgentMemoryToolkit.memory_sync`

Report the durable replay state without reapplying committed reviews.

`memory_sync() -> dict[str, Any]`

Returns: `dict[str, Any]` — A synchronization receipt. The selected transactional backend has no uncommitted replay queue, so committed reviews are never applied twice.

### Method `AgentMemoryToolkit.memory_import_feedback`

Import shared coder feedback idempotently from the main checkout ledger.

`memory_import_feedback() -> dict[str, int]`

Returns: `dict[str, int]` — Counts of imported, skipped and newly retracted feedback records.

## Alias `MemoryNamespace`

Re-exported from [`parrot.memory.episodic.models.MemoryNamespace`](API-Reference-parrot.memory.episodic.models).

## Alias `MemoryRequestScope`

Re-exported from [`parrot.memory.agent_memory.models.MemoryRequestScope`](API-Reference-parrot.memory.agent_memory.models).

## Alias `ReviewSignal`

Re-exported from [`parrot.memory.dynamics.models.ReviewSignal`](API-Reference-parrot.memory.dynamics.models).

## Alias `UserKnowledgeCommand`

Re-exported from [`parrot.memory.user.models.UserKnowledgeCommand`](API-Reference-parrot.memory.user.models).

## Alias `create_memory_manager`

Re-exported from [`parrot.memory.agent_memory.factory.create_memory_manager`](API-Reference-parrot.memory.agent_memory.factory).

## Alias `find_shared_root`

Re-exported from [`parrot.knowledge.wiki.project.find_shared_root`](API-Reference-parrot.knowledge.wiki.project).

## Alias `import_feedback`

Re-exported from [`parrot.memory.dynamics.feedback.import_feedback`](API-Reference-parrot.memory.dynamics.feedback).
