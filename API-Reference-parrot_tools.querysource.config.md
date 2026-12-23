# parrot_tools.querysource.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/querysource/config.py)

QuerysourceToolkit configuration model (FEAT-593).

## Class `QuerysourceToolkitConfig`

Operator-facing Querysource configuration; ``programs`` is the tenant scope.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `programs` | `list[str] \| None` | `None` | Allowed program slugs (tenants); empty = all |
| `allow_write` | `bool` | `False` |  |
| `allow_raw_sql` | `bool` | `False` |  |
| `allow_external_sources` | `bool` | `True` |  |
| `include_sql` | `bool` | `True` |  |
| `max_rows` | `int` | `200` |  |
| `forced_conditions` | `dict[str, Any] \| None` | `None` |  |
| `dsn` | `str \| None` | `None` |  |
| `multiquery_timeout` | `float` | `600.0` |  |
| `data_catalog` | `CatalogGrant \| None` | `None` |  |
| `allow_uncataloged` | `bool` | `False` |  |
