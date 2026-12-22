# parrot.models.tables

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/models/tables.py)

Tabular response models shared by the data and database agents.

``PandasTable`` is the structured-output table contract produced by
``PandasAgent`` and wrapped by ``parrot.bots.database.models.QueryDataset``.
It lives here (not in ``parrot.bots.data``) so that importing the database
models — e.g. from ``wikitoolkit``'s schema plane — never loads the agent
machinery or the ai-parrot-tools satellite.

## Class `PandasTable`

Tabular data structure for PandasAgent responses.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `columns` | `List[str]` |  | Column names, in order |
| `rows` | `List[List[Scalar]]` |  | Rows as lists of scalar values, aligned with `columns`. CRITICAL: All numeric values MUST be raw numbers without any formatting. Do NOT include currency symbols ($, €, £), percent signs (%), thousands separators (commas), or any other formatting characters. Correct: [764539.74, 85.3] \| Wrong: ['$764,539.74', '85.3%'] |

### Method `PandasTable.validate_rows_alignment`

Ensure rows align with columns.

`validate_rows_alignment(v, info)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |
| `info` |  |  |  |

## Attribute `Scalar`
