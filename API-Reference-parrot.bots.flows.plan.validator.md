# parrot.bots.flows.plan.validator

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/flows/plan/validator.py)

Static validation of an ExecutionPlan against a live ToolManager.

The point of the planner/executor split is that a bad plan fails *before* any
tool runs. Pydantic already enforces the plan's internal consistency (ids,
cycles, declared dependencies, key collisions); this module adds everything
that needs the runtime environment:

* every ``tool`` name is registered
* declared ``args`` fit the tool's ``args_schema`` (required keys present, no
  unknown keys) — shape only, since placeholder strings resolve to other
  types at run time
* every ``when`` expression compiles
* every ``select`` / facet path parses
* guards only reference facets some upstream node actually publishes

That last check matters more than it looks: ``CELPredicateEvaluator`` is
fail-safe, so a typo in a facet name evaluates to ``False`` and silently
skips the node. Catching it here turns a silent no-op into a loud error.

## Class `PlanValidationError`

Raised when a plan cannot be executed as written.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issues` | `Sequence[ValidationIssue]` |  |  |

## Class `ValidationIssue`

A single validation finding.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `Optional[str]` |  |  |
| `code` | `str` |  |  |
| `message` | `str` |  |  |
| `severity` | `str` | `'error'` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `Optional[str]` |  | The offending node, or ``None`` for plan-level issues. |
| `code` | `str` |  | Stable machine-readable identifier. |
| `message` | `str` |  | Human-readable explanation, phrased so a planner model can correct the plan from it directly. |
| `severity` | `str` | `'error'` | ``error`` blocks execution; ``warning`` does not. |

## Class `ValidationReport`

Aggregated validation result.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issues` | `List[ValidationIssue]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `issues` | `List[ValidationIssue]` | `field(default_factory=list)` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `errors` | `List[ValidationIssue]` | Blocking issues. |
| `warnings` | `List[ValidationIssue]` | Non-blocking issues. |
| `ok` | `bool` | ``True`` when nothing blocks execution. |

### Method `ValidationReport.raise_for_errors`

Raise :class:`PlanValidationError` when blocking issues exist.

`raise_for_errors() -> None`

## Function `validate_plan`

Validate ``plan`` and return every issue found.

All checks run before returning — a planner model gets the complete list
to fix in one pass instead of one error per round trip.

`validate_plan(plan: ExecutionPlan, tool_manager: Optional[ToolManagerLike] = None, *, check_guards: bool = True, delegates: Optional[Sequence[Any]] = None, allow_delegate_side_effects: bool = False) -> ValidationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `ExecutionPlan` |  | The plan to validate. Already structurally valid (Pydantic). |
| `tool_manager` | `Optional[ToolManagerLike]` | `None` | Live manager used to resolve tool names and schemas. When ``None``, tool checks are skipped and reported as warnings. |
| `check_guards` | `bool` | `True` | Compile ``when`` expressions. Disable only where ``cel-python`` is unavailable. |
| `delegates` | `Optional[Sequence[Any]]` | `None` | Ordered ToolCallDelegate chain; the first delegate sets the maximum number of tools for a delegate node. |
| `allow_delegate_side_effects` | `bool` | `False` | Host policy for non-safe delegate tools; plan text alone cannot grant this permission. |

Returns: `ValidationReport` — class:`ValidationReport`; call ``raise_for_errors()`` to enforce.
