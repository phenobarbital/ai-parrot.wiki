# parrot.knowledge.wiki.standup.periods

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/standup/periods.py)

Pure calendar windows for deterministic brief identities.

## Alias `Period`

Re-exported from [`parrot.knowledge.wiki.standup.models.Period`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `PeriodWindow`

Re-exported from [`parrot.knowledge.wiki.standup.models.PeriodWindow`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `StandupConfig`

Re-exported from [`parrot.knowledge.wiki.project.StandupConfig`](API-Reference-parrot.knowledge.wiki.project).

## Function `window`

Compute inclusive period and horizon bounds from an already-local anchor.

`window(period: Period, anchor: date, cfg: StandupConfig) -> PeriodWindow`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `period` | `Period` |  | ``day``, ``week`` or ``month``. |
| `anchor` | `date` |  | Calendar date already resolved in the configured timezone. |
| `cfg` | `StandupConfig` |  | Standup settings (``horizon_days`` and ``week_start``). |

Returns: `PeriodWindow` — The inclusive window with stable ``brief_id``.

Raises:

- `ValueError` — If ``period`` is not supported.
