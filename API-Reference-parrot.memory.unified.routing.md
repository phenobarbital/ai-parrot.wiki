# parrot.memory.unified.routing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/memory/unified/routing.py)

CrossDomainRouter for multi-agent memory sharing.

Ports the cross-domain routing logic from AgentCoreMemory into a standalone
component for the UnifiedMemoryManager. Enables agents to discover other
agents whose expertise is semantically relevant to a given query and include
their memories (with a decay factor) in the results.

Agent expertise embeddings are computed on-the-fly from domain descriptions
and cached in-memory. Tenant boundaries are strictly enforced.

## Class `AgentExpertise`

Registry entry for an agent's domain expertise.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |
| `tenant_id` | `str` |  |  |
| `domain_description` | `str` |  |  |
| `embedding` | `list[float] \| None` | `None` |  |

## Class `CrossDomainRouter`

Routes memory queries to relevant agent namespaces for multi-agent sharing.

Maintains an in-memory registry of agent expertise descriptions. When
``find_relevant_agents()`` is called, it embeds each registered agent's
domain description (lazily, then cached) and computes cosine similarity
with the query embedding. Agents above the similarity threshold (excluding
the current agent and different tenants) are returned.

The ``cross_domain_decay`` factor is available to callers for weighting
cross-domain results lower than same-agent results.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `similarity_threshold` | `float` | `0.5` |  |
| `cross_domain_decay` | `float` | `0.6` |  |
| `max_relevant_agents` | `int` | `2` |  |

### Method `CrossDomainRouter.model_post_init`

Initialize the private registry after Pydantic model init.

`model_post_init(__context: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `__context` | `Any` |  |  |

### Method `CrossDomainRouter.register_agent_expertise`

Register or update an agent's domain expertise.

Invalidates any cached embedding for this agent if the description
has changed.

`register_agent_expertise(agent_id: str, tenant_id: str, domain_description: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | The agent's unique identifier. |
| `tenant_id` | `str` |  | The tenant this agent belongs to. |
| `domain_description` | `str` |  | Human-readable description of the agent's expertise. |

### Method `CrossDomainRouter.list_registered_agents`

Return list of registered agent IDs.

`list_registered_agents() -> list[str]`

Returns: `list[str]` — List of agent IDs in the registry.

### Method `CrossDomainRouter.find_relevant_agents`

Find agents whose expertise is semantically relevant to the query.

Computes cosine similarity between the query embedding and each
registered agent's domain embedding (computed lazily and cached).
Returns agents above ``similarity_threshold``, excluding the current
agent and agents from different tenants.

`find_relevant_agents(query_embedding: list[float], current_agent_id: str, embedding_provider: Any, tenant_id: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query_embedding` | `list[float]` |  | Pre-computed embedding vector for the query. |
| `current_agent_id` | `str` |  | The calling agent's ID (excluded from results). |
| `embedding_provider` | `Any` |  | An object with ``async def embed(text) -> list[float]``. Used to compute domain description embeddings on first access. |
| `tenant_id` | `str` |  | The calling agent's tenant (cross-tenant sharing is forbidden). |

Returns: `list[str]` — List of relevant agent IDs, sorted by descending similarity, up to ``max_relevant_agents``.

## Attribute `logger`
