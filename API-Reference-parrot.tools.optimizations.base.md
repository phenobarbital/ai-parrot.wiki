# parrot.tools.optimizations.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/tools/optimizations/base.py)

Shared toolkit base for the tool-optimizations toolkits (FEAT-543).

:class:`OptimizationToolkitBase` is the single validation seam for all three
toolkits. It exists because MCP input does **not** pass through
``AbstractTool.execute()``: ``MCPToolAdapter.execute()`` calls
``tool._execute(**arguments)`` directly, so schema validation never runs.
``ToolkitTool._execute()`` does still invoke ``toolkit._pre_execute()`` with
the *raw* kwargs, before unknown keys are stripped — which makes
:meth:`OptimizationToolkitBase._pre_execute` the enforcement point for
untrusted ``tools/call`` arguments.

Direct Python calls must be safe too, so the public toolkit methods validate
their own arguments as well; this seam is defence in depth, not a substitute.

## Class `OptimizationToolkitBase`

Common policy, validation and result-shaping for optimization toolkits.

Subclasses declare :attr:`arg_models`, mapping each public method name to
its Pydantic argument model, and implement public ``async`` methods that
return Pydantic models.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_root` | `str \| Path` |  | The repository checkout this toolkit is confined to. |
| `policy` | `Optional[OptimizationPolicy]` | `None` | A fully built policy, overriding per-field keyword arguments when supplied. |
| `**kwargs` | `Any` | `{}` | Policy overrides plus normal toolkit keyword arguments. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `arg_models` | `dict[str, type[BaseModel]]` | Method name -> argument model. Every exposed tool must have an entry; an unmapped tool name is rejected outright. |
