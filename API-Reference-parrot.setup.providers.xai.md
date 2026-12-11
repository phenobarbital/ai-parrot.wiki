# parrot.setup.providers.xai

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/setup/providers/xai.py)

xAI (Grok) provider wizard for parrot setup.

## Alias `BaseClientWizard`

Re-exported from [`parrot.setup.wizard.BaseClientWizard`](API-Reference-parrot.setup.wizard).

## Alias `ProviderConfig`

Re-exported from [`parrot.setup.wizard.ProviderConfig`](API-Reference-parrot.setup.wizard).

## Class `XAIWizard`

Wizard for xAI (Grok) credential collection.

Collects the ``XAI_API_KEY`` and model selection via
interactive click prompts.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `display_name` | `str` |  |
| `provider_key` | `str` |  |
| `default_model` | `str` |  |

### Method `XAIWizard.collect`

Collect xAI credentials interactively.

`collect() -> ProviderConfig`

Returns: `ProviderConfig` — ProviderConfig with ``XAI_API_KEY`` and selected model.
