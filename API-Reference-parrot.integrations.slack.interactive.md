# parrot.integrations.slack.interactive

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/slack/interactive.py)

Interactive Block Kit handler for Slack integration.

Handles all interactive payloads from Slack Block Kit including:
- Button clicks (block_actions)
- Modal submissions (view_submission)
- Shortcuts and message actions
- Feedback collection

Part of FEAT-010: Slack Wrapper Integration Enhancements.

## Class `ActionRegistry`

Registry for Block Kit action handlers.

Maps action_id patterns to async handler functions.
Supports both exact matching and prefix matching.

### Method `ActionRegistry.register`

Register handler for exact action_id match.

`register(action_id: str, handler: Callable) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `action_id` | `str` |  | The exact action_id to match. |
| `handler` | `Callable` |  | Async function to call when action is triggered. |

### Method `ActionRegistry.register_prefix`

Register handler for action_id prefix match.

`register_prefix(prefix: str, handler: Callable) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` |  | The prefix to match (e.g., "feedback_"). |
| `handler` | `Callable` |  | Async function to call when action matches prefix. |

### Method `ActionRegistry.get_handler`

Find handler for action_id.

Exact match takes precedence over prefix match.

`get_handler(action_id: str) -> Optional[Callable]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `action_id` | `str` |  | The action_id from the Slack payload. |

Returns: `Optional[Callable]` — Handler function if found, None otherwise.

### Method `ActionRegistry.unregister`

Remove an exact match handler.

`unregister(action_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `action_id` | `str` |  | The action_id to unregister. |

### Method `ActionRegistry.unregister_prefix`

Remove a prefix match handler.

`unregister_prefix(prefix: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` |  | The prefix to unregister. |

## Alias `SlackAgentWrapper`

Re-exported from [`parrot.integrations.slack.wrapper.SlackAgentWrapper`](API-Reference-parrot.integrations.slack.wrapper).

## Class `SlackInteractiveHandler`

Handles all interactive payloads from Slack Block Kit.

Routes different payload types to appropriate handlers:
- block_actions: Button clicks, menu selections
- view_submission: Modal form submissions
- shortcut/message_action: Global and message shortcuts

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `SlackAgentWrapper` |  | The parent SlackAgentWrapper instance. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `wrapper` |  | The parent SlackAgentWrapper instance. |
| `action_registry` |  | Registry for custom action handlers. |

### Method `SlackInteractiveHandler.handle`

Entry point for interactive payloads.

Accepts either an aiohttp Request (from webhook) or a dict (from Socket Mode).

`handle(request_or_payload: web.Request | dict) -> Optional[web.Response]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request_or_payload` | `web.Request \| dict` |  | Either a web.Request or a payload dict. |

Returns: `Optional[web.Response]` — web.Response for webhook requests, None for Socket Mode.

### Method `SlackInteractiveHandler.open_modal`

Open a Slack modal dialog.

`open_modal(trigger_id: str, form_definition: dict) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `trigger_id` | `str` |  | The trigger_id from the originating interaction.         Valid for ~3 seconds. |
| `form_definition` | `dict` |  | Definition of the form to display. Expected keys: id, title, fields |

Returns: `bool` — True if modal opened successfully, False otherwise.

### Method `SlackInteractiveHandler.update_modal`

Update an existing modal.

`update_modal(view_id: str, form_definition: dict) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `view_id` | `str` |  | The view_id of the modal to update. |
| `form_definition` | `dict` |  | Updated form definition. |

Returns: `bool` — True if modal updated successfully, False otherwise.

### Method `SlackInteractiveHandler.extract_form_values`

Extract form values from a view_submission payload.

`extract_form_values(payload: dict) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `dict` |  | The view_submission payload from Slack. |

Returns: `Dict[str, Any]` — Dict mapping field IDs to their values.

## Function `build_clear_button`

Build a clear conversation button.

`build_clear_button() -> dict`

Returns: `dict` — A Block Kit button element for clearing conversation.

## Function `build_feedback_blocks`

Build feedback buttons to append to agent responses.

Creates a divider and action buttons for thumbs up/down feedback.

`build_feedback_blocks(message_id: str = '') -> List[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message_id` | `str` | `''` | Optional message timestamp to track which message        the feedback is for. |

Returns: `List[dict]` — List of Block Kit blocks (divider + actions).

## Attribute `logger`
