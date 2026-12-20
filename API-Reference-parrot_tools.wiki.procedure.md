# parrot_tools.wiki.procedure

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/wiki/procedure.py)

Procedure plane tool (FEAT-891): the framework wrapper of ``wiki_procedure_next``.

## Class `WikiProcedureNextTool`

Deterministic next step in the repository's procedure graph.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

## Function `create_procedure_tools`

[WikiProcedureNextTool] when <shared-root>/.parrot/procedure/procedures.json exists, else [].

`create_procedure_tools(store: BaseWikiStore, root: Optional[Path], config: WikiProjectConfig) -> list[AbstractTool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  |  |
| `root` | `Optional[Path]` |  |  |
| `config` | `WikiProjectConfig` |  |  |

Returns: `list[AbstractTool]`
