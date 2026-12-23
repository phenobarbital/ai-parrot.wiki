# parrot.human.tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/human/tool.py)

HumanTool — an AbstractTool that asks a human for input.

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot.tools.abstract.AbstractToolArgsSchema`](API-Reference-parrot.tools.abstract).

## Alias `ChoiceOption`

Re-exported from [`parrot.human.models.ChoiceOption`](API-Reference-parrot.human.models).

## Alias `CommentMode`

Re-exported from [`parrot.human.models.CommentMode`](API-Reference-parrot.human.models).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanInteractionInterrupt`

Re-exported from [`parrot.core.exceptions.HumanInteractionInterrupt`](API-Reference-parrot.core.exceptions).

## Class `HumanTool`

Tool that pauses agent execution to request human input.

The LLM invokes this tool when it needs information, approval,
or a decision from a human operator.  The tool blocks until the
human responds (or the configured timeout expires).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `Any` | `None` | HumanInteractionManager instance. |
| `default_channel` | `Optional[str]` | `'telegram'` | Channel to dispatch interactions to. When ``None`` the tool picks the first registered channel on the manager. |
| `default_targets` | `Optional[List[str]]` | `None` | Default human IDs to send interactions to. |
| `source_agent` | `Optional[str]` | `None` | Name of the agent that owns this tool. |
| `wait_strategy` | `WaitStrategy` | `WaitStrategy.BLOCK` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |
| `wait_strategy` | `WaitStrategy` |  |

## Class `HumanToolInput`

Input schema for the HumanTool.

The schema is a deliberate subset of :class:`HumanInteraction`:
consensus modes, escalation targets, and timeout actions are
intentionally NOT exposed to the LLM. Those are configuration
decisions that should be made at the agent/tool wiring layer,
not by the model on a per-invocation basis.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `question` | `str` |  |
| `interaction_type` | `str` |  |
| `options` | `Optional[List[Union[str, Dict[str, Any]]]]` |  |
| `context` | `Optional[str]` |  |
| `timeout` | `float` |  |
| `form_schema` | `Optional[Dict[str, Any]]` |  |
| `default_response` | `Any` |  |
| `target_humans` | `Optional[List[str]]` |  |
| `policy_id` | `Optional[str]` |  |
| `severity` | `Literal['low', 'normal', 'high', 'critical']` |  |
| `comment_mode` | `CommentMode` |  |

## Alias `InteractionResult`

Re-exported from [`parrot.human.models.InteractionResult`](API-Reference-parrot.human.models).

## Alias `InteractionStatus`

Re-exported from [`parrot.human.models.InteractionStatus`](API-Reference-parrot.human.models).

## Alias `InteractionType`

Re-exported from [`parrot.human.models.InteractionType`](API-Reference-parrot.human.models).

## Alias `Severity`

Re-exported from [`parrot.human.models.Severity`](API-Reference-parrot.human.models).

## Alias `WaitStrategy`

Re-exported from [`parrot.human.models.WaitStrategy`](API-Reference-parrot.human.models).
