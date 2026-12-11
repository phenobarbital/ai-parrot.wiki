# parrot.cli.wizard

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/cli/wizard.py)

Generic Pydantic-model to interactive-wizard engine.

Introspects ``model_fields`` on any Pydantic v2 ``BaseModel`` and generates
an interactive terminal form using ``prompt_toolkit`` for async input and
``Rich`` for rendering. Supports scalar types (str, int, float, bool),
``Literal`` choices, ``Optional`` fields, nested ``BaseModel`` sub-forms,
``List[...]`` with "add another?" loops (including discriminated unions),
and ``@path`` file input that inlines file contents or parses YAML/JSON.

## Class `PydanticWizard`

Model-agnostic interactive form engine driven by pydantic v2 metadata.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Type[BaseModel]` |  |  |
| `config` | `Optional[WizardConfig]` | `None` |  |
| `console` | `Optional[Console]` | `None` |  |
| `session` | `Optional[PromptSession]` | `None` |  |

### Method `PydanticWizard.collect`

Prompt field-by-field; loop on ValidationError; return validated model.

`collect(*, initial: Optional[Dict[str, Any]] = None) -> BaseModel`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `initial` | `Optional[Dict[str, Any]]` | `None` |  |

Returns: `BaseModel`

### Method `PydanticWizard.render_summary`

Render a Rich summary of the collected model.

`render_summary(instance: BaseModel) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `instance` | `BaseModel` |  |  |

## Class `WizardConfig`

Configuration for wizard behaviour.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `overrides` | `Dict[str, WizardFieldOverride]` |  |  |
| `allow_file_input` | `bool` | `True` |  |

## Class `WizardFieldOverride`

Per-field presentation override.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `Optional[str]` | `None` |  |
| `hide` | `bool` | `False` |  |
| `file_loadable` | `bool` | `False` |  |
