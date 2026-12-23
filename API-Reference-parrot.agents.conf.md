# parrot.agents.conf

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/agents/conf.py)

Configuration constants for the Obsidian / Fireflies agent family.

Every setting the :class:`~parrot.agents.obsidian.FirefliesObsidianAgent`
family reads from the environment is resolved here, once, at import time.
Two reasons for import-time resolution rather than lazy lookups:

- ``@schedule`` evaluates its arguments at *decoration* time, so the cron
  trigger values must already be plain module-level constants.
- A single module makes the deployment surface of these agents greppable —
  every knob is one ``rtk grep FIREFLIES_WIKI`` away.

All values go through ``navconfig.config``'s typed accessors
(``getint`` / ``getboolean`` / ``getlist``), which already handle the
missing-value fallback and the string→type coercion, so no hand-rolled
``_int_env``-style helpers are needed.

Note on ``getboolean``: navconfig raises ``ValueError`` on a value that is
not a recognised truth string. That is deliberate here — a typo in a
boolean flag is a deployment error worth failing loudly on, not something
to silently paper over with the default.

## Attribute `AUDIO_NOTES_FOLDER`

Type: `str`

## Attribute `AUDIO_NOTES_WIKI_NAME`

Type: `str`

## Attribute `AUDIO_NOTES_WIKI_STORAGE_DIR`

Type: `str`

## Attribute `FIREFLIES_RECHECK_DAYS`

Type: `int`

## Attribute `FIREFLIES_REGISTRY_DIR`

Type: `str`

## Attribute `FIREFLIES_SYNC_OVERLAP_DAYS`

Type: `int`

## Attribute `FIREFLIES_WIKI_ANALYSIS_LIMIT`

Type: `int`

## Attribute `FIREFLIES_WIKI_DAILY_RECIPIENTS`

Type: `List[str]`

## Attribute `FIREFLIES_WIKI_DAILY_WINDOW_DAYS`

Type: `int`

## Attribute `FIREFLIES_WIKI_DEFAULT_LLM`

Type: `str`

## Attribute `FIREFLIES_WIKI_DIGEST_HOUR`

Type: `int`

## Attribute `FIREFLIES_WIKI_DIGEST_MINUTE`

Type: `int`

## Attribute `FIREFLIES_WIKI_EXTRACT_ENTITIES`

Type: `bool`

## Attribute `FIREFLIES_WIKI_LLM`

Type: `str`

## Attribute `FIREFLIES_WIKI_NAME`

Type: `str`

## Attribute `FIREFLIES_WIKI_STORAGE_DIR`

Type: `str`

## Attribute `FIREFLIES_WIKI_SYNC_HOUR`

Type: `int`

## Attribute `FIREFLIES_WIKI_SYNC_LIMIT`

Type: `int`

## Attribute `FIREFLIES_WIKI_SYNC_MINUTE`

Type: `int`

## Attribute `FIREFLIES_WIKI_TZ`

Type: `str`

## Attribute `FIREFLIES_WIKI_WEEKLY_DAY`

Type: `str`

## Attribute `FIREFLIES_WIKI_WEEKLY_HOUR`

Type: `int`

## Attribute `FIREFLIES_WIKI_WEEKLY_MINUTE`

Type: `int`

## Attribute `FIREFLIES_WIKI_WEEKLY_RECIPIENTS`

Type: `List[str]`

## Attribute `FIREFLIES_WIKI_WEEKLY_WINDOW_DAYS`

Type: `int`

## Attribute `WIKI_MODEL`

Type: `str`

## Function `schedule_tzinfo`

Resolve :data:`FIREFLIES_WIKI_TZ` to a tzinfo, falling back to UTC.

The digest windows must be computed in the SAME timezone the cron
triggers fire in. Computing "today" in UTC while the job fires at
08:00 Asia/Tokyo would select the previous day's meetings — the
window would be silently shifted by one day.

`schedule_tzinfo() -> timezone | ZoneInfo`

Returns: `timezone | ZoneInfo` — A ``ZoneInfo`` for :data:`FIREFLIES_WIKI_TZ`, or ``timezone.utc`` when the name is unknown (missing tzdata, typo).
