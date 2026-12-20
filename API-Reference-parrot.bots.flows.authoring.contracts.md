# parrot.bots.flows.authoring.contracts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/flows/authoring/contracts.py)

Request/result contracts for the workflow-authoring subsystem.

Shapes mirror ``parrot.bots.factory.contracts`` (the agent factory): a
request carrying the natural-language ask, progress the caller can poll, and
a result that is honest about partial success. The difference is scope — the
factory produces one ``BotConfig``; this produces a whole workflow.

## Class `AuthoringProgress`

A progress tick, written to the job record as the run advances.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `stage` | `AuthoringStage` |  |  |
| `nodes_total` | `int` | `0` |  |
| `nodes_done` | `int` | `0` |  |
| `message` | `str` | `''` |  |

## Class `AuthoringStage`

Where a run is in the pipeline. Surfaced through job metadata.

## Class `AuthoringStatus`

Terminal states.

``DEGRADED`` is the important one: a workflow that dropped a node it
could not author, or substituted a capability it does not have, is not a
success and must not be reported as one — but it is still worth handing
back, with the gaps named.

## Class `CapabilityGap`

Something the request needed and the platform does not have.

The alternative to reporting these is letting a model invent a plausible
tool name, which produces a workflow that validates against nothing and
fails at run time. Naming the gap keeps the failure at authoring time,
where a human can still act on it.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['tool', 'toolkit', 'agent', 'node_type', 'capability']` |  |  |
| `requested` | `str` |  | What the workflow asked for |
| `reason` | `str` |  | Why it could not be satisfied |
| `suggestion` | `Optional[str]` | `None` | The closest available substitute, if any |
| `node_id` | `Optional[str]` | `None` | Node that needed it, when attributable |

## Class `FlowAuthoringRequest`

The user-facing input.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `description` | `str` |  | Natural-language description of the desired workflow |
| `engine` | `Literal['crew', 'flow', 'auto']` | `'auto'` | 'crew' defines agents inline; 'flow' wires agents already in the AgentRegistry; 'auto' picks based on whether the workflow needs agents that do not exist yet |
| `name` | `Optional[str]` | `None` | Workflow name; derived from the request when unset |
| `tenant` | `str` | `'global'` | Tenant for crew isolation |
| `max_nodes` | `int` | `12` | Upper bound on authored nodes — one LLM call each |
| `allowed_tools` | `Optional[List[str]]` | `None` | Allowlist restricting the tool catalog. The workflow can only reference what the catalog lists, so this bounds what it can do. |
| `persist` | `bool` | `False` | Register the compiled workflow. Off by default: authoring returns a definition, and storing it is a separate decision. |
| `hints` | `Dict[str, Any]` |  | Caller-supplied overrides |

## Class `FlowAuthoringResult`

Terminal output of an authoring run.

``crew_definition``/``flow_definition`` are plain dicts rather than the
models: the result is persisted to a Redis-backed job record, so it must
stay JSON round-trippable.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `AuthoringStatus` |  |  |
| `engine` | `Optional[Engine]` | `None` |  |
| `blueprint` | `Optional[WorkflowBlueprint]` | `None` |  |
| `crew_definition` | `Optional[Dict[str, Any]]` | `None` |  |
| `flow_definition` | `Optional[Dict[str, Any]]` | `None` |  |
| `capability_gaps` | `List[CapabilityGap]` |  |  |
| `validation_issues` | `List[str]` |  | Human-readable rendering of surviving validation issues |
| `repair_rounds` | `int` | `0` | How many repair rounds the run needed |
| `dropped_nodes` | `List[str]` |  | Nodes that could not be authored and were excluded |
| `persisted_as` | `Optional[str]` | `None` | Storage key when persist=True |
| `error` | `Optional[str]` | `None` |  |
