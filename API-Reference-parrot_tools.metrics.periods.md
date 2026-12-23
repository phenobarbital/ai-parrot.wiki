# parrot_tools.metrics.periods

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/metrics/periods.py)

Period presets → concrete date windows (spec §7 'Period resolution', binding).

## Function `comparison_period`

previous_period → same length right before; same_period_last_year → shifted one year; none → ``None``.

`comparison_period(period: ResolvedPeriod, policy: ComparisonPolicy) -> ResolvedPeriod | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `period` | `ResolvedPeriod` |  |  |
| `policy` | `ComparisonPolicy` |  |  |

Returns: `ResolvedPeriod | None`

## Function `resolve_period`

Concrete inclusive ``start``/``end`` for ``preset``; ``udf_keywords`` only for expressible presets.

`resolve_period(preset: PeriodPreset, *, today: date | None = None, grain: Grain = 'month', single_placeholder: bool = False) -> ResolvedPeriod`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `preset` | `PeriodPreset` |  |  |
| `today` | `date \| None` | `None` |  |
| `grain` | `Grain` | `'month'` |  |
| `single_placeholder` | `bool` | `False` |  |

Returns: `ResolvedPeriod`

## Function `series_buckets`

Sorted bucket start dates covering ``period`` at ``grain`` (zero-fill skeleton for KPICard ``series``).

`series_buckets(period: ResolvedPeriod, grain: Grain) -> list[date]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `period` | `ResolvedPeriod` |  |  |
| `grain` | `Grain` |  |  |

Returns: `list[date]`
