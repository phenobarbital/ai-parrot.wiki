# parrot.semantic.errors

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-semantic/src/parrot/semantic/errors.py)

Semantic-layer exception hierarchy (spec §3 Module 2).

## Class `SemanticAccessError`

Denied access to a semantic model, member, or resource.

## Class `SemanticError`

Base for all semantic-layer errors.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  | Stable machine-readable error code. |
| `message` | `str` | `''` | Human-readable message without SQL or subject values. |
| `details` | `dict[str, Any] \| None` | `None` | Extra structured context such as suggestions or an audit ID. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `details` | `dict[str, Any]` |  |

## Class `SemanticExecutionError`

Database execution failure whose details identify an audit entry.

## Class `SemanticPolicyError`

Invalid model or policy definition.

## Class `SemanticResultError`

Unknown, foreign, expired, or stale result handle.

## Class `SemanticValidationError`

Malformed or unsatisfiable semantic query.
