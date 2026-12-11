# parrot.flows.dev_loop.dispatchers.agy_usage

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/agy_usage.py)

Decode ``agy --output-format stream-json`` usage (FEAT-966 M3).

Mirrors ``CodexUsageCodec`` (dispatchers/codex_usage.py:14). Lives outside ``google_coding.py`` so the parsing
stays a pure, SDK-free leaf. The ``agy`` stream schema is undocumented: keys are found by a tolerant search and a
renamed key yields ``None``, never an error and never a fabricated zero.

## Class `AgyUsageCodec`

Fold agy stream-json events into one usage observation. Never fabricates 0 tokens or $0.00.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `source_cost_usd` | `Optional[float]` | Provider-reported cost when the stream carries one, else None. |
| `resolved_model` | `str` | Model named by the stream ('' when absent). |
| `turns` | `int` | Turn count from the terminal result event (0 when absent). |

### Method `AgyUsageCodec.observe`

Fold one event; the last usage observation wins. Tool/step payload subtrees are opaque.

`observe(event: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `dict[str, Any]` |  |  |

### Method `AgyUsageCodec.result`

Terminal usage, or None unless the stream reported both input and output token counts.

``CompletionUsage`` defaults absent counts to ``0``, so a usage block with only one side, or with key
names this codec does not know, is reported as unknown. Optional counters the stream did not name stay
out of ``model_fields_set``.

`result() -> Optional[CompletionUsage]`

Returns: `Optional[CompletionUsage]`

### Method `AgyUsageCodec.cost_fields`

(total_cost_usd, cost_source, cost_coverage).

``(cost, "provider", "unknown")`` when the stream reports a cost; otherwise
``(None, "quota/unavailable", "unknown")``. Never a pricing-table estimate: model-token pricing is not the
CLI account's charge.

`cost_fields() -> tuple[Optional[float], str, str]`

Returns: `tuple[Optional[float], str, str]`

## Alias `CompletionUsage`

Re-exported from [`parrot.models.basic.CompletionUsage`](API-Reference-parrot.models.basic).
