# parrot.semantic.ossie

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-semantic/src/parrot/semantic/ossie.py)

Apache Ossie 0.1.1 detection and validation against the vendored JSON Schema.

## Attribute `OSSIE_SPEC_VERSION`

## Alias `SemanticPolicyError`

Re-exported from [`parrot.semantic.errors.SemanticPolicyError`](API-Reference-parrot.semantic.errors).

## Function `is_ossie_document`

Return whether a document declares an Apache Ossie specification version.

`is_ossie_document(doc: dict) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `dict` |  |  |

Returns: `bool`

## Function `validate_ossie_document`

Validate a document against the vendored Apache Ossie 0.1.1 schema.

`validate_ossie_document(doc: dict) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `dict` |  | Parsed JSON or YAML document to validate. |

Raises:

- `SemanticPolicyError` — If the declared version does not match 0.1.1 or
the document does not conform to the schema.
