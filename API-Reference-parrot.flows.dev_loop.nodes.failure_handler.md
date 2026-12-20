# parrot.flows.dev_loop.nodes.failure_handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/nodes/failure_handler.py)

FailureHandlerNode — Jira escalation on flow failure.

Implements **Module 9** of the dev-loop spec. Terminal failure node
routed to either by:

* The QA pass/fail transition when ``QAReport.passed is False``.
* A global error transition when any earlier node raises a
  ``DispatchExecutionError``, ``DispatchOutputValidationError``, or
  ``RuntimeError``.

Behavior: post a structured Jira comment, transition the ticket to
*Needs Human Review*, and reassign to ``BugBrief.escalation_assignee``.
The node MUST NOT raise — Jira-side errors are logged and the node
returns a structured ``dict`` describing the outcome.

## Class `FailureHandlerNode`

Terminal failure node — comment + transition + reassign on Jira.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `jira_toolkit` | `Any` |  |  |
| `graph_memory` | `Optional[DevLoopGraphMemory]` | `None` |  |
| `name` | `str` | `'failure_handler'` |  |

### Method `FailureHandlerNode.execute`

Escalate the run to a human via Jira. Never raises.

The failure context is taken from the shared state when present
(``failure_kind`` / ``failure_payload``); otherwise it is derived:
a failed ``qa_report`` becomes ``qa_failed``, and the first node
error recorded on the :class:`FlowContext` becomes ``node_error``.

`execute(ctx: Union[FlowContext, Dict[str, Any]], deps: Optional[DependencyResults] = None, **kwargs: Any) -> Dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Union[FlowContext, Dict[str, Any]]` |  |  |
| `deps` | `Optional[DependencyResults]` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Dict[str, str]` — ``{"status": "escalated", "issue_key": "OPS-..."}`` on success, or ``{"status": "escalated_without_ticket"}`` when no Jira issue exists yet, or ``{"status": "escalation_failed", "error": "..."}`` if any Jira call raises.
