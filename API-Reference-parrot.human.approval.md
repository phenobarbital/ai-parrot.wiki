# parrot.human.approval

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/human/approval.py)

Policy-bound approval tool for Human-in-the-Loop escalation chains.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `CommentEnforcement`

Re-exported from [`parrot.human.models.CommentEnforcement`](API-Reference-parrot.human.models).

## Alias `CommentMode`

Re-exported from [`parrot.human.models.CommentMode`](API-Reference-parrot.human.models).

## Alias `EscalationPolicy`

Re-exported from [`parrot.human.models.EscalationPolicy`](API-Reference-parrot.human.models).

## Class `HumanApprovalTool`

Ask the first tier of a bound escalation policy to approve or reject a request.

The LLM supplies only the fields of ``args_schema``; policy, targets, channel, timeout and
requester identity are wiring and never appear in the schema.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `args_schema` | `Type[BaseModel]` |  |  |
| `question_template` | `str` |  |  |
| `context_field` | `Optional[str]` | `None` |  |
| `wait_strategy` | `WaitStrategy` | `WaitStrategy.BLOCK` |  |
| `notify_channel` | `Optional[str]` | `'teams'` |  |
| `source_agent` | `Optional[str]` | `None` |  |
| `comment_mode` | `CommentMode` | `'none'` | Approval comment prompt mode wired into each interaction. |
| `comment_enforcement` | `CommentEnforcement` | `'soft'` | Whether missing required comments are accepted or refused. |
| `notify_comment` | `bool` | `True` | Whether originator notifications include the deciding comment. |
| `**kwargs` | `Any` | `{}` |  |

### Method `HumanApprovalTool.bind_policy`

Bind the policy's first tier and one exact manager instance.

The supplied manager is used when present; otherwise the current process default is
resolved once. Rebinding replaces the complete policy/manager binding together.

`bind_policy(policy: EscalationPolicy, *, manager: Optional['HumanInteractionManager'] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `EscalationPolicy` |  | Escalation policy whose lowest-level tier handles the request first. |
| `manager` | `Optional['HumanInteractionManager']` | `None` | Exact manager to use, or ``None`` to capture the current default. |

### Method `HumanApprovalTool.clone`

Return a new instance with the same configuration and policy binding.

`clone() -> 'HumanApprovalTool'`

Returns: `'HumanApprovalTool'`

### Method `HumanApprovalTool.build_interaction`

Build an approval interaction from validated tool arguments.

`build_interaction(requester: Optional[str], **kwargs: Any) -> HumanInteraction`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `requester` | `Optional[str]` |  | Authenticated requester email, if one was resolved. |
| `**kwargs` | `Any` | `{}` | Validated LLM-facing tool arguments. |

Returns: `HumanInteraction` — The interaction wired to the bound policy's first tier.

### Method `HumanApprovalTool.format_result`

Format a terminal result with a stable outcome prefix.

`format_result(result: InteractionResult) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `InteractionResult` |  | Consolidated interaction result. |

Returns: `str` — One line beginning with the outcome prefix.

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanInteractionInterrupt`

Re-exported from [`parrot.core.exceptions.HumanInteractionInterrupt`](API-Reference-parrot.core.exceptions).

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

## Alias `TimeoutAction`

Re-exported from [`parrot.human.models.TimeoutAction`](API-Reference-parrot.human.models).

## Alias `WaitStrategy`

Re-exported from [`parrot.human.models.WaitStrategy`](API-Reference-parrot.human.models).

## Alias `current_context`

Re-exported from [`parrot.utils.helpers.current_context`](API-Reference-parrot.utils.helpers).

## Alias `resolve_session_email`

Re-exported from [`parrot.auth.session_identity.resolve_session_email`](API-Reference-parrot.auth.session_identity).
