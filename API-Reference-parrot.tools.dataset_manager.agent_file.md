# parrot.tools.dataset_manager.agent_file

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/tools/dataset_manager/agent_file.py)

Load and merge optional agent datasets without registering tools.

## Class `AgentDatasetsFileError`

Expose only sanitized location and fixed error category.

The message is derived from the error type alone: raw Pydantic messages and
context, parser excerpts, exception text and tracebacks never reach it.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |
| `location` | `str \| None` | `None` |  |

## Function `load_agent_datasets_file`

Read datasets.yaml synchronously. Return None for absence or empty input.

The whole mapping is validated before any configuration is exposed, so a bad
sibling cannot partially register.

`load_agent_datasets_file(assets_dir: Path) -> DatasetManagerConfig | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `assets_dir` | `Path` |  | Directory that may contain a ``datasets.yaml`` file. |

Returns: `DatasetManagerConfig | None` — The validated configuration, or ``None`` when the file is missing or empty.

Raises:

- `AgentDatasetsFileError` — On an unreadable file, invalid YAML, a circular
alias, a non-mapping top level, interpolation in datasource names,
unset variables, or schema validation failure.

## Function `merge_agent_datasets`

Return the effective spec and shadowed names without mutating the input.

File datasources are appended after inline ones, excluding colliding names;
definition contexts win by name; file scalar flags and ``data_catalog``
contribute only explicitly set values for keys absent from the definition.
The merged projection onto ``DatasetManagerConfig.model_fields`` is
validated; other definition keys (e.g. ``expose_admin_tools``) are preserved.

`merge_agent_datasets(spec: ToolkitSpec | None, file_config: DatasetManagerConfig) -> tuple[ToolkitSpec | None, list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `ToolkitSpec \| None` |  | The inline ``dataset_manager`` toolkit spec, or ``None``. |
| `file_config` | `DatasetManagerConfig` |  | The validated file configuration. |

Returns: `tuple[ToolkitSpec | None, list[str]]` — ``(effective_spec, shadowed_names)``. The original ``spec`` object is returned unchanged when the file contributes nothing or the merge fails.
