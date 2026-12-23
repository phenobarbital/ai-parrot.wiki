# parrot.tools.optimizations

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/tools/optimizations/__init__.py)

Claude Code / Codex tool optimizations (FEAT-543).

Three focused ``AbstractToolkit`` subclasses, exposed as ordinary AI-Parrot
tools and installable as local stdio MCP capabilities:

* ``LocalGitToolkit`` — deterministic Git workflows, no LLM calls.
* ``BoundedSourceToolkit`` — bounded reads with hashes and continuation.
* ``TargetedWriterToolkit`` — patch generation for *already-decided* TASK work.

Importing this package is deliberately cheap: names are resolved lazily via
:pep:`562` ``__getattr__`` so that ``import parrot.tools.optimizations``
pulls in neither ``pydantic`` nor any toolkit machinery. The host read-guard
runtime depends on that — it must stay stdlib-light on import.

## Exports

This package resolves its public names from its submodules, so they are documented on the
pages listed below rather than here.

- `BudgetError`
- `DelegationPacket`
- `LockTimeoutError`
- `MIN_RESULT_BYTES`
- `OperationError`
- `OperationResult`
- `OptimizationPolicy`
- `OptimizationToolkitBase`
- `PatchManifest`
- `PolicyError`
- `ReferenceSlice`
- `SourceInfo`
- `SourceResult`
- `StepResult`
- `SymlinkRejectedError`
- `TargetFile`
- `WorktreeLock`
- `WriterLimits`
- `check_no_symlink_components`
- `compact_json`
- `fit_to_budget`
- `measure_json_bytes`
- `relative_posix`
- `resolve_operand`

## Submodules

- [`parrot.tools.optimizations.base`](API-Reference-parrot.tools.optimizations.base)
- [`parrot.tools.optimizations.inspection`](API-Reference-parrot.tools.optimizations.inspection)
- [`parrot.tools.optimizations.inspection_models`](API-Reference-parrot.tools.optimizations.inspection_models)
- [`parrot.tools.optimizations.models`](API-Reference-parrot.tools.optimizations.models)
- [`parrot.tools.optimizations.policy`](API-Reference-parrot.tools.optimizations.policy)
- [`parrot.tools.optimizations.reader`](API-Reference-parrot.tools.optimizations.reader)
