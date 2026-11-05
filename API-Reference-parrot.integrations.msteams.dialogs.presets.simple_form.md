# parrot.integrations.msteams.dialogs.presets.simple_form

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/dialogs/presets/simple_form.py)

Simple Form Dialog - Single Adaptive Card with all fields.

## Alias `BaseFormDialog`

Re-exported from [`parrot.integrations.msteams.dialogs.presets.base.BaseFormDialog`](ref:parrot.integrations.msteams.dialogs.presets.base).

## Alias `FormSchema`

Re-exported from [`parrot.forms.FormSchema`](ref:parrot.forms).

## Class `SimpleFormDialog`

Single Adaptive Card containing all form fields.

Best for:
- Forms with 5 or fewer fields
- Quick data collection
- Simple workflows

Flow:
1. Show complete form
2. User fills and submits
3. Validate → show errors OR complete

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  |  |
| `style` | `Optional[StyleSchema]` | `None` |  |
| `dialog_id` | `str` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `SimpleFormDialog.show_form_step`

Show the complete form as a single Adaptive Card.

`show_form_step(step_context: WaterfallStepContext) -> DialogTurnResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `DialogTurnResult`

### Method `SimpleFormDialog.process_submission_step`

Process the submitted form data.

`process_submission_step(step_context: WaterfallStepContext) -> DialogTurnResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `DialogTurnResult`

## Alias `StyleSchema`

Re-exported from [`parrot.forms.StyleSchema`](ref:parrot.forms).
