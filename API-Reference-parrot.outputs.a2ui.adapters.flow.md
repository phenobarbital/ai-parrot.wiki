# parrot.outputs.a2ui.adapters.flow

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/adapters/flow.py)

Map a ``FlowDefinition``-shaped mapping to a ``GraphSpec`` (FEAT-529 Module 5).

One-way import rule (G8): this module accepts ``definition`` as a plain
``Mapping[str, Any]`` — the caller's own
``FlowDefinition.model_dump(by_alias=True)`` output (or an equivalent
already-materialized dict, e.g. loaded from Redis/disk) — and NEVER imports
``parrot.bots`` (not even under ``TYPE_CHECKING``: the adapters import-rule
guard is line-text based, so a guarded import still fails it). Callers keep
their own ``FlowDefinition`` instance; nothing here needs its class.

## Function `flow_definition_to_graph`

Map a ``FlowDefinition``-shaped mapping to a ``GraphSpec``.

`flow_definition_to_graph(definition: Mapping[str, Any], *, kind: GraphKind = 'flowchart', direction: Direction = 'TB', data_binding: str | None = None) -> GraphSpec`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `definition` | `Mapping[str, Any]` |  | ``FlowDefinition.model_dump(by_alias=True)``-shaped mapping — top-level ``flow``, ``nodes[]`` (``id``, ``type``, ``label``), ``edges[]`` (``from``, ``to``, ``condition``, ``predicate``, ``label``). Any extra keys (``metadata``, ``version``, ...) are ignored. |
| `kind` | `GraphKind` | `'flowchart'` | The output ``GraphSpec.kind``. Defaults to ``"flowchart"`` (a flow's nodes/edges are exactly a flowchart's). |
| `direction` | `Direction` | `'TB'` | The output ``GraphSpec.direction``. |
| `data_binding` | `str \| None` | `None` | Reserved for a future live-state binding (spec's ``a2ui-live-workflow-surface`` sibling). ``GraphSpec.data`` is typed as the RESOLVED per-node overlay shape (``dict[node_id, {...}]``), never the wire-only ``{"path": ...}`` binding descriptor — so this adapter, which returns a plain ``GraphSpec`` (not a baked wire envelope), has nothing safe to do with a bare pointer string yet. Wire it through ``build_graph(data_binding=...)`` instead once you have a ``CreateSurface`` to build. |

Returns: `GraphSpec` — class:`~parrot.outputs.a2ui.graph.GraphSpec` with a generated ``accessible_description`` (``"<flow> workflow: N steps, M transitions"``).
