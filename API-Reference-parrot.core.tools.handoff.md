# parrot.core.tools.handoff

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/core/tools/handoff.py)

Handoff Tool implementation for Parrot Core.

.. deprecated::
    Use :class:`parrot.human.tool.HumanTool` with ``policy_id`` for tiered
    escalation.  ``HandoffTool`` is kept for backward compatibility and will
    be removed in a future release.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot.tools.abstract.AbstractToolArgsSchema`](API-Reference-parrot.tools.abstract).

## Class `HandoffTool`

Tool for handing off task execution to a human user.

.. deprecated::
    Prefer :class:`parrot.human.tool.HumanTool` with ``policy_id``
    for new code that requires tiered escalation.  ``HandoffTool``
    raises ``HumanInteractionInterrupt`` which requires the
    orchestrator to suspend the agent; ``HumanTool`` awaits the
    interaction directly and avoids the suspend/resume cycle
    entirely.

When an agent does not have enough information to complete a task,
it can call this tool with a prompt.  The tool attempts a short
bounded poll (5 × 100 ms) for an already-resolved result from the
manager.  If the result is available within the window, it is
returned immediately and the agent is never suspended.  If not, the
legacy ``HumanInteractionInterrupt`` is raised so the
orchestrator's existing suspend/resume path takes over.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `Any` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |
| `return_direct` | `bool` |  |

## Class `HandoffToolSchema`

Arguments for the HandoffTool.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `prompt` | `str` |  |
| `policy_id` | `Optional[str]` |  |

## Alias `HumanInteractionInterrupt`

Re-exported from [`parrot.core.exceptions.HumanInteractionInterrupt`](API-Reference-parrot.core.exceptions).
