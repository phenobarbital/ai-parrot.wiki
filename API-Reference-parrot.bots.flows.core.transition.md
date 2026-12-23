# parrot.bots.flows.core.transition

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/flows/core/transition.py)

Flow Primitives — FlowTransition.

Extracted from ``parrot.bots.flow.fsm.FlowTransition`` into the shared
core module so both ``AgentCrew`` and ``AgentsFlow`` can use the same
transition semantics.

All activation and prompt-building logic is preserved exactly.

## Alias `DependencyResults`

Re-exported from [`parrot.bots.flows.core.types.DependencyResults`](API-Reference-parrot.bots.flows.core.types).

## Class `FlowTransition`

Conditional edge between two nodes in a flow/crew DAG.

Defines what triggers the transition (``condition``), where it goes
(``targets``), how to prepare the downstream prompt
(``instruction`` / ``prompt_builder``), and optional metadata about
the source node's execution.

Example::

    t = FlowTransition(
        source="researcher",
        targets={"writer"},
        condition=TransitionCondition.ON_SUCCESS,
    )
    if await t.should_activate(result="findings"):
        prompt = await t.build_prompt(ctx, deps)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  |  |
| `targets` | `Set[str]` |  |  |
| `condition` | `TransitionCondition` | `TransitionCondition.ON_SUCCESS` |  |
| `instruction` | `Optional[str]` | `None` |  |
| `prompt_builder` | `Optional[PromptBuilder]` | `None` |  |
| `predicate` | `Optional[Callable[[Any], Union[bool, Awaitable[bool]]]]` | `None` |  |
| `priority` | `int` | `0` |  |
| `metadata` | `Optional[NodeExecutionInfo]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | Source node_id / agent name. |
| `targets` | `Set[str]` |  | Target node_ids to activate when this transition fires. |
| `condition` | `TransitionCondition` | `TransitionCondition.ON_SUCCESS` | Activation condition (default: fire on successful source completion). |
| `instruction` | `Optional[str]` | `None` | Static prompt string forwarded to target nodes (lower priority than prompt_builder). |
| `prompt_builder` | `Optional[PromptBuilder]` | `None` | Dynamic prompt builder callable (higher priority than instruction). |
| `predicate` | `Optional[Callable[[Any], Union[bool, Awaitable[bool]]]]` | `None` | Custom condition callable used when ``condition == ON_CONDITION``. |
| `priority` | `int` | `0` | Evaluation priority — higher values are tested first. |
| `metadata` | `Optional[NodeExecutionInfo]` | `None` | Optional execution metadata attached to this transition. |

### Method `FlowTransition.should_activate`

Determine whether this transition should fire.

`should_activate(result: Any, error: Optional[Exception] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Any` |  | The result produced by the source node. |
| `error` | `Optional[Exception]` | `None` | Exception raised by the source node (``None`` on success). |

Returns: `bool` — ``True`` if the transition should fire.

### Method `FlowTransition.build_prompt`

Build the prompt string for target nodes.

Priority order:
1. ``prompt_builder`` callable (sync or async).
2. ``instruction`` static string.
3. Default: ``"Task: {context.original_query}"`` with dependency context.

`build_prompt(context: Any, dependencies: DependencyResults) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `Any` |  | Execution context object with an ``original_query`` attribute (duck-typed — not bound to ``AgentContext`` to avoid engine coupling). |
| `dependencies` | `DependencyResults` |  | Mapping of dependency node_id → result string. |

Returns: `str` — The constructed prompt string.

## Alias `NodeExecutionInfo`

Re-exported from [`parrot.bots.flows.core.result.NodeExecutionInfo`](API-Reference-parrot.bots.flows.core.result).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.flows.core.types.PromptBuilder`](API-Reference-parrot.bots.flows.core.types).

## Alias `TransitionCondition`

Re-exported from [`parrot.bots.flows.core.fsm.TransitionCondition`](API-Reference-parrot.bots.flows.core.fsm).
