# parrot_formdesigner.extractors.yaml

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/parrot-formdesigner/src/parrot_formdesigner/extractors/yaml.py)

YAML extractor for FormSchema generation.

Parses YAML form definitions into FormSchema instances. Supports both the
legacy format (used by existing form YAML files) and the new format with
full i18n, constraints, and dependency rules.

Uses yaml_rs (Rust) when available, falls back to PyYAML.

## Alias `ConditionOperator`

Re-exported from [`parrot_formdesigner.core.constraints.ConditionOperator`](API-Reference-parrot_formdesigner.core.constraints).

## Alias `DependencyOperation`

Re-exported from [`parrot_formdesigner.core.constraints.DependencyOperation`](API-Reference-parrot_formdesigner.core.constraints).

## Alias `DependencyRule`

Re-exported from [`parrot_formdesigner.core.constraints.DependencyRule`](API-Reference-parrot_formdesigner.core.constraints).

## Alias `EntityRef`

Re-exported from [`parrot_formdesigner.core.relations.EntityRef`](API-Reference-parrot_formdesigner.core.relations).

## Alias `FieldCondition`

Re-exported from [`parrot_formdesigner.core.constraints.FieldCondition`](API-Reference-parrot_formdesigner.core.constraints).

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

## Alias `LocalizedString`

Re-exported from [`parrot_formdesigner.core.types.LocalizedString`](API-Reference-parrot_formdesigner.core.types).

## Alias `PostDependency`

Re-exported from [`parrot_formdesigner.core.constraints.PostDependency`](API-Reference-parrot_formdesigner.core.constraints).

## Alias `RelationSpec`

Re-exported from [`parrot_formdesigner.core.relations.RelationSpec`](API-Reference-parrot_formdesigner.core.relations).

## Alias `SubmitAction`

Re-exported from [`parrot_formdesigner.core.schema.SubmitAction`](API-Reference-parrot_formdesigner.core.schema).

## Attribute `YAMLExtractor`

## Class `YamlExtractor`

Parses YAML form definitions into FormSchema instances.

Supports two YAML formats:

Legacy format (backward compatible):
    - Fields use ``name`` and ``type`` keys
    - Validation rules use legacy names (min_length, max_length, etc.)
    - FieldType values use old names (choice, multichoice, toggle, textarea)
    - Section-level ``name`` and ``title`` keys

### Method `YamlExtractor.extract`

Parse YAML string content into a FormSchema.

Alias for extract_from_string for API consistency.

`extract(content: str) -> FormSchema`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  | YAML string to parse. |

Returns: `FormSchema` — FormSchema representing the parsed YAML.

### Method `YamlExtractor.extract_from_string`

Parse YAML string content into a FormSchema.

`extract_from_string(content: str) -> FormSchema`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  | YAML string to parse. |

Returns: `FormSchema` — FormSchema representing the parsed YAML.

Raises:

- `ImportError` — If no YAML parser is available.
- `ValueError` — If the YAML content is invalid or missing required fields.

### Method `YamlExtractor.extract_from_file`

Load and parse a YAML form definition file.

`extract_from_file(path: str | Path) -> FormSchema`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str \| Path` |  | Path to the YAML file. |

Returns: `FormSchema` — FormSchema representing the parsed YAML.

Raises:

- `FileNotFoundError` — If the path does not exist.
- `ImportError` — If no YAML parser is available.

## Alias `resolve_rule_references`

Re-exported from [`parrot_formdesigner.core.resolution.resolve_rule_references`](API-Reference-parrot_formdesigner.core.resolution).

## Attribute `yaml_loads`
