# parrot.integrations.slack.devloop

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-integrations/src/parrot/integrations/slack/devloop/__init__.py)

Slack adapter for the dev-loop integration (FEAT-555): `/devloop`, confirm/gate cards, run threads.

## Function `register_devloop`

Wire the adapter onto an existing wrapper; returns the transport bound to it.

``router.register("devloop")`` · ``action_registry.register_prefix("devloop_")`` ·
``register("modal:devloop_answers")`` · ``register("modal:devloop_edit")`` ·
``wrapper.add_message_interceptor(thread_answer_interceptor)``.

`register_devloop(wrapper: 'SlackAgentWrapper', service: 'DevLoopDispatchService') -> 'SlackDevLoopTransport'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `'SlackAgentWrapper'` |  | The Slack wrapper to bind the adapter to. |
| `service` | `'DevLoopDispatchService'` |  | The channel-neutral dispatch service. |

Returns: `'SlackDevLoopTransport'` — class:`SlackDevLoopTransport` bound to ``wrapper``.
