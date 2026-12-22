# parrot_formdesigner.extractors.jsonschema

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/extractors/jsonschema.py)

JSON Schema extractor for FormSchema generation.

Converts standard JSON Schema dicts into FormSchema instances.
Supports type mapping, constraint extraction, $ref resolution,
format keywords, enum conversion, and oneOf/anyOf union types.

## Alias `DependencyRule`

Re-exported from [`parrot_formdesigner.core.constraints.DependencyRule`](API-Reference-parrot_formdesigner.core.constraints).

## Alias `EntityRef`

Re-exported from [`parrot_formdesigner.core.relations.EntityRef`](API-Reference-parrot_formdesigner.core.relations).

## Alias `FieldConstraints`

Re-exported from [`parrot_formdesigner.core.constraints.FieldConstraints`](API-Reference-parrot_formdesigner.core.constraints).

## Alias `FieldOption`

Re-exported from [`parrot_formdesigner.core.options.FieldOption`](API-Reference-parrot_formdesigner.core.options).

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](API-Reference-parrot_formdesigner.core.types).

## Alias `FormField`

Re-exported from [`parrot_formdesigner.core.schema.FormField`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSchema`

Re-exported from [`parrot_formdesigner.core.schema.FormSchema`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSection`

Re-exported from [`parrot_formdesigner.core.schema.FormSection`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormSubsection`

Re-exported from [`parrot_formdesigner.core.schema.FormSubsection`](API-Reference-parrot_formdesigner.core.schema).

## Attribute `JSONSchemaExtractor`

## Class `JsonSchemaExtractor`

Converts JSON Schema dicts into FormSchema instances.

Supports:
- JSON Schema type mapping (string/number/integer/boolean/array/object)
- JSON Schema format mapping (email/uri/date/date-time/time)
- Constraint extraction (minLength, maxLength, minimum, maximum, pattern)
- $ref and $defs/$definitions resolution
- enum values as SELECT options
- required array for field requiredness
- oneOf/anyOf union types (first non-null type wins)
- Nested object properties as GROUP fields

### Method `JsonSchemaExtractor.extract`

Convert a JSON Schema dict into a FormSchema.

`extract(schema: dict[str, Any], *, form_id: str | None = None, title: str | None = None) -> FormSchema`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `dict[str, Any]` |  | JSON Schema dict (OpenAPI-compatible, Pydantic output, etc.). |
| `form_id` | `str \| None` | `None` | Optional form ID. Defaults to "form". |
| `title` | `str \| None` | `None` | Optional form title. Defaults to schema title or "Form". |

Returns: `FormSchema` — FormSchema representing the JSON Schema structure.

## Alias `OptionsSource`

Re-exported from [`parrot_formdesigner.core.options.OptionsSource`](API-Reference-parrot_formdesigner.core.options).

## Alias `PostDependency`

Re-exported from [`parrot_formdesigner.core.constraints.PostDependency`](API-Reference-parrot_formdesigner.core.constraints).

## Alias `RelationSpec`

Re-exported from [`parrot_formdesigner.core.relations.RelationSpec`](API-Reference-parrot_formdesigner.core.relations).

## Attribute `logger`

## Alias `resolve_rule_references`

Re-exported from [`parrot_formdesigner.core.resolution.resolve_rule_references`](API-Reference-parrot_formdesigner.core.resolution).
