# parrot.flows.dev_loop.nodes.qa

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/nodes/qa.py)

QANode — sdd-qa dispatch in plan mode + pluggable code-review gate.

Implements **Module 7** (FEAT-129/132) and its FEAT-270 extension. Dispatches
the ``sdd-qa`` subagent under ``permission_mode="plan"`` with no edit/write
tools so the deterministic QA pass is strictly read-only. The subagent runs
each acceptance criterion as a subprocess (deterministic — exit code is the
source of truth, not LLM judgement; spec G6) and runs lint, then returns a
:class:`QAReport`.

The code-review gate (FEAT-250, extended by FEAT-270) is additive and
pluggable: it delegates to an :class:`AbstractCodeReviewDispatcher` (Claude,
Codex, or Gemini) which is allowed to fix issues it finds and commit the
fixes to the worktree branch. When the reviewer reports modified files, the
deterministic QA pass re-runs to confirm the fix didn't regress anything.

The node returns the report regardless of ``passed`` — the flow factory
(TASK-886) decides routing via a :class:`FlowTransition`.

## Class `QANode`

Fourth node — runs deterministic acceptance verification.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatcher` | `ClaudeCodeDispatcher` |  |  |
| `lint_command` | `Optional[str]` | `None` |  |
| `codereview_dispatcher` | `Optional[AbstractCodeReviewDispatcher]` | `None` |  |
| `graph_memory` | `Optional[DevLoopGraphMemory]` | `None` |  |
| `skip_qa` | `bool` | `False` |  |
| `name` | `str` | `'qa'` |  |

### Method `QANode.execute`

Dispatch ``sdd-qa`` and return the :class:`QAReport`.

Manual criteria (``kind="manual"``) are filtered out before
dispatch — the deterministic subagent only sees executable
criteria — and re-appended afterwards as ``passed=True`` results
with their text in ``QAReport.notes`` for the human reviewer.

The node returns the report whether ``passed`` is ``True`` or
``False``. The flow factory routes the failure path elsewhere;
the *node* never raises on ``passed=False``.

`execute(ctx: Union[FlowContext, Dict[str, Any]], deps: Optional[DependencyResults] = None, **kwargs: Any) -> QAReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Union[FlowContext, Dict[str, Any]]` |  |  |
| `deps` | `Optional[DependencyResults]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `QAReport`
