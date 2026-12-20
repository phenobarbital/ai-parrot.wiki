# parrot.human.bootstrap

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/human/bootstrap.py)

One-call wiring of a HITL escalation policy: channel, notify config, policy and tools.

## Function `setup_hitl_policy`

Wire ``policy`` on ``manager`` (default: ``get_default_human_manager()``).

1. Resolve the supplied manager, or the default only when the argument is ``None``. No manager =>
   warning, ``False``; fresh tools stay unbound and an existing binding is not changed.
2. When a tier uses ``channel_type == "teams"`` and ``"teams"`` is not registered on that manager,
   set up the Teams HITL channel (best effort; failures are logged and do not abort).
3. ``manager.register_policy(policy, notify=notify)``.
4. ``tool.bind_policy(policy, manager=manager)`` for each tool.

`setup_hitl_policy(policy: EscalationPolicy, *, app: Any = None, manager: Any = None, notify: Optional['NotifyConfig'] = None, tools: Sequence['HumanApprovalTool'] = (), agents: Sequence['BaseBot'] = ()) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `EscalationPolicy` |  | The escalation policy to register. |
| `app` | `Any` | `None` | The aiohttp application, needed only to register the Teams webhook. |
| `manager` | `Any` | `None` | The manager to wire; ``None`` resolves the process-wide default once. |
| `notify` | `Optional['NotifyConfig']` | `None` | Per-policy async-notify configuration for NOTIFY tiers. |
| `tools` | `Sequence['HumanApprovalTool']` | `()` | Approval tools to bind to ``policy`` and the resolved manager. |
| `agents` | `Sequence['BaseBot']` | `()` | Agents that should use this manager's shared durable event journal. |

Returns: `bool` — ``True`` when the policy was registered and the tools bound, ``False`` without a manager.
