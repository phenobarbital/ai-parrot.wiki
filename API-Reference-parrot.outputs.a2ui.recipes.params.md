# parrot.outputs.a2ui.recipes.params

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/recipes/params.py)

Plain ``{param}`` substitution and built-in relative-date resolvers (Module 1, FEAT-324).

Deliberately NOT a Jinja/expression engine: only exact ``{name}`` placeholders
are replaced from a validated dict. Unknown placeholders and undeclared
override params both raise — this is the typo-protection acceptance
criterion (spec §5).

Core-side, dependency-free (spec G8): stdlib only (``re``, ``datetime``,
``zoneinfo``).

## Function `resolve_date`

Resolve a built-in relative-date resolver name to a literal string value.

`resolve_date(resolver: str, *, tz: str = 'UTC', now: datetime | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolver` | `str` |  | One of ``"current_month"``, ``"previous_month"``, ``"today"``, ``"yesterday"``, ``"first_of_month"``. |
| `tz` | `str` | `'UTC'` | IANA timezone name used to compute "now" (default ``"UTC"``). |
| `now` | `datetime \| None` | `None` | Injectable current time for deterministic testing; defaults to ``datetime.now(tz)``. |

Returns: `str` — ``"YYYY-MM"`` for month resolvers, ``"YYYY-MM-DD"`` for day resolvers.

Raises:

- `ValueError` — If ``resolver`` is not a recognized built-in resolver name.

## Function `resolve_params`

Resolve a recipe's declared parameters to their final string values.

Precedence: an override wins over the declared default. Defaults that name
a built-in resolver (see :data:`DATE_RESOLVERS`) are resolved via
:func:`resolve_date`; overrides are never resolver names — always taken
literally (an operator supplying an override is choosing an exact value).

`resolve_params(declared: list[RecipeParam], overrides: dict[str, Any] | None = None, *, tz: str = 'UTC', now: datetime | None = None) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `declared` | `list[RecipeParam]` |  | The recipe's declared :class:`RecipeParam` list. |
| `overrides` | `dict[str, Any] \| None` | `None` | Caller-supplied override values, keyed by param name. |
| `tz` | `str` | `'UTC'` | IANA timezone name for resolver evaluation (default ``"UTC"``). |
| `now` | `datetime \| None` | `None` | Injectable current time for deterministic testing. |

Returns: `dict[str, str]` — A flat ``{name: value}`` dict, one entry per declared param.

Raises:

- `ValueError` — If ``overrides`` contains a name not present in ``declared``
(undeclared override / typo protection).

## Function `substitute`

Substitute exact ``{name}`` placeholders in ``template`` from ``values``.

Non-eval by design: only literal placeholder replacement, never expression
evaluation. Every placeholder found in ``template`` must have a matching
key in ``values``.

`substitute(template: str, values: dict[str, str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `template` | `str` |  | A string possibly containing ``{name}`` placeholders. |
| `values` | `dict[str, str]` |  | Resolved parameter values, keyed by name. |

Returns: `str` — ``template`` with every placeholder replaced.

Raises:

- `ValueError` — If ``template`` contains a placeholder absent from
``values``.
