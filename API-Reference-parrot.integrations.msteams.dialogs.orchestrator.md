# parrot.integrations.msteams.dialogs.orchestrator

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/msteams/dialogs/orchestrator.py)

Form Orchestrator - Coordinates form generation, display, and tool execution.

Integrates:
- RequestFormTool for LLM-initiated forms
- Form dialog management
- Post-form tool execution

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `DEFAULT_ADAPTIVE_CARD_VERSION`

Re-exported from [`parrot.outputs.cards.spec.DEFAULT_ADAPTIVE_CARD_VERSION`](API-Reference-parrot.outputs.cards.spec).

## Alias `FormCache`

Re-exported from `parrot.forms.FormCache`.

## Attribute `FormDefinition`

## Attribute `FormDefinitionCache`

## Alias `FormDialogFactory`

Re-exported from [`parrot.integrations.msteams.dialogs.factory.FormDialogFactory`](API-Reference-parrot.integrations.msteams.dialogs.factory).

## Class `FormOrchestrator`

Orchestrates the form-based interaction flow.

Responsibilities:
1. Register RequestFormTool with the agent
2. Detect when LLM requests a form
3. Coordinate form display and submission
4. Execute target tool after form completion

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `AbstractBot` |  | The AI agent for processing messages (must have tool_manager) |
| `dialog_factory` | `FormDialogFactory` | `None` | Factory for creating form dialogs |
| `form_cache` | `FormCache` | `None` | Cache for YAML form definitions with trigger phrase lookup |

### Method `FormOrchestrator.process_message`

Process a user message with form awareness.

`process_message(message: str, conversation_id: str, context: Dict[str, Any] = None) -> ProcessResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  | The user's message |
| `conversation_id` | `str` |  | Unique conversation identifier |
| `context` | `Dict[str, Any]` | `None` | Additional context (user_id, etc.) |

Returns: `ProcessResult` — ProcessResult indicating response or form needed

### Method `FormOrchestrator.handle_form_completion`

Handle form completion and execute the pending action.

Supports two action types:
- Tool execution: "tool_name" -> calls registered tool via agent
- Function call: "fn:module.path.function_name" -> calls function directly

`handle_form_completion(form_data: Dict[str, Any], conversation_id: str, turn_context: TurnContext) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form_data` | `Dict[str, Any]` |  | Data collected from the form |
| `conversation_id` | `str` |  | Conversation identifier |
| `turn_context` | `TurnContext` |  | Bot turn context for sending responses |

Returns: `str` — Response message to send to user

### Method `FormOrchestrator.handle_form_cancellation`

Handle form cancellation.

`handle_form_cancellation(conversation_id: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |

### Method `FormOrchestrator.get_pending_execution`

Get pending execution for a conversation.

`get_pending_execution(conversation_id: str) -> Optional[PendingExecution]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |

Returns: `Optional[PendingExecution]`

### Method `FormOrchestrator.has_pending_form`

Check if there's a pending form for this conversation.

`has_pending_form(conversation_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |

Returns: `bool`

### Method `FormOrchestrator.cleanup_stale_pending`

Remove stale pending executions.

`cleanup_stale_pending(max_age_seconds: float = 3600)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_age_seconds` | `float` | `3600` |  |

## Alias `FormSchema`

Re-exported from `parrot.forms.FormSchema`.

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Class `PendingExecution`

Tracks a pending tool execution after form completion.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `form_id` | `str` |  |  |
| `known_values` | `Dict[str, Any]` |  |  |
| `conversation_id` | `str` |  |  |
| `created_at` | `float` | `(lambda: asyncio.get_event_loop().time())()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |
| `form_id` | `str` |  |  |
| `known_values` | `Dict[str, Any]` |  |  |
| `conversation_id` | `str` |  |  |
| `created_at` | `float` | `field(default_factory=lambda: asyncio.get_event_loop().time())` |  |

## Class `ProcessResult`

Result of processing a message.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response_text` | `Optional[str]` | `None` |  |
| `form` | `Optional[FormSchema]` | `None` |  |
| `pending_tool` | `Optional[str]` | `None` |  |
| `known_values` | `Dict[str, Any]` | `dict()` |  |
| `context_message` | `Optional[str]` | `None` |  |
| `raw_response` | `Optional[Any]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `response_text` | `Optional[str]` | `None` |  |
| `form` | `Optional[FormSchema]` | `None` |  |
| `pending_tool` | `Optional[str]` | `None` |  |
| `known_values` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `context_message` | `Optional[str]` | `None` |  |
| `raw_response` | `Optional[Any]` | `None` |  |
| `error` | `Optional[str]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `needs_form` | `bool` |  |
| `has_error` | `bool` |  |

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Attribute `logger`
