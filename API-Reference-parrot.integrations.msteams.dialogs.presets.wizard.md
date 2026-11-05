# parrot.integrations.msteams.dialogs.presets.wizard

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/dialogs/presets/wizard.py)

Wizard Form Dialog - Multi-step form with navigation.

## Alias `BaseFormDialog`

Re-exported from [`parrot.integrations.msteams.dialogs.presets.base.BaseFormDialog`](ref:parrot.integrations.msteams.dialogs.presets.base).

## Alias `FormSchema`

Re-exported from [`parrot.forms.FormSchema`](ref:parrot.forms).

## Alias `StyleSchema`

Re-exported from [`parrot.forms.StyleSchema`](ref:parrot.forms).

## Class `WizardFormDialog`

Multi-step wizard dialog with one section per step.

Features:
- Progress indicator
- Back/Next navigation
- Per-section validation
- Skip optional sections

Flow:
1. Show Section 1
2. User fills → validates → Next
3. Show Section 2
4. ... repeat ...
5. Final section → Submit

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  |  |
| `style` | `Optional[StyleSchema]` | `None` |  |
| `dialog_id` | `str` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `WizardFormDialog.final_step`

Final step: validate last section and complete.

`final_step(step_context: WaterfallStepContext) -> DialogTurnResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `DialogTurnResult`
