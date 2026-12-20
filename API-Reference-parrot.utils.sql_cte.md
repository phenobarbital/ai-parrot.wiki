# parrot.utils.sql_cte

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/utils/sql_cte.py)

Scope-aware resolution of SQL common table expression references.

## Attribute `FOLDING_DIALECTS`

## Function `identifier_key`

Return the name as the database compares it.

`identifier_key(node: exp.Expression, dialect: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `exp.Expression` |  |  |
| `dialect` | `str` |  |  |

Returns: `str`

## Function `is_cte_reference`

True when ``table`` names a CTE that is in scope where it appears.

A qualified name is never a CTE, and a CTE defined elsewhere in the statement does not
hide a real table of the same name.

`is_cte_reference(table: exp.Table, dialect: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `exp.Table` |  |  |
| `dialect` | `str` |  |  |

Returns: `bool`
