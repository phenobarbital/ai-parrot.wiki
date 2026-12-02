# parrot.tools.executors.local

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/tools/executors/local.py)

In-process reference executor.

Mostly exists so tests can exercise the executor-dispatch path without
needing a Kubernetes cluster or a Qworker instance. The same code that
runs in the ``parrot-tools`` worker image is reused here verbatim so
behaviour stays consistent across runtimes.

## Alias `AbstractToolExecutor`

Re-exported from [`parrot.tools.executors.abstract.AbstractToolExecutor`](API-Reference-parrot.tools.executors.abstract).

## Class `LocalToolExecutor`

Executor that runs the tool in the current Python process.

Used as the reference implementation: it imports the tool by path,
instantiates it from ``envelope.tool_init_kwargs``, and awaits its
``_execute(**envelope.arguments)``. Because it shares the runner
module with the worker entrypoint, this is what the
``K8sToolExecutor`` worker pod ends up doing inside its own
process — and what unit tests can exercise without ceremony.

### Method `LocalToolExecutor.execute`

`execute(envelope: ToolExecutionEnvelope) -> 'ToolResult'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `ToolExecutionEnvelope` |  |  |

Returns: `'ToolResult'`

### Method `LocalToolExecutor.close`

`close() -> None`

## Alias `ToolExecutionEnvelope`

Re-exported from [`parrot.tools.executors.abstract.ToolExecutionEnvelope`](API-Reference-parrot.tools.executors.abstract).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Alias `run_envelope_inprocess`

Re-exported from [`parrot.tools.executors.runner.run_envelope_inprocess`](API-Reference-parrot.tools.executors.runner).
