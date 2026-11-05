# parrot.tools.repl_worker

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/tools/repl_worker/__init__.py)

Persistent-worker sandbox for ``PythonREPLTool`` (FEAT-380 Sandbox Hardening).

This package holds the control protocol (``protocol.py``), the worker
process entrypoint (``worker.py``), and the host-side lifecycle classes
(``WorkerHandle``, ``WorkerPool``) that let ``PythonREPLTool`` run
LLM-generated code in a spawned, resource-limited child process instead of
in-process via ``exec()``/``eval()`` on the server's own thread pool.

``PythonREPLTool`` (TASK-1943) imports ``WorkerPool``/``WorkerPoolExhaustedError``
from here to acquire its per-instance persistent worker lazily on first use.
Arrow DataFrame transport (``inject_dataframe``) lands in TASK-1945.

## Alias `ErrorResponse`

Re-exported from [`parrot.tools.repl_worker.protocol.ErrorResponse`](ref:parrot.tools.repl_worker.protocol).

## Alias `ExecRequest`

Re-exported from [`parrot.tools.repl_worker.protocol.ExecRequest`](ref:parrot.tools.repl_worker.protocol).

## Alias `ExecResult`

Re-exported from [`parrot.tools.repl_worker.protocol.ExecResult`](ref:parrot.tools.repl_worker.protocol).

## Alias `GetVarRequest`

Re-exported from [`parrot.tools.repl_worker.protocol.GetVarRequest`](ref:parrot.tools.repl_worker.protocol).

## Alias `InProcessHandle`

Re-exported from [`parrot.tools.repl_worker.inprocess.InProcessHandle`](ref:parrot.tools.repl_worker.inprocess).

## Alias `InjectDfRequest`

Re-exported from [`parrot.tools.repl_worker.protocol.InjectDfRequest`](ref:parrot.tools.repl_worker.protocol).

## Alias `ListNsRequest`

Re-exported from [`parrot.tools.repl_worker.protocol.ListNsRequest`](ref:parrot.tools.repl_worker.protocol).

## Alias `ListNsResponse`

Re-exported from [`parrot.tools.repl_worker.protocol.ListNsResponse`](ref:parrot.tools.repl_worker.protocol).

## Alias `MemoryVerdict`

Re-exported from [`parrot.tools.repl_worker.protocol.MemoryVerdict`](ref:parrot.tools.repl_worker.protocol).

## Alias `NamespaceLossError`

Re-exported from [`parrot.tools.repl_worker.protocol.NamespaceLossError`](ref:parrot.tools.repl_worker.protocol).

## Alias `NamespaceTimeoutError`

Re-exported from [`parrot.tools.repl_worker.handle.NamespaceTimeoutError`](ref:parrot.tools.repl_worker.handle).

## Alias `OkResponse`

Re-exported from [`parrot.tools.repl_worker.protocol.OkResponse`](ref:parrot.tools.repl_worker.protocol).

## Alias `PingRequest`

Re-exported from [`parrot.tools.repl_worker.protocol.PingRequest`](ref:parrot.tools.repl_worker.protocol).

## Alias `PongResponse`

Re-exported from [`parrot.tools.repl_worker.protocol.PongResponse`](ref:parrot.tools.repl_worker.protocol).

## Alias `ProcessObserver`

Re-exported from [`parrot.tools.repl_worker.observer.ProcessObserver`](ref:parrot.tools.repl_worker.observer).

## Alias `ProcessSample`

Re-exported from [`parrot.tools.repl_worker.protocol.ProcessSample`](ref:parrot.tools.repl_worker.protocol).

## Alias `ReadyResponse`

Re-exported from [`parrot.tools.repl_worker.protocol.ReadyResponse`](ref:parrot.tools.repl_worker.protocol).

## Alias `ResetRequest`

Re-exported from [`parrot.tools.repl_worker.protocol.ResetRequest`](ref:parrot.tools.repl_worker.protocol).

## Alias `SetVarRequest`

Re-exported from [`parrot.tools.repl_worker.protocol.SetVarRequest`](ref:parrot.tools.repl_worker.protocol).

## Alias `SnapshotRequest`

Re-exported from [`parrot.tools.repl_worker.protocol.SnapshotRequest`](ref:parrot.tools.repl_worker.protocol).

## Alias `SnapshotResponse`

Re-exported from [`parrot.tools.repl_worker.protocol.SnapshotResponse`](ref:parrot.tools.repl_worker.protocol).

## Alias `ValueResponse`

Re-exported from [`parrot.tools.repl_worker.protocol.ValueResponse`](ref:parrot.tools.repl_worker.protocol).

## Alias `Verdict`

Re-exported from [`parrot.tools.repl_worker.protocol.Verdict`](ref:parrot.tools.repl_worker.protocol).

## Alias `WorkerBootstrapError`

Re-exported from [`parrot.tools.repl_worker.handle.WorkerBootstrapError`](ref:parrot.tools.repl_worker.handle).

## Alias `WorkerConfig`

Re-exported from [`parrot.tools.repl_worker.protocol.WorkerConfig`](ref:parrot.tools.repl_worker.protocol).

## Alias `WorkerHandle`

Re-exported from [`parrot.tools.repl_worker.handle.WorkerHandle`](ref:parrot.tools.repl_worker.handle).

## Alias `WorkerPool`

Re-exported from [`parrot.tools.repl_worker.pool.WorkerPool`](ref:parrot.tools.repl_worker.pool).

## Alias `WorkerPoolExhaustedError`

Re-exported from [`parrot.tools.repl_worker.pool.WorkerPoolExhaustedError`](ref:parrot.tools.repl_worker.pool).

## Alias `decode_value`

Re-exported from [`parrot.tools.repl_worker.protocol.decode_value`](ref:parrot.tools.repl_worker.protocol).

## Alias `encode_value`

Re-exported from [`parrot.tools.repl_worker.protocol.encode_value`](ref:parrot.tools.repl_worker.protocol).

## Alias `read_frame`

Re-exported from [`parrot.tools.repl_worker.protocol.read_frame`](ref:parrot.tools.repl_worker.protocol).

## Alias `write_frame`

Re-exported from [`parrot.tools.repl_worker.protocol.write_frame`](ref:parrot.tools.repl_worker.protocol).
