# parrot.semantic.loader

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-semantic/src/parrot/semantic/loader.py)

Own-format and Ossie loader into the typed semantic graph.

## Alias `Dimension`

Re-exported from [`parrot.semantic.model.Dimension`](API-Reference-parrot.semantic.model).

## Class `LoadedModel`

Model with resolved graph, policy and deterministic version digests.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `model` | `SemanticModel` |  |  |
| `related_models` | `dict[str, SemanticModel]` |  |  |
| `policy` | `ModelPolicy` |  |  |
| `members` | `list[ModelMember]` |  |  |
| `schema` | `PhysicalSchema` |  |  |
| `model_digest` | `str` |  |  |
| `policy_digest` | `str` |  |  |
| `compiler_version` | `str` |  |  |

## Alias `Metric`

Re-exported from [`parrot.semantic.model.Metric`](API-Reference-parrot.semantic.model).

## Alias `ModelMember`

Re-exported from [`parrot.semantic.models.ModelMember`](API-Reference-parrot.semantic.models).

## Alias `ModelPolicy`

Re-exported from [`parrot.semantic.policy.ModelPolicy`](API-Reference-parrot.semantic.policy).

## Class `PhysicalSchema`

Qualified physical columns and types for AST qualification.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `str` |  |  |
| `tables` | `dict[str, dict[str, str]]` |  |  |

### Method `PhysicalSchema.sqlglot_schema`

Return the dialect-aware nested schema accepted by sqlglot.

Table names are split only on qualification separators, preserving every
catalog, schema, and table component supplied by the model author.

`sqlglot_schema() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Alias `SemanticModel`

Re-exported from [`parrot.semantic.model.SemanticModel`](API-Reference-parrot.semantic.model).

## Class `SemanticModelLoader`

Publish an immutable, completely validated model-directory snapshot.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `models_dir` | `Path` |  |  |
| `driver` | `str` |  |  |

### Method `SemanticModelLoader.load`

Load model/policy pairs, rejecting unsupported format or bindings.

`load() -> dict[str, LoadedModel]`

Returns: `dict[str, LoadedModel]`

### Method `SemanticModelLoader.reload_if_changed`

Atomically replace the snapshot only after full validation.

`reload_if_changed() -> bool`

Returns: `bool`

## Alias `SemanticPolicyError`

Re-exported from [`parrot.semantic.errors.SemanticPolicyError`](API-Reference-parrot.semantic.errors).

## Alias `is_ossie_document`

Re-exported from [`parrot.semantic.ossie.is_ossie_document`](API-Reference-parrot.semantic.ossie).

## Alias `load_policy`

Re-exported from [`parrot.semantic.policy.load_policy`](API-Reference-parrot.semantic.policy).

## Alias `validate_model_graph`

Re-exported from [`parrot.semantic.model.validate_model_graph`](API-Reference-parrot.semantic.model).

## Alias `validate_ossie_document`

Re-exported from [`parrot.semantic.ossie.validate_ossie_document`](API-Reference-parrot.semantic.ossie).
