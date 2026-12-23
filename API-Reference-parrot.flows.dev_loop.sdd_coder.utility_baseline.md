# parrot.flows.dev_loop.sdd_coder.utility_baseline

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/utility_baseline.py)

Measured worker usage that funds paid log condensation (FEAT-1048 M2).

The file is `<main checkout>/.parrot/utility-baselines/<feature_id>.json`. It authorizes spend, so it
lives outside every path a worker sandbox may write: the host operator produces it with
`python scripts/sdd/token_audit.py baseline`.

## Class `UtilityBaseline`

Measured usage that funds paid condensation for one feature.

`baseline` is the local worker usage that delegation avoids, `overhead` the worst-case worker usage
of delegating one action and `fallback` the full local work when the call fails. Only ``worker`` rows
count. Stored costs are not accepted: every row is repriced.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `Literal[1]` |  |  |
| `feature` | `str` |  |  |
| `comparable` | `bool` |  |  |
| `baseline` | `List[UtilityUsageRow]` |  |  |
| `overhead` | `List[UtilityUsageRow]` |  |  |
| `fallback` | `List[UtilityUsageRow]` |  |  |

## Class `UtilityUsageRow`

Measured token categories of one provider/model; `None` marks an incomplete measurement.

For ``anthropic`` rows `input_tokens` is the uncached input as that API reports it; every other
provider reports an input that already includes cache reads.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `role` | `Literal['worker', 'coder_subagent']` |  |  |
| `provider` | `str` |  |  |
| `model` | `str` |  |  |
| `input_tokens` | `Optional[int]` | `None` |  |
| `output_tokens` | `Optional[int]` | `None` |  |
| `cache_read_tokens` | `Optional[int]` | `None` |  |
| `cache_creation_tokens` | `Optional[int]` | `None` |  |

## Alias `resolve_main_checkout`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.telemetry.resolve_main_checkout`](API-Reference-parrot.flows.dev_loop.sdd_coder.telemetry).

## Function `resolve_utility_baseline_dir`

Return the baseline folder of the main checkout, or `None` when it cannot be trusted.

A folder under the worktree base path is refused: every worker may write there.

`resolve_utility_baseline_dir(worktree_base_path: str) -> Optional[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `worktree_base_path` | `str` |  |  |

Returns: `Optional[Path]`
