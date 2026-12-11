# parrot.experts.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/experts/cli.py)

`parrot experts` CLI (FEAT-890).

Operator entry point for scope grids: compile a scope into an ``AgentsFlow``,
run it until a stage gate opens, resolve the gate, and resume the run.

Persistence:

* **Gates** go through :func:`resolve_gate_store` — the SQLite store under
  ``parrot_home()`` unless another backend is configured (no Redis needed).
* **Run state** uses AgentsFlow's own checkpointing
  (``AgentsFlow.from_definition(..., checkpoint=True)``); the run id is the
  checkpoint ``flow_id``, and ``resume`` rebuilds the run with
  ``AgentsFlow.resume``. Only an allowlisted projection of
  ``FlowContext.shared_data`` is checkpointed — the live expert registry and
  gate host never reach the store.

A gated stage completes with its gate pending and the compiler's gate edge
holds every downstream stage, so ``run`` returns with the run paused.
``resume`` refuses to continue while a gate of the run is pending, rejected or
expired: the definition-driven resume path re-dispatches every node whose
upstream completed, so the gate check here is what keeps a rejected stage from
flowing downstream.

## Alias `AgentsFlow`

Re-exported from [`parrot.bots.flows.flow.flow.AgentsFlow`](API-Reference-parrot.bots.flows.flow.flow).

## Alias `CheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.base.CheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint.store.base).

## Attribute `EXPERT_GATE_KINDS`

Type: `dict[str, str]`

## Alias `EXPERT_REGISTRY_KEY`

Re-exported from [`parrot.experts.stages.node.EXPERT_REGISTRY_KEY`](API-Reference-parrot.experts.stages.node).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Alias `FlowDefinition`

Re-exported from [`parrot.bots.flows.flow.definition.FlowDefinition`](API-Reference-parrot.bots.flows.flow.definition).

## Alias `GATE_HOST_KEY`

Re-exported from [`parrot.experts.stages.node.GATE_HOST_KEY`](API-Reference-parrot.experts.stages.node).

## Alias `GateError`

Re-exported from [`parrot.bots.flows.core.gates.GateError`](API-Reference-parrot.bots.flows.core.gates).

## Alias `GateHost`

Re-exported from [`parrot.bots.flows.core.gates.GateHost`](API-Reference-parrot.bots.flows.core.gates).

## Alias `GateRecord`

Re-exported from [`parrot.bots.flows.core.gates.GateRecord`](API-Reference-parrot.bots.flows.core.gates).

## Alias `GateStore`

Re-exported from [`parrot.bots.flows.core.gates.GateStore`](API-Reference-parrot.bots.flows.core.gates).

## Alias `LeaseDurableCheckpointStore`

Re-exported from [`parrot.experts.lease_store.LeaseDurableCheckpointStore`](API-Reference-parrot.experts.lease_store).

## Alias `NodeResult`

Re-exported from [`parrot.bots.flows.core.result.NodeResult`](API-Reference-parrot.bots.flows.core.result).

## Alias `PENDING_GATES_KEY`

Re-exported from [`parrot.experts.stages.node.PENDING_GATES_KEY`](API-Reference-parrot.experts.stages.node).

## Alias `RUN_ID_KEY`

Re-exported from [`parrot.experts.stages.node.RUN_ID_KEY`](API-Reference-parrot.experts.stages.node).

## Attribute `SCOPE_KEY`

## Alias `ScopeGrid`

Re-exported from [`parrot.experts.grid.models.ScopeGrid`](API-Reference-parrot.experts.grid.models).

## Alias `ScopeGridError`

Re-exported from [`parrot.experts.grid.models.ScopeGridError`](API-Reference-parrot.experts.grid.models).

## Alias `TENANT_KEY`

Re-exported from [`parrot.experts.stages.node.TENANT_KEY`](API-Reference-parrot.experts.stages.node).

## Function `approve_cmd`

Approve a pending gate.

`approve_cmd(ctx: click.Context, gate_id: str, comment: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `click.Context` |  |  |
| `gate_id` | `str` |  |  |
| `comment` | `str` |  |  |

## Alias `compile_scope`

Re-exported from [`parrot.experts.grid.compiler.compile_scope`](API-Reference-parrot.experts.grid.compiler).

## Function `experts`

Run expert scopes and resolve their gates.

`experts(ctx: click.Context, agents_dir: Path | None, gate_db: Path | None, checkpoint_store: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `click.Context` |  |  |
| `agents_dir` | `Path \| None` |  |  |
| `gate_db` | `Path \| None` |  |  |
| `checkpoint_store` | `str \| None` |  |  |

## Function `gates_cmd`

List pending gates.

`gates_cmd(ctx: click.Context) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `click.Context` |  |  |

## Alias `get_checkpoint_store`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.factory.get_checkpoint_store`](API-Reference-parrot.bots.flows.core.checkpoint.store.factory).

## Alias `load_scopes`

Re-exported from [`parrot.experts.grid.loader.load_scopes`](API-Reference-parrot.experts.grid.loader).

## Attribute `logger`

## Alias `parrot_home`

Re-exported from [`parrot.launcher.parrot_home`](API-Reference-parrot.launcher).

## Alias `register_gate_kind`

Re-exported from [`parrot.bots.flows.core.gates.register_gate_kind`](API-Reference-parrot.bots.flows.core.gates).

## Function `reject_cmd`

Reject a pending gate; its run halts.

`reject_cmd(ctx: click.Context, gate_id: str, comment: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `click.Context` |  |  |
| `gate_id` | `str` |  |  |
| `comment` | `str` |  |  |

## Alias `resolve_gate_store`

Re-exported from [`parrot.bots.flows.core.gates.stores.resolve_gate_store`](API-Reference-parrot.bots.flows.core.gates.stores).

## Function `resume_cmd`

Resume a paused run after its gates were approved.

`resume_cmd(ctx: click.Context, run_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `click.Context` |  |  |
| `run_id` | `str` |  |  |

## Function `run_cmd`

Compile a scope and run it; the run pauses at the first open gate.

`run_cmd(ctx: click.Context, scope: str, input_: str, tenant: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `click.Context` |  |  |
| `scope` | `str` |  |  |
| `input_` | `str` |  |  |
| `tenant` | `str \| None` |  |  |

## Function `scopes_cmd`

List the scopes available to `parrot experts run`.

`scopes_cmd(ctx: click.Context) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `click.Context` |  |  |
