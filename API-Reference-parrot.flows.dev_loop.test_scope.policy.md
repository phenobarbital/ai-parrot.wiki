# parrot.flows.dev_loop.test_scope.policy

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/flows/dev_loop/test_scope/policy.py)

Tier policy for the test-scope kernel (FEAT-563). Stdlib only — data, not logic.

## Attribute `AGENT_FLAGS`

Type: `tuple[str, ...]`

## Attribute `AGENT_MARKER_EXPRESSION`

Type: `str`

## Attribute `CORE_PATHS`

Type: `tuple[str, ...]`

## Attribute `DEFAULT_CORE_FANIN_THRESHOLD`

Type: `int`

## Attribute `DEFAULT_IMPACT_CAP`

Type: `int`

## Attribute `DEFAULT_IMPACT_DEPTH`

Type: `int`

## Class `ScopePolicy`

Per-tier knobs; defaults are the module constants above.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `impact_cap` | `int` | `DEFAULT_IMPACT_CAP` |  |
| `impact_depth` | `int` | `DEFAULT_IMPACT_DEPTH` |  |
| `core_fanin_threshold` | `int` | `DEFAULT_CORE_FANIN_THRESHOLD` |  |
| `core_paths` | `tuple[str, ...]` | `CORE_PATHS` |  |
| `xdist_safe` | `frozenset[str]` | `XDIST_SAFE_DISTRIBUTIONS` |  |
| `escalate_foreign_dists` | `bool` | `False` |  |
| `marker_expression` | `str` | `AGENT_MARKER_EXPRESSION` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `impact_cap` | `int` | `DEFAULT_IMPACT_CAP` |  |
| `impact_depth` | `int` | `DEFAULT_IMPACT_DEPTH` |  |
| `core_fanin_threshold` | `int` | `DEFAULT_CORE_FANIN_THRESHOLD` |  |
| `core_paths` | `tuple[str, ...]` | `CORE_PATHS` |  |
| `xdist_safe` | `frozenset[str]` | `XDIST_SAFE_DISTRIBUTIONS` |  |
| `escalate_foreign_dists` | `bool` | `False` | Allow a cap-only escalation into a distribution owning none of the changed files.  ``False`` (the default, FEAT-618) skips such an escalation and records it in ``ScopePlan.notes`` instead of contributing the distribution's whole suite, so a merge-tier verdict cannot absorb an unrelated package's failing baseline. A distribution reached by :func:`detect_core` is unaffected — it is escalated for a reason this flag does not override. ``True`` restores the pre-FEAT-618 behaviour. |
| `marker_expression` | `str` | `AGENT_MARKER_EXPRESSION` |  |

## Attribute `TIERS`

Type: `tuple[str, ...]`

## Attribute `XDIST_SAFE_DISTRIBUTIONS`

Type: `frozenset[str]`
