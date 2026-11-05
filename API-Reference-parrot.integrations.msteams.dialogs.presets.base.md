# parrot.integrations.msteams.dialogs.presets.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/dialogs/presets/base.py)

Base Form Dialog with common functionality.

## Class `BaseFormDialog`

Base class for all form dialog presets.

Provides:
- State management helpers (via step_context.values)
- Adaptive Card sending utilities (via _get_card_renderer())
- Validation integration (via _get_validator())

NOTE: This dialog stores ONLY the form_id (a string) to avoid jsonpickle
serialization issues. Complex objects are accessed via:
- form: looked up from registry via form_id
- renderer/validator: created fresh per-use
- agent: accessed from turn_state
- callbacks: handled by wrapper after dialog ends

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  |  |
| `style` | `Optional[StyleSchema]` | `None` |  |
| `dialog_id` | `str` | `None` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `form` | `FormSchema` | Get the form from the global registry. |
| `style` | `Optional[StyleSchema]` | Get the style from the global registry. |

### Method `BaseFormDialog.get_form_data`

Get accumulated form data from step_context.values (persists across steps).

`get_form_data(step_context: WaterfallStepContext) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `Dict[str, Any]`

### Method `BaseFormDialog.set_form_data`

Store form data in step_context.values.

`set_form_data(step_context: WaterfallStepContext, data: Dict[str, Any])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |
| `data` | `Dict[str, Any]` |  |  |

### Method `BaseFormDialog.get_current_section`

Get current section index from step values.

`get_current_section(step_context: WaterfallStepContext) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `int`

### Method `BaseFormDialog.set_current_section`

Set current section index in step values.

`set_current_section(step_context: WaterfallStepContext, index: int)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |
| `index` | `int` |  |  |

### Method `BaseFormDialog.get_validation_errors`

Get validation errors from step values.

`get_validation_errors(step_context: WaterfallStepContext) -> Optional[Dict[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `Optional[Dict[str, str]]`

### Method `BaseFormDialog.set_validation_errors`

Store validation errors in step values.

`set_validation_errors(step_context: WaterfallStepContext, errors: Optional[Dict[str, str]])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |
| `errors` | `Optional[Dict[str, str]]` |  |  |

### Method `BaseFormDialog.merge_submitted_data`

Merge submitted values with existing form data.

Filters out internal keys (prefixed with _).

`merge_submitted_data(step_context: WaterfallStepContext, submitted: Dict[str, Any]) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |
| `submitted` | `Dict[str, Any]` |  |  |

Returns: `Dict[str, Any]`

### Method `BaseFormDialog.send_card`

Send an Adaptive Card.

Adaptive Card structural validation/sanitisation was removed in the
form-abstraction refactor — the renderer emits valid cards by
construction, so we attach and send directly.

`send_card(step_context: WaterfallStepContext, card: Dict[str, Any])`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |
| `card` | `Dict[str, Any]` |  |  |

### Method `BaseFormDialog.send_section_card`

Build and send card for a section.

`send_section_card(step_context: WaterfallStepContext, section_index: int, show_back: bool = False)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |
| `section_index` | `int` |  |  |
| `show_back` | `bool` | `False` |  |

### Method `BaseFormDialog.get_submitted_action`

Get the action from submitted data.

`get_submitted_action(step_context: WaterfallStepContext) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `Optional[str]`

### Method `BaseFormDialog.handle_cancel`

Handle cancel action.

`handle_cancel(step_context: WaterfallStepContext) -> DialogTurnResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `DialogTurnResult`

### Method `BaseFormDialog.handle_complete`

Handle form completion.

`handle_complete(step_context: WaterfallStepContext, form_data: Dict[str, Any]) -> DialogTurnResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |
| `form_data` | `Dict[str, Any]` |  |  |

Returns: `DialogTurnResult`

## Attribute `CURRENT_SECTION_KEY`

## Attribute `FORM_DATA_KEY`

## Attribute `FORM_DEFINITION_KEY`

## Alias `FormSchema`

Re-exported from [`parrot.forms.FormSchema`](ref:parrot.forms).

## Alias `StyleSchema`

Re-exported from [`parrot.forms.StyleSchema`](ref:parrot.forms).

## Attribute `VALIDATION_ERRORS_KEY`

## Function `get_registered_form`

Get a form and style from the global registry.

`get_registered_form(form_id: str) -> Optional[tuple[FormSchema, Optional[StyleSchema]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form_id` | `str` |  |  |

Returns: `Optional[tuple[FormSchema, Optional[StyleSchema]]]`

## Function `register_form`

Register a form and optional style in the global registry for later lookup.

`register_form(form: FormSchema, style: Optional[StyleSchema] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  |  |
| `style` | `Optional[StyleSchema]` | `None` |  |
