# parrot_formdesigner.extractors.pydantic

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/parrot-formdesigner/src/parrot_formdesigner/extractors/pydantic.py)

Pydantic model extractor for FormSchema generation.

Introspects Pydantic v2 BaseModel classes and produces FormSchema instances.
Supports type mapping, Optional/Literal/Enum handling, nested models,
list types, and Field() metadata extraction.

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

## Class `PydanticExtractor`

Extracts FormSchema from Pydantic v2 BaseModel classes.

Introspects model fields using Pydantic v2's model_fields API and
maps Python type annotations to FormField/FieldType values.

Supported mappings:
- str -> TEXT
- int -> INTEGER
- float -> NUMBER
- bool -> BOOLEAN
- datetime.datetime -> DATETIME
- datetime.date -> DATE
- datetime.time -> TIME
- Optional[T] -> required=False, type of T
- Literal["a", "b"] -> SELECT with options
- Enum subclass -> SELECT with enum values
- nested BaseModel -> GROUP with children
- list[T] -> ARRAY with item_template

### Method `PydanticExtractor.extract`

Introspect a Pydantic model and produce a FormSchema.

`extract(model: type[BaseModel], *, form_id: str | None = None, title: str | None = None, locale: str = 'en') -> FormSchema`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `type[BaseModel]` |  | Pydantic BaseModel subclass to introspect. |
| `form_id` | `str \| None` | `None` | Optional form identifier. Defaults to lowercase model name. |
| `title` | `str \| None` | `None` | Optional form title. Defaults to CamelCase-to-Title conversion. |
| `locale` | `str` | `'en'` | Locale for generated labels. |

Returns: `FormSchema` — FormSchema representing the model's fields.

## Alias `resolve_rule_references`

Re-exported from [`parrot_formdesigner.core.resolution.resolve_rule_references`](API-Reference-parrot_formdesigner.core.resolution).
