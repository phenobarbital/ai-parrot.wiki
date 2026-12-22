# parrot.setup.providers.openai

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/setup/providers/openai.py)

OpenAI provider wizard for parrot setup.

## Alias `BaseClientWizard`

Re-exported from [`parrot.setup.wizard.BaseClientWizard`](API-Reference-parrot.setup.wizard).

## Attribute `OPENAI_DEFAULT_BASE_URL`

## Class `OpenAIWizard`

Wizard for OpenAI credential collection.

Collects ``OPENAI_API_KEY``, ``OPENAI_BASE_URL``, and model selection
via interactive click prompts. The base URL defaults to the official
OpenAI endpoint but can be overridden for compatible providers.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `display_name` | `str` |  |
| `provider_key` | `str` |  |
| `default_model` | `str` |  |

### Method `OpenAIWizard.collect`

Collect OpenAI credentials interactively.

`collect() -> ProviderConfig`

Returns: `ProviderConfig` — ProviderConfig with ``OPENAI_API_KEY``, ``OPENAI_BASE_URL``, and selected model.

## Alias `ProviderConfig`

Re-exported from [`parrot.setup.wizard.ProviderConfig`](API-Reference-parrot.setup.wizard).
