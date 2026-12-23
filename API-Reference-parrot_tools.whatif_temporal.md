# parrot_tools.whatif_temporal

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/whatif_temporal.py)

Monthly civil-calendar projection for declared recurring, one-time and stock values.

## Alias `MetricDefinition`

Re-exported from [`parrot_tools.whatif_models.MetricDefinition`](API-Reference-parrot_tools.whatif_models).

## Alias `TemporalConfig`

Re-exported from [`parrot_tools.whatif_models.TemporalConfig`](API-Reference-parrot_tools.whatif_models).

## Function `project_scenario`

Return entity-period base/scenario/delta data.

The calendar is monthly and half-open (``[start, end)``). Recurring values
use actual-day proration, one-time values occur in the period containing
their explicit effect date, and stocks represent the last civil day of a
period. Entity keys and temporal classifications are always explicit.

`project_scenario(base_df: pd.DataFrame, result_df: pd.DataFrame, config: TemporalConfig, metrics: list[MetricDefinition]) -> pd.DataFrame`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_df` | `pd.DataFrame` |  | Immutable baseline entities and declared temporal values. |
| `result_df` | `pd.DataFrame` |  | Materialized scenario entities and declared temporal values. |
| `config` | `TemporalConfig` |  | Monthly calendar, entity keys, validity columns and kinds. |
| `metrics` | `list[MetricDefinition]` |  | Metric declarations used for ratio recomputation and horizon aggregation by the caller. |

Returns: `pd.DataFrame` — A long dataframe with entity keys, ``period_start``, and ``<metric>_base``, ``<metric>_scenario`` and ``<metric>_delta`` columns.

Raises:

- `ValueError` — If dates, keys, values, classifications or ratio
components are ambiguous or invalid.
