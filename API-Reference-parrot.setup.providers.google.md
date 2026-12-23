# parrot.setup.providers.google

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/setup/providers/google.py)

Google (Gemini) provider wizard for parrot setup.

## Alias `BaseClientWizard`

Re-exported from [`parrot.setup.wizard.BaseClientWizard`](API-Reference-parrot.setup.wizard).

## Class `GoogleWizard`

Wizard for Google (Gemini) credential collection.

Collects the ``GOOGLE_API_KEY`` and model selection via
interactive click prompts.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `display_name` | `str` |  |
| `provider_key` | `str` |  |
| `default_model` | `str` |  |

### Method `GoogleWizard.collect`

Collect Google credentials interactively.

`collect() -> ProviderConfig`

Returns: `ProviderConfig` — ProviderConfig with ``GOOGLE_API_KEY`` and selected model.

## Alias `ProviderConfig`

Re-exported from [`parrot.setup.wizard.ProviderConfig`](API-Reference-parrot.setup.wizard).
