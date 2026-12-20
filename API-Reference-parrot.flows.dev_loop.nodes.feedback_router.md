# parrot.flows.dev_loop.nodes.feedback_router

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/nodes/feedback_router.py)

FeedbackRouterNode — bounded retry / escalate / accept routing on QA failure.

Implements **Module 5** of the FEAT-378 spec. On QA failure, a short
read-only ``sdd-feedback`` dispatch proposes one of ``retry`` / ``escalate``
/ ``accept_with_notes`` over the ``QAReport`` + the judge panel's verdicts.

**The LLM only proposes — every hard rule is enforced here in Python,
post-parse (spec §2 item 6, §7 "Known Risks"):**

* ``accept_with_notes`` is only honored inside a deterministic envelope —
  computed FIRST, before the dispatch even runs — never trusted from the
  proposal alone: deterministic QA (acceptance criteria + lint) passed,
  every pending code-review/judge finding is ``minor``/``nit``, and no
  blocking manual criterion failed. Outside that envelope, a proposed
  ``accept_with_notes`` downgrades to ``retry`` (if attempts remain) or
  ``escalate``.
* ``retry`` is bounded by the FEAT-377/A repair-loop stop rule
  (``DEV_LOOP_QA_MAX_RETRIES``, shared with the bug-mode ``qa ->
  development`` back-edge): a proposed ``retry`` is honored while
  ``current_attempt < DEV_LOOP_QA_MAX_RETRIES``, else it downgrades to
  ``escalate`` with a warning log. :meth:`FeedbackRouterNode._retry_allowed`
  is the single seam this comparison lives in — see its docstring.

## Class `FeedbackRouterNode`

QA-failure feedback router — Python enforces, the LLM only proposes.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatcher` | `ClaudeCodeDispatcher` |  | A :class:`ClaudeCodeDispatcher` instance shared by every node in the flow. |
| `name` | `str` | `'feedback_router'` | Node id, default ``"feedback_router"``. |

### Method `FeedbackRouterNode.execute`

Dispatch ``sdd-feedback``, enforce the hard rules, return the decision.

Reads ``qa_report`` and ``research_output`` (worktree path) from
shared state; also reads the judge panel's ``session_host.state
.judge_verdicts`` when a ``SessionHost`` is present. Writes
``feedback_decision`` to shared state and records a
``FeedbackDecisionRecorded`` action.

`execute(ctx: Union[FlowContext, Dict[str, Any]], deps: Optional[DependencyResults] = None, **kwargs: Any) -> FeedbackDecision`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Union[FlowContext, Dict[str, Any]]` |  |  |
| `deps` | `Optional[DependencyResults]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `FeedbackDecision`
