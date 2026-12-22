# parrot.human.node

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/human/node.py)

HumanDecisionNode — a flow node that pauses for human decisions.

## Alias `ConsensusMode`

Re-exported from [`parrot.human.models.ConsensusMode`](API-Reference-parrot.human.models).

## Class `HumanDecisionNode`

Pseudo-agent that pauses an AgentsFlow for human input.

Implements the minimal agent interface (``name`` property and
``ask()`` coroutine) so it can be wrapped in a ``FlowNode`` and
participate in the FSM-based workflow like any other agent.

The human's response becomes the node's result, which downstream
transition predicates can evaluate to determine branching.

On **successful completion**, ``ask()`` returns
``result.consolidated_value`` — the raw human answer (bool, str,
list, dict, etc.).  On **timeout** or **cancellation** it returns
the full :class:`~parrot.human.models.InteractionResult` so
predicates can distinguish those states from a normal response by
inspecting ``result.status``.  On unexpected infrastructure errors
(e.g. Redis down) it re-raises so the FSM can apply its own failure
policy rather than silently treating the failure as a blank response.

It also satisfies ``_ensure_agent_ready`` by exposing
``is_configured = True``, so the FSM never calls ``configure()``
on it (which doesn't exist).

For **multi-human consensus**, either:
- Set ``target_humans`` and ``consensus_mode`` on the
  ``interaction_config``, or
- Pass them as constructor kwargs (used when no config is given).

Usage::

    from parrot.human import (
        HumanDecisionNode, HumanInteraction,
        ConsensusMode, InteractionType,
    )

    # Single approver
    approval_gate = HumanDecisionNode(
        name="approval_gate",
        manager=hitl_manager,
        interaction_config=HumanInteraction(
            question="Approve the research findings?",
            interaction_type=InteractionType.APPROVAL,
            target_humans=["telegram:12345"],
        ),
    )

    # Multi-human majority vote (no interaction_config)
    vote_gate = HumanDecisionNode(
        name="team_vote",
        manager=hitl_manager,
        target_humans=["telegram:111", "telegram:222", "telegram:333"],
        consensus_mode=ConsensusMode.MAJORITY,
        interaction_type=InteractionType.APPROVAL,
    )

Example::

    node = HumanDecisionNode(
        name="hr_approval",
        manager=hitl_manager,
        escalation_policy_id="hr-policy",
        severity=Severity.HIGH,
    )

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Unique name for this node within the flow. |
| `manager` | `Optional[HumanInteractionManager]` | `None` | HumanInteractionManager instance. |
| `interaction_config` | `Optional[HumanInteraction]` | `None` | Optional pre-configured HumanInteraction. If provided, each call to ask() copies it with a fresh interaction_id. If not provided, ask() builds an interaction from the runtime question. |
| `channel` | `str` | `'telegram'` | Channel name to dispatch interactions through. |
| `target_humans` | `Optional[list[str]]` | `None` | Default human IDs (used when no interaction_config). |
| `consensus_mode` | `ConsensusMode` | `ConsensusMode.FIRST_RESPONSE` | How to consolidate multiple responses. |
| `interaction_type` | `InteractionType` | `InteractionType.FREE_TEXT` | Interaction type for the no-config path (default FREE_TEXT). Ignored when interaction_config is given. |
| `source_agent` | `Optional[str]` | `None` | Name of the parent agent (for traceability). |
| `source_flow` | `Optional[str]` | `None` | Name of the parent flow (for traceability). |
| `escalation_policy_id` | `Optional[str]` | `None` | Optional policy ID to attach to the built HumanInteraction.  When provided, the manager's escalation chain is activated for this interaction.  Constructor kwargs take precedence over any value in *interaction_config*. |
| `severity` | `Severity` | `Severity.NORMAL` | Declared criticality level for the built interaction. Affects which tier the escalation chain starts at. Defaults to :attr:`Severity.NORMAL`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_configured` | `bool` |  |
| `escalation_policy_id` | `Optional[str]` |  |
| `severity` | `Severity` |  |
| `name` | `str` |  |

### Method `HumanDecisionNode.ask`

Called by FlowNode.execute() during workflow execution.

Builds a ``HumanInteraction`` (merging the base config with the
runtime question), dispatches it through the manager, and returns
the result.

Each call generates a fresh ``interaction_id`` so that retries
and loops never collide in Redis.

`ask(question: str = '', **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` | `''` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Any` — ``result.consolidated_value`` on successful completion (the raw human answer: bool, str, list, dict, etc.). The full :class:`~parrot.human.models.InteractionResult` on timeout or cancellation, so predicates can distinguish those states from a normal response by inspecting ``result.status``.

Raises:

- `RuntimeError` — If no manager is configured, or if an
unexpected infrastructure error occurs (e.g. Redis down).
The FSM or caller is responsible for applying its own
failure policy rather than silently receiving ``None``.

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanInteractionManager`

Re-exported from [`parrot.human.manager.HumanInteractionManager`](API-Reference-parrot.human.manager).

## Alias `InteractionResult`

Re-exported from [`parrot.human.models.InteractionResult`](API-Reference-parrot.human.models).

## Alias `InteractionStatus`

Re-exported from [`parrot.human.models.InteractionStatus`](API-Reference-parrot.human.models).

## Alias `InteractionType`

Re-exported from [`parrot.human.models.InteractionType`](API-Reference-parrot.human.models).

## Alias `Severity`

Re-exported from [`parrot.human.models.Severity`](API-Reference-parrot.human.models).
