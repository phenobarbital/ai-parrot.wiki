# parrot.setup.providers.openrouter

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/setup/providers/openrouter.py)

OpenRouter provider wizard for parrot setup.

## Alias `BaseClientWizard`

Re-exported from [`parrot.setup.wizard.BaseClientWizard`](API-Reference-parrot.setup.wizard).

## Class `OpenRouterWizard`

Wizard for OpenRouter credential collection.

Collects the ``OPENROUTER_API_KEY`` and model selection via
interactive click prompts. OpenRouter uses a ``provider/model``
format for model identifiers.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `display_name` | `str` |  |
| `provider_key` | `str` |  |
| `default_model` | `str` |  |

### Method `OpenRouterWizard.collect`

Collect OpenRouter credentials interactively.

`collect() -> ProviderConfig`

Returns: `ProviderConfig` — ProviderConfig with ``OPENROUTER_API_KEY`` and selected model.

## Alias `ProviderConfig`

Re-exported from [`parrot.setup.wizard.ProviderConfig`](API-Reference-parrot.setup.wizard).
