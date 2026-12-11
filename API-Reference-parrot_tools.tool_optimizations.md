# parrot_tools.tool_optimizations

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/tool_optimizations/__init__.py)

Claude Code / Codex tool optimizations (FEAT-543).

Three focused ``AbstractToolkit`` subclasses, exposed as ordinary AI-Parrot
tools and installable as local stdio MCP capabilities:

* ``LocalGitToolkit`` — deterministic Git workflows, no LLM calls.
* ``BoundedSourceToolkit`` — bounded reads with hashes and continuation.
* ``TargetedWriterToolkit`` — patch generation for *already-decided* TASK work.

Importing this package is deliberately cheap: names are resolved lazily via
:pep:`562` ``__getattr__`` so that ``import parrot_tools.tool_optimizations``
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

- [`parrot_tools.tool_optimizations.contracts`](API-Reference-parrot_tools.tool_optimizations.contracts)
- [`parrot_tools.tool_optimizations.git`](API-Reference-parrot_tools.tool_optimizations.git)
- [`parrot_tools.tool_optimizations.hooks`](API-Reference-parrot_tools.tool_optimizations.hooks)
- [`parrot_tools.tool_optimizations.installation`](API-Reference-parrot_tools.tool_optimizations.installation)
- [`parrot_tools.tool_optimizations.patches`](API-Reference-parrot_tools.tool_optimizations.patches)
- [`parrot_tools.tool_optimizations.writer`](API-Reference-parrot_tools.tool_optimizations.writer)
