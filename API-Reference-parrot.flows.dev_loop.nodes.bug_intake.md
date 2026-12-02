# parrot.flows.dev_loop.nodes.bug_intake

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/flows/dev_loop/nodes/bug_intake.py)

BugIntakeNode — bug-specific intake hook for the dev-loop flow.

FEAT-132 scope-down moved universal validation (allowlist heads,
path-traversal) to :class:`IntentClassifierNode`, which runs before this
node on the bug path. What is left here is the bug-only enrichment the node
was reserved for: parse the stack trace, classify severity, and — when a
replication target is configured — reproduce the failure against a real
environment and document what was actually observed.

Enrichment is additive and best-effort. Without a replication target, or
when the brief carries no trace, the node behaves exactly as before:
re-emit ``flow.bug_brief_validated`` and return the brief. A bug report
that cannot be enriched still has to reach Research.

The point of reproducing is evidence over narration. A brief that says
"returns 500" sends Research looking; one that carries the observed status,
the response body, the culprit frame and a regression test that currently
fails tells it where to look and how the fix will be judged.

## Class `BugIntakeNode`

Bug-specific intake hook — emits ``flow.bug_brief_validated`` event.

FEAT-132 scope-down: universal validation now lives in
:class:`IntentClassifierNode` (which runs before this node on the
bug path). ``BugIntakeNode`` acts as an extension point for future
bug-only enrichment without requiring the flow topology to change.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` |  | Redis URL used to publish ``flow.bug_brief_validated``. The connection is lazy: the node is safe to construct without a live Redis. The actual publish happens on first ``execute``. |
| `name` | `str` | `'bug_intake'` | Node id, defaults to ``"bug_intake"``. |
| `replication_target` | `Optional[ReplicationTarget]` | `None` | Environment to reproduce the failure against (dev, staging). ``None`` skips reproduction and the node only parses what the report already carries. The target is an environment on purpose: reproducing where the 500 actually happens beats standing up the service and its database locally for every bug. |
| `replicate` | `bool` | `True` | Set ``False`` to parse and classify but never issue a request — for a bug whose endpoint must not be touched again. |

### Method `BugIntakeNode.execute`

Bug-specific intake hook (post FEAT-132 scope-down).

Universal validation now happens in :class:`IntentClassifierNode`
which runs before this node on the bug path. This node remains as
an extension point for bug-only enrichment (severity classification,
stack-trace parsing, etc.); for v1 it just re-emits
``flow.bug_brief_validated`` for downstream observers that already
subscribe to that event.

`execute(ctx: Union[FlowContext, Dict[str, Any]], deps: Optional[DependencyResults] = None, **kwargs: Any) -> BugBrief`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Union[FlowContext, Dict[str, Any]]` |  | Flow context (``FlowContext`` or plain dict in tests). The shared state must contain ``"run_id"`` for the event stream key and may contain ``"bug_brief"`` (a ``BugBrief`` instance or a dict); the context's ``initial_task`` is used as a JSON fallback. |
| `deps` | `Optional[DependencyResults]` | `None` | Dependency results (unused). |
| `**kwargs` | `Any` | `{}` | Extra execution context (ignored). |

Returns: `BugBrief` — class:`BugBrief` instance (already validated upstream).

### Method `BugIntakeNode.close`

Release the Redis client connection pool.

`close() -> None`
