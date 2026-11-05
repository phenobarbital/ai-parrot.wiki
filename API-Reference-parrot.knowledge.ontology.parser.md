# parrot.knowledge.ontology.parser

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/ontology/parser.py)

YAML ontology file loading and validation.

## Alias `OntologyDefinition`

Re-exported from [`parrot.knowledge.ontology.schema.OntologyDefinition`](API-Reference-parrot.knowledge.ontology.schema).

## Class `OntologyParser`

Load and validate ontology YAML files against Pydantic schema models.

Usage::

    parser = OntologyParser()
    definition = parser.load(Path("ontologies/base.ontology.yaml"))

### Method `OntologyParser.load`

Load a YAML file and parse it into an OntologyDefinition.

`load(path: Path) -> OntologyDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | Path to the YAML ontology file. |

Returns: `OntologyDefinition` — Validated OntologyDefinition instance.

Raises:

- `FileNotFoundError` — If the YAML file does not exist.
- `yaml.YAMLError` — If the file contains invalid YAML syntax.
- `ValidationError` — If the YAML content does not match the schema.

### Method `OntologyParser.load_from_dict`

Parse an OntologyDefinition from an already-loaded dict.

`load_from_dict(data: dict[str, Any]) -> OntologyDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  | Dictionary representation of the ontology YAML. |

Returns: `OntologyDefinition` — Validated OntologyDefinition instance.

Raises:

- `ValidationError` — If the dict does not match the schema.

### Method `OntologyParser.load_default_base`

Load the base ontology from package-bundled defaults.

`load_default_base() -> OntologyDefinition`

Returns: `OntologyDefinition` — The base OntologyDefinition shipped with AI-Parrot.

Raises:

- `FileNotFoundError` — If the default base file is missing.

### Method `OntologyParser.get_defaults_dir`

Return the path to the package-bundled defaults directory.

`get_defaults_dir() -> Path`

Returns: `Path` — Path to the defaults/ directory within the ontology package.

## Attribute `logger`
