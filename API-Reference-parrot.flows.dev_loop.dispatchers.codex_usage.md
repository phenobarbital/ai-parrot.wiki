# parrot.flows.dev_loop.dispatchers.codex_usage

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/codex_usage.py)

Decode ``codex exec --json`` usage events (FEAT-783 M4).

This codec deliberately lives outside ``_shared.py`` so sibling dispatchers do
not acquire Codex-specific parsing or an OpenAI client dependency.

## Class `CodexUsageCodec`

Fold a Codex JSONL event stream into one terminal usage observation.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `source_cost_usd` | `Optional[float]` | Return provider-reported cost for reconciliation only. |

### Method `CodexUsageCodec.observe`

Fold one stream event; the last terminal usage observation wins.

`observe(event: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `dict[str, Any]` |  |  |

### Method `CodexUsageCodec.result`

Return the terminal usage, or ``None`` when none was reported.

`result() -> Optional[CompletionUsage]`

Returns: `Optional[CompletionUsage]`

### Method `CodexUsageCodec.pricing_policy`

Return ``subscription`` for ChatGPT plans or ``billed`` for API keys.

`pricing_policy() -> Optional[str]`

Returns: `Optional[str]`

## Alias `CompletionUsage`

Re-exported from [`parrot.models.basic.CompletionUsage`](API-Reference-parrot.models.basic).
