# parrot.setup.providers.anthropic

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/setup/providers/anthropic.py)

Anthropic (Claude) provider wizard for parrot setup.

## Class `AnthropicWizard`

Wizard for Anthropic (Claude) credential collection.

Collects the ``ANTHROPIC_API_KEY`` and model selection via
interactive click prompts.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `display_name` | `str` |  |
| `provider_key` | `str` |  |
| `default_model` | `str` |  |

### Method `AnthropicWizard.collect`

Collect Anthropic credentials interactively.

`collect() -> ProviderConfig`

Returns: `ProviderConfig` — ProviderConfig with ``ANTHROPIC_API_KEY`` and selected model.

## Alias `BaseClientWizard`

Re-exported from [`parrot.setup.wizard.BaseClientWizard`](API-Reference-parrot.setup.wizard).

## Alias `ProviderConfig`

Re-exported from [`parrot.setup.wizard.ProviderConfig`](API-Reference-parrot.setup.wizard).
