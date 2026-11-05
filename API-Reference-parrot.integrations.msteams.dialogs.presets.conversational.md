# parrot.integrations.msteams.dialogs.presets.conversational

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/dialogs/presets/conversational.py)

Conversational Form Dialog - One prompt per field, text-based interaction.

Uses BotBuilder's native prompts instead of Adaptive Cards.
Useful for:
- More natural conversation flow
- Channels with limited Adaptive Card support
- Complex fields requiring contextual help
- Accessibility considerations

## Alias `BaseFormDialog`

Re-exported from [`parrot.integrations.msteams.dialogs.presets.base.BaseFormDialog`](ref:parrot.integrations.msteams.dialogs.presets.base).

## Class `ConversationalFormDialog`

Conversational form using native BotBuilder prompts.

Each field becomes a separate prompt in the waterfall.
Supports:
- TextPrompt for text fields
- NumberPrompt for numeric fields
- ChoicePrompt for single choice
- ConfirmPrompt for boolean/toggle
- DateTimePrompt for dates

Features:
- Field-level validation with retry
- Contextual help messages
- Skip optional fields
- Back navigation (restart)

Flow:
1. "What is your first name?"
2. User types: "John"
3. "What is your email?"
4. User types: "john@example.com"
5. ... continues for each field ...
6. "All done! Here's your summary..."

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  |  |
| `style` | `Optional[StyleSchema]` | `None` |  |
| `dialog_id` | `str` | `None` |  |
| `show_progress` | `bool` | `True` |  |
| `allow_skip_optional` | `bool` | `True` |  |
| `**kwargs` |  | `{}` |  |

### Method `ConversationalFormDialog.intro_step`

Introduction step with form title and instructions.

`intro_step(step_context: WaterfallStepContext) -> DialogTurnResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `DialogTurnResult`

### Method `ConversationalFormDialog.summary_step`

Show summary and complete.

`summary_step(step_context: WaterfallStepContext) -> DialogTurnResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `DialogTurnResult`

## Alias `FieldOption`

Re-exported from [`parrot.forms.FieldOption`](ref:parrot.forms).

## Alias `FieldType`

Re-exported from [`parrot.forms.FieldType`](ref:parrot.forms).

## Alias `FormField`

Re-exported from [`parrot.forms.FormField`](ref:parrot.forms).

## Alias `FormSchema`

Re-exported from [`parrot.forms.FormSchema`](ref:parrot.forms).

## Alias `StyleSchema`

Re-exported from [`parrot.forms.StyleSchema`](ref:parrot.forms).
