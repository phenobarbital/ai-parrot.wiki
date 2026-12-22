# parrot.flows.dev_loop.nodes.synthesis

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/flows/dev_loop/nodes/synthesis.py)

SynthesisNode — post-merge reconciliation owner for the feature-mode flow.

Implements **Module 3** of the FEAT-378 spec. The explicit "reduce →
synthesize" step of the multi-worker diamond: after :class:`DevelopmentNode`
merges the sub-worktrees (FEAT-323 ``SubWorktreeManager.merge_sequential``),
this node dispatches an agent in the now-integrated worktree to reconcile
inter-worker inconsistencies (interfaces, imports, duplications) and run the
integration test suite, committing any reconciliation adjustments it makes.

Resolved design decision (spec §2): a separate node — own telemetry, own
``on_error`` edge, explicit owner of the merge point — rather than a phase
bolted onto ``DevelopmentNode``.

**Skip guard.** Reconciliation only has subject matter when at least two
workers' sub-worktrees were actually merged. A single-agent run, a pool
collapsed to one seat by ``_collapse_for_single_task``, or any run with
``isolation_mode="shared"`` (no sub-worktrees are created, so
``SubWorktreeManager.merge_sequential`` never runs) reaches this node with
nothing to reconcile — and the dispatch below is not cheap when it has
nothing to find: run-459dd2f8 burned 9m06s / 40 turns / $1.30 hunting for
inter-worker seams that could not exist, because the prompt asserted a merge
that never happened. :meth:`SynthesisNode.execute` now short-circuits that
case with a synthetic report, which also makes the prompt's "multiple
workers ... already merged" premise true by construction on every path that
still dispatches.

Note this node is NOT the run's test gate — ``QANode`` is. The pytest step
below verifies the *merge*, not the feature.

No dedicated subagent prompt file: unlike ``sdd-research``/``sdd-qa``/
``sdd-planner``, the reconciliation brief is short and fully described by
``system_prompt_override`` (``ClaudeCodeDispatchProfile.subagent=None``
falls back to a generic session per its own docstring, models.py:519-527) —
this mirrors how one-off inline dispatches elsewhere in the dev-loop are
built rather than adding a fifth ``_subagent_data/*.md`` file for a task
this narrowly scoped.

## Class `SynthesisNode`

Post-merge reconciliation node — dispatches in the integrated worktree.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatcher` | `ClaudeCodeDispatcher` |  | A :class:`ClaudeCodeDispatcher` instance shared by every node in the flow. |
| `name` | `str` | `'synthesis'` | Node id, default ``"synthesis"``. |

### Method `SynthesisNode.execute`

Dispatch the reconciliation session and return the report.

Reads ``research_output`` (for the integrated worktree path — the
shared-state key every dev-loop node keys off, feature-mode
included per TASK-1925's topology bridge) and
``development_output`` from shared state; writes
``synthesis_report``.

When no sub-worktree merge happened — a single-agent run, a pool
collapsed to one seat, or ``isolation_mode="shared"`` — the
dispatch is skipped entirely and a synthetic
``SynthesisReport(consistent=True)`` is published instead. See
the module docstring for why an unconditional dispatch is
expensive precisely when it has nothing to do.

`execute(ctx: Union[FlowContext, Dict[str, Any]], deps: Optional[DependencyResults] = None, **kwargs: Any) -> SynthesisReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Union[FlowContext, Dict[str, Any]]` |  |  |
| `deps` | `Optional[DependencyResults]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `SynthesisReport`

Raises:

- `Exception` — Any dispatch/parse failure from the underlying
dispatcher propagates unmodified — this node never
degrades a synthesis failure to a passing result.
- `RuntimeError` — When the agent itself reports
``SynthesisReport.consistent=False`` after its attempt.
Both cases are meant to route to ``failure_handler`` via
the flow's ``on_error`` edge (wired in TASK-1925).
