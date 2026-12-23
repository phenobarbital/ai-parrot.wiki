# parrot.bots.flows.authoring.validator

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/flows/authoring/validator.py)

Semantic validation of a blueprint against the live component catalog.

Pydantic already enforces the blueprint's internal consistency (id shape,
required-field combinations, unique ids). This module adds everything that
needs the environment:

* every ``tools``/``tool`` name exists in the catalog
* every ``agent_ref`` is a registered agent (when the engine needs one)
* every ``kind`` is available for the chosen engine
* ``config`` validates against the node type's declared config model
* transitions resolve, the graph is acyclic, and it has one entry point
* every CEL predicate compiles *and* only reads variables that exist

That last check earns its place. ``CELPredicateEvaluator`` is fail-safe: any
evaluation error returns ``False`` and logs a warning, so a predicate reading
a misspelled field never errors — the branch simply never fires, and the
workflow silently takes the wrong path. Catching it here converts a silent
behavioural bug into a loud, fixable one. This is the same reasoning behind
``parrot.bots.flows.plan.validator``, whose ``ValidationIssue`` shape is
reused verbatim so issue text can be fed straight back to a repair round.

Issue messages are written to be actionable by the model that produced the
blueprint: they name the offending node, say what was wrong, and list what
was actually available.

## Class `ValidationIssue`

A single finding.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `Optional[str]` |  |  |
| `code` | `str` |  |  |
| `message` | `str` |  |  |
| `severity` | `str` | `'error'` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `Optional[str]` |  | Offending node, or ``None`` for a workflow-level issue. |
| `code` | `str` |  | Stable machine-readable identifier. |
| `message` | `str` |  | Human-readable explanation, phrased so the authoring model can correct the blueprint directly from it. |
| `severity` | `str` | `'error'` | ``error`` blocks compilation; ``warning`` does not. |

## Class `ValidationReport`

Aggregated validation result.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issues` | `List[ValidationIssue]` | `list()` |  |
| `capability_gaps` | `List[CapabilityGap]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `issues` | `List[ValidationIssue]` | `field(default_factory=list)` |  |
| `capability_gaps` | `List[CapabilityGap]` | `field(default_factory=list)` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `errors` | `List[ValidationIssue]` | Blocking issues. |
| `warnings` | `List[ValidationIssue]` | Non-blocking issues. |
| `ok` | `bool` | ``True`` when nothing blocks compilation. |

### Method `ValidationReport.add`

Append one issue.

`add(node_id: Optional[str], code: str, message: str, severity: str = 'error') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `Optional[str]` |  |  |
| `code` | `str` |  |  |
| `message` | `str` |  |  |
| `severity` | `str` | `'error'` |  |

### Method `ValidationReport.raise_for_errors`

Raise when any blocking issue is present.

`raise_for_errors() -> None`

Raises:

- `ValueError` — With every error rendered, one per line.

## Function `validate_blueprint`

Validate ``blueprint`` against the live ``catalog``.

`validate_blueprint(blueprint: WorkflowBlueprint, catalog: ComponentCatalog) -> ValidationReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `blueprint` | `WorkflowBlueprint` |  | The assembled blueprint. |
| `catalog` | `ComponentCatalog` |  | Catalog built from the live registries. |

Returns: `ValidationReport` — A report carrying every issue and every capability gap. Callers decide whether to repair, degrade or fail.
