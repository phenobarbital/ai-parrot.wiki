# parrot.bots.factory.contracts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/bots/factory/contracts.py)

Pydantic contracts for the Agent Factory subsystem.

The factory orchestrates several specialist builder agents (RAG, tool-agent,
clone). Every specialist produces the same end-shape: a ``BotConfig`` ready to
be persisted as YAML and registered with the ``AgentRegistry``. The wrapper
types below carry orchestrator-level state (routing decisions, provisioning
side-effects, HITL outcomes) around that shared payload.

The ``AgentDefinition`` alias points at ``BotConfig`` deliberately — there is
exactly one source of truth for the registry schema and the factory consumes
it directly to avoid drift.

## Attribute `AgentDefinition`

## Alias `BotConfig`

Re-exported from [`parrot.registry.registry.BotConfig`](API-Reference-parrot.registry.registry).

## Class `BuilderOutput`

Specialist-to-orchestrator handoff payload.

Every builder returns this shape regardless of internal flow.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `builder` | `BuilderType` |  |  |
| `definition` | `AgentDefinition` |  |  |
| `provisioning` | `List[ProvisioningRecord]` |  |  |
| `notes` | `Optional[str]` | `None` | Free-form notes the builder wants surfaced at pre-finalize (e.g. assumptions, deferred work). |

## Class `BuilderType`

Specialist builders the orchestrator can delegate to.

## Class `FactoryRequest`

User-facing input to the orchestrator.

``description`` is the natural-language ask. ``clone_from`` short-circuits
the router toward the CloneBuilder. ``hints`` lets callers pin choices the
LLM would otherwise infer (useful for the HTTP handler when the caller
already knows the desired builder).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `description` | `str` |  |  |
| `clone_from` | `Optional[str]` | `None` | Name of an existing agent in the registry to clone from. |
| `hints` | `Dict[str, Any]` |  |  |

## Class `FactoryResult`

Terminal output of an orchestrator run.

``definition`` and ``yaml_path`` are populated only when ``status`` is
``SUCCESS``. ``cancelled_at`` records which HITL checkpoint the user
bailed at, so the handler/CLI can show a meaningful message.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `FactoryStatus` |  |  |
| `definition` | `Optional[AgentDefinition]` | `None` |  |
| `yaml_path` | `Optional[str]` | `None` |  |
| `provisioning` | `List[ProvisioningRecord]` |  |  |
| `cancelled_at` | `Optional[HITLCheckpoint]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |
| `router_decision` | `Optional[RouterDecision]` | `None` |  |

## Class `FactoryStatus`

Terminal states for a factory run.

## Class `HITLCheckpoint`

Named human-in-the-loop checkpoints in the factory flow.

## Class `ProvisioningRecord`

Side-effect produced by a builder while drafting the definition.

Builders may provision a vector store, register an OpenAPI toolkit, etc.
These records let the orchestrator report what was done and, if the user
cancels at pre-finalize, surface the items that may need cleanup.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['vector_store', 'openapi_toolkit', 'other']` |  |  |
| `name` | `str` |  |  |
| `details` | `Dict[str, Any]` |  |  |

## Class `RouterDecision`

First-stage output: which specialist the orchestrator wants to invoke.

The LLM emits this via structured output. The orchestrator then surfaces
it through ``HITLCheckpoint.PRE_DELEGATION`` for user confirmation before
paying for the specialist's tokens.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `builder` | `BuilderType` |  |  |
| `reasoning` | `str` |  | One-paragraph justification shown to the user at the pre-delegation checkpoint. |
| `detected_integrations` | `List[str]` |  | External services the router detected in the request (e.g. 'linkedin', 'jira'). The specialist uses this to decide whether to register an OpenAPI toolkit on the fly. |
