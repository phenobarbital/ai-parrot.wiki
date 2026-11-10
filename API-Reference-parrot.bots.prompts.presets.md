# parrot.bots.prompts.presets

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/bots/prompts/presets.py)

Preset registry for common PromptBuilder configurations.

Provides named factory functions so YAML agent definitions and BotManager
can reference prompt stacks by name (e.g., "default", "voice", "agent").

See spec: sdd/specs/composable-prompt-layer.spec.md (Section 3.4)

## Alias `CAPABILITIES_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.CAPABILITIES_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.prompts.builder.PromptBuilder`](API-Reference-parrot.bots.prompts.builder).

## Function `get_preset`

Get a preset by name. Returns a fresh builder each time.

`get_preset(name: str) -> PromptBuilder`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The preset name. |

Returns: `PromptBuilder` — A new PromptBuilder instance from the named factory.

Raises:

- `KeyError` — If the preset name is not registered.

## Function `list_presets`

List available preset names.

`list_presets() -> list[str]`

Returns: `list[str]` — List of registered preset names.

## Function `register_preset`

Register a named preset.

`register_preset(name: str, factory: Callable[[], PromptBuilder]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The preset name (e.g., "my-custom-preset"). |
| `factory` | `Callable[[], PromptBuilder]` |  | A callable that returns a fresh PromptBuilder instance. |
