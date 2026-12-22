# navrules.environment

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/navrules/src/navrules/environment.py)

Evaluation environment: temporal/ambient context shared by every rule.

Ported 1:1 from nav-rewards ``rewards/env/env.py`` (field names preserved so
existing condition definitions keep working), reimplemented as a stdlib
dataclass to keep the package dependency-free and construction cheap — a
payrate clock-out flow creates one Environment per event.

## Class `Environment`

Environment context for rule evaluation.

All temporal fields are auto-computed from ``timestamp`` during
initialization.  Only ``timestamp``, ``connection``, ``cache`` and
``extra`` are caller-supplied.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `timestamp` | `datetime` | `utcnow()` |  |
| `connection` | `Optional[Any]` | `None` |  |
| `cache` | `Optional[Any]` | `None` |  |
| `extra` | `dict[str, Any]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `timestamp` | `datetime` | `field(default_factory=utcnow)` | Seed datetime every derived field is computed from. |
| `connection` | `Optional[Any]` | `None` | Optional resource (e.g. a DB pool) exposed to rules. |
| `cache` | `Optional[Any]` | `None` | Optional cache client (e.g. Redis) exposed to rules. |
| `extra` | `dict[str, Any]` | `field(default_factory=dict)` | Free-form ambient values (site, tz name, business flags...). |
| `curtime` | `Optional[time]` | `field(init=False, default=None)` |  |
| `dow` | `int` | `field(init=False, default=0)` |  |
| `day_of_week` | `str` | `field(init=False, default='')` |  |
| `day` | `str` | `field(init=False, default='')` |  |
| `hour` | `int` | `field(init=False, default=0)` |  |
| `curdate` | `Optional[date]` | `field(init=False, default=None)` |  |
| `month` | `int` | `field(init=False, default=0)` |  |
| `month_name` | `str` | `field(init=False, default='')` |  |
| `year` | `int` | `field(init=False, default=0)` |  |
| `day_period` | `Literal['morning', 'noon', 'afternoon', 'evening', 'night']` | `field(init=False, default='morning')` |  |
| `is_business_hours` | `bool` | `field(init=False, default=False)` |  |
| `is_weekend` | `bool` | `field(init=False, default=False)` |  |
| `is_weekday` | `bool` | `field(init=False, default=True)` |  |
| `quarter` | `Literal['Q1', 'Q2', 'Q3', 'Q4']` | `field(init=False, default='Q1')` |  |
| `season` | `Literal['spring', 'summer', 'fall', 'winter']` | `field(init=False, default='winter')` |  |
| `week_of_year` | `int` | `field(init=False, default=1)` |  |
| `days_until_weekend` | `int` | `field(init=False, default=0)` |  |
| `days_since_weekend` | `int` | `field(init=False, default=0)` |  |
| `is_month_start` | `bool` | `field(init=False, default=False)` |  |
| `is_month_end` | `bool` | `field(init=False, default=False)` |  |
| `is_quarter_end` | `bool` | `field(init=False, default=False)` |  |
| `is_year_end` | `bool` | `field(init=False, default=False)` |  |
| `days_in_current_month` | `int` | `field(init=False, default=30)` |  |
| `business_days_in_month` | `int` | `field(init=False, default=0)` |  |
| `business_days_remaining` | `int` | `field(init=False, default=0)` |  |
| `is_holiday_season` | `bool` | `field(init=False, default=False)` |  |
| `is_summer_season` | `bool` | `field(init=False, default=False)` |  |
| `week_position` | `Literal['first', 'second', 'third', 'fourth', 'last']` | `field(init=False, default='first')` |  |
| `is_pay_period` | `bool` | `field(init=False, default=False)` |  |
| `timezone_name` | `str` | `field(init=False, default='UTC')` |  |

### Method `Environment.at`

Build an Environment at a given instant.

`at(timestamp: datetime, tz: Optional[tzinfo] = None, **resources: Any) -> 'Environment'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `timestamp` | `datetime` |  | The instant to evaluate at (e.g. a clock-out time). |
| `tz` | `Optional[tzinfo]` | `None` | If given, ``timestamp`` is converted to this timezone before derived fields are computed (naive timestamps are assumed UTC). |
| `**resources` | `Any` | `{}` | ``connection``, ``cache`` and/or ``extra`` values. |

Returns: `'Environment'` — A fully computed Environment.

### Method `Environment.get`

`get(key: str, default: Any = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `default` | `Any` | `None` |  |

Returns: `Any`

### Method `Environment.is_milestone_day`

Check if today is a milestone day (1st, 15th, last day).

`is_milestone_day() -> bool`

Returns: `bool`

### Method `Environment.is_mid_week`

Check if today is mid-week (Tue, Wed, Thu).

`is_mid_week() -> bool`

Returns: `bool`

### Method `Environment.is_week_start`

Check if today is start of work week (Monday).

`is_week_start() -> bool`

Returns: `bool`

### Method `Environment.is_week_end`

Check if today is end of work week (Friday).

`is_week_end() -> bool`

Returns: `bool`

### Method `Environment.get_work_intensity`

Get subjective work intensity based on day and time.

`get_work_intensity() -> Literal['low', 'medium', 'high']`

Returns: `Literal['low', 'medium', 'high']`

### Method `Environment.get_reward_timing_score`

Get a score (1-10) indicating how good the timing is for awards.

`get_reward_timing_score() -> int`

Returns: `int`

### Method `Environment.to_dict`

Serializable view of every derived field, for rule evaluation.

Unlike the historical rewards implementation, this includes ALL
computed fields (dow, day, curdate, curtime included) so declarative
conditions can reference any of them.  ``extra`` values are merged in
(computed fields win on collision).

`to_dict() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Function `utcnow`

Return the current UTC datetime (timezone-aware).

`utcnow() -> datetime`

Returns: `datetime`
