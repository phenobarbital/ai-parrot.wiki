# parrot.integrations.msteams.dialogs.presets.wizard_summary

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/dialogs/presets/wizard_summary.py)

Wizard with Summary Dialog - Multi-step form with confirmation.

## Alias `AbstractBot`

Re-exported from [`parrot.integrations.bots.abstract.AbstractBot`](ref:parrot.integrations.bots.abstract).

## Alias `FormSchema`

Re-exported from [`parrot.forms.FormSchema`](ref:parrot.forms).

## Alias `StyleSchema`

Re-exported from [`parrot.forms.StyleSchema`](ref:parrot.forms).

## Alias `WizardFormDialog`

Re-exported from [`parrot.integrations.msteams.dialogs.presets.wizard.WizardFormDialog`](ref:parrot.integrations.msteams.dialogs.presets.wizard).

## Class `WizardWithSummaryDialog`

Multi-step wizard with a final summary/confirmation step.

Features:
- All wizard features
- Summary card before final submit
- Optional LLM-generated summary
- Edit option to go back

Flow:
1. Section 1 → Section 2 → ... → Section N
2. Summary/Confirmation card
3. User confirms → Complete OR User edits → Back to step 1

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form` | `FormSchema` |  |  |
| `style` | `Optional[StyleSchema]` | `None` |  |
| `dialog_id` | `str` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `WizardWithSummaryDialog.summary_step`

Show summary of all collected data.

`summary_step(step_context: WaterfallStepContext) -> DialogTurnResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `DialogTurnResult`

### Method `WizardWithSummaryDialog.confirmation_step`

Process confirmation response.

`confirmation_step(step_context: WaterfallStepContext) -> DialogTurnResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `step_context` | `WaterfallStepContext` |  |  |

Returns: `DialogTurnResult`
