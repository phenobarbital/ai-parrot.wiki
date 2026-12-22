# parrot.flows.dev_loop.models.telemetry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/flows/dev_loop/models/telemetry.py)

Per-attempt telemetry transport for coding-agent dispatch loops (FEAT-554).

These models travel from `LLMCodeDispatcher` to the bound session host through
an explicit hook, NOT through a `dispatch.completed` payload: that path copies
only seven whitelisted scalars into the closed `DispatchCompleted` model and
swallows validation failures by design (`dispatchers/_shared.py:118-124`), so
extra keys would be dropped in silence (spec §10 R3).

## Class `AttemptTelemetry`

Terminal telemetry for ONE dispatch attempt — success, failure or salvage.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `resolved_model` | `str` |  |  |
| `turns` | `int` |  |  |
| `terminal` | `Literal['completed', 'failed', 'salvaged']` | `'completed'` |  |
| `error_class` | `str` |  |  |
| `provider_input_tokens` | `Optional[int]` |  |  |
| `provider_output_tokens` | `Optional[int]` |  |  |
| `turn_series` | `List[TurnUsage]` |  |  |
| `turns_with_unknown_usage` | `int` |  |  |
| `budget_report` | `Optional[Dict[str, Any]]` | `None` | `BudgetReport.model_dump()` when an observational ledger was bound, else None. |
| `total_cost_usd` | `Optional[float]` |  | Terminal cost of this attempt; ``None`` when unknown — never ``0.0`` for unknown (FEAT-966). |
| `cost_source` | `CostSource` | `'unavailable'` |  |
| `cost_coverage` | `CostCoverage` | `'unknown'` |  |

## Attribute `CostCoverage`

What an attempt's cost covers. ``total_reported`` only where the provider documents that scope (FEAT-966).

## Attribute `CostSource`

Where an attempt's cost came from. ``mixed`` only appears in seat aggregates (FEAT-966).

## Attribute `MAX_TURN_SERIES`

Every turn a loop can possibly produce.

`LLMCodeDispatchProfile.max_turns` is capped at 100 (verified:
parrot/flows/dev_loop/models/llm.py:23) plus the one post-loop salvage call
(verified: parrot/flows/dev_loop/dispatchers/llm.py:552). Sized to never
truncate a real series rather than as a size heuristic; the persisted line
budget in `sdd_coder/telemetry.py` is sized to fit it.

Type: `int`

## Class `TurnUsage`

One turn's reported usage inside a coding-agent loop.

Token fields are nullable because `_extract_usage` returns ``None`` when a
provider reports no usage for a round (verified:
parrot/flows/dev_loop/dispatchers/llm.py:1089) and the loop continues. A
``None`` here is a KNOWN GAP, never a zero: it is counted in
`AttemptTelemetry.turns_with_unknown_usage` and makes the attempt
ineligible as a calibration sample (spec §10 R5-R6).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `round_number` | `int` |  |  |
| `input_tokens` | `Optional[int]` |  |  |
| `output_tokens` | `Optional[int]` |  |  |
