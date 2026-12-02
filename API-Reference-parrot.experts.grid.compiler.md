# parrot.experts.grid.compiler

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/experts/grid/compiler.py)

Scope grid → FlowDefinition compiler (FEAT-890 M5).

## Alias `EdgeDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.EdgeDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `ExpertRegistry`

Re-exported from [`parrot.experts.registry.ExpertRegistry`](API-Reference-parrot.experts.registry).

## Alias `ExpertStageConfig`

Re-exported from [`parrot.experts.grid.models.ExpertStageConfig`](API-Reference-parrot.experts.grid.models).

## Alias `FlowDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.FlowDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `NodeDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.NodeDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `ScopeGrid`

Re-exported from [`parrot.experts.grid.models.ScopeGrid`](API-Reference-parrot.experts.grid.models).

## Alias `ScopeGridError`

Re-exported from [`parrot.experts.grid.models.ScopeGridError`](API-Reference-parrot.experts.grid.models).

## Alias `ScopeGridErrorCode`

Re-exported from [`parrot.experts.grid.models.ScopeGridErrorCode`](API-Reference-parrot.experts.grid.models).

## Function `compile_scope`

Compile a scope grid into a pure executable flow definition.

`compile_scope(grid: ScopeGrid, *, registry: 'ExpertRegistry') -> FlowDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `grid` | `ScopeGrid` |  |  |
| `registry` | `'ExpertRegistry'` |  |  |

Returns: `FlowDefinition`

Raises:

- `ScopeGridError` — For unknown experts, capability mismatches, unknown gate
kinds, or a generated graph cycle.

## Alias `is_registered`

Re-exported from [`parrot.bots.flows.core.gates.kinds.is_registered`](API-Reference-parrot.bots.flows.core.gates.kinds).

## Alias `parrot`

Re-exported from `parrot`.
