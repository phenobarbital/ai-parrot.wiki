# parrot.outputs.a2ui.linked.schema

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/linked/schema.py)

JSON Schema of ``parrot_data_sources`` (FEAT-598 M1, S7) — the published renderer contract.

## Alias `LinkedSources`

Re-exported from [`parrot.outputs.a2ui.linked.models.LinkedSources`](API-Reference-parrot.outputs.a2ui.linked.models).

## Attribute `SCHEMA_DRAFT`

## Attribute `SCHEMA_ID`

## Attribute `SCHEMA_PATH`

## Function `dumps_schema`

Serialise the schema deterministically (sorted keys, 2-space indent, trailing newline).

`dumps_schema(schema: dict[str, Any] | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `dict[str, Any] \| None` | `None` |  |

Returns: `str`

## Function `export_json_schema`

Return the JSON Schema (draft 2020-12) of ``LinkedSources``.

`export_json_schema() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Attribute `logger`

## Function `write_json_schema`

Write the schema to ``path`` (default ``contract/schema.json``) and return the path.

`write_json_schema(path: Path | None = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path \| None` | `None` |  |

Returns: `Path`
