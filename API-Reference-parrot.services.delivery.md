# parrot.services.delivery

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/services/delivery.py)

Delivery routing for task results.

## Alias `AgentTask`

Re-exported from [`parrot.services.models.AgentTask`](API-Reference-parrot.services.models).

## Alias `DEFAULT_ADAPTIVE_CARD_VERSION`

Re-exported from [`parrot.outputs.cards.spec.DEFAULT_ADAPTIVE_CARD_VERSION`](API-Reference-parrot.outputs.cards.spec).

## Alias `DeliveryChannel`

Re-exported from [`parrot.services.models.DeliveryChannel`](API-Reference-parrot.services.models).

## Alias `DeliveryConfig`

Re-exported from [`parrot.services.models.DeliveryConfig`](API-Reference-parrot.services.models).

## Class `DeliveryRouter`

Routes task results to the appropriate delivery channel.

### Method `DeliveryRouter.deliver`

Deliver a task result via the configured channel.

`deliver(task: AgentTask, result: TaskResult) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task` | `AgentTask` |  | Original task with delivery configuration. |
| `result` | `TaskResult` |  | Execution result to deliver. |

Returns: `bool` — True if delivery succeeded.

### Method `DeliveryRouter.close`

Close the shared HTTP session.

`close() -> None`

## Alias `TaskResult`

Re-exported from [`parrot.services.models.TaskResult`](API-Reference-parrot.services.models).
