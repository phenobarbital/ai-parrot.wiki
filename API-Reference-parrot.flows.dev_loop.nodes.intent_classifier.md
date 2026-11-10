# parrot.flows.dev_loop.nodes.intent_classifier

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/nodes/intent_classifier.py)

IntentClassifierNode — first node of the dev-loop flow (FEAT-132).

Absorbs the universal validation logic previously in ``BugIntakeNode``
(allowlist heads, path-traversal checks on FlowtaskCriterion).

After validation it emits a ``flow.intake_validated`` event to Redis
and returns the validated brief so that the flow factory's
``on_condition`` predicates can route on ``result.kind``.

Both ``ctx['bug_brief']`` (legacy key) and ``ctx['work_brief']`` (forward-
compat) are populated for a ``WorkBrief`` so Development / QA / Failure
nodes that already read ``bug_brief`` keep working without modification.

FEAT-378: the loader also accepts the discriminated ``Brief = WorkBrief |
FeatureBrief`` union (``parse_brief``, TASK-1918). A validated
:class:`FeatureBrief` is published to ``ctx['feature_brief']`` and
returned as-is — no allowlist/path-traversal validation applies to it
(those guards are ``WorkBrief.acceptance_criteria``-specific;
``FeatureBrief`` carries no acceptance criteria at all). Its own
constructor already validates ``document_path`` readability
(TASK-1918's ``_document_path_must_be_readable`` field validator) — any
invalid ``FeatureBrief`` therefore fails during :meth:`_load_brief`,
i.e. before this node returns and before any downstream dispatch.

## Class `IntentClassifierNode`

Validates a :class:`WorkBrief` and routes by ``kind``.

This is the first node in the FEAT-132 flow topology. It replaces
the universal validation that previously ran inside ``BugIntakeNode``
so that non-bug kinds (enhancement, new_feature) also receive the
allowlist / path-traversal guards before reaching ``ResearchNode``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_url` | `str` |  | Redis URL used to publish ``flow.intake_validated``. The connection is lazy: the node is safe to construct without a live Redis instance. The publish happens on first ``execute``. |
| `name` | `str` | `'intent_classifier'` | Node identifier, defaults to ``"intent_classifier"``. |

### Method `IntentClassifierNode.execute`

Validate the brief and emit the intake event.

`execute(ctx: Union[FlowContext, Dict[str, Any]], deps: Optional[DependencyResults] = None, **kwargs: Any) -> Union[WorkBrief, FeatureBrief]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Union[FlowContext, Dict[str, Any]]` |  | Flow context (``FlowContext`` or plain dict in tests). The shared state must contain ``"run_id"`` for the event stream key and may contain ``"work_brief"``, ``"bug_brief"``, or ``"feature_brief"`` (an instance or a dict); the context's ``initial_task`` is used as a JSON fallback when none of those keys are present. |
| `deps` | `Optional[DependencyResults]` | `None` | Dependency results (unused — this is the entry node). |
| `**kwargs` | `Any` | `{}` | Extra execution context (ignored). |

Returns: `Union[WorkBrief, FeatureBrief]` — The validated :class:`WorkBrief` or :class:`FeatureBrief` instance. The flow factory's conditional edge predicates read ``result.kind`` to route: a ``WorkBrief`` to ``BugIntakeNode`` (``kind="bug"``) or directly to ``ResearchNode`` (all other ``WorkKind`` values); a ``FeatureBrief`` (``kind="feature"``, FEAT-378) to ``PlannerNode``.

Raises:

- `ValueError` — When any :class:`ShellCriterion` command head
is not in the allowlist, any :class:`FlowtaskCriterion`
``task_path`` is absolute or contains a ``..`` segment
(``WorkBrief`` path), or the loaded brief fails
:func:`parse_brief`'s validation (e.g. an unreadable
``FeatureBrief.document_path`` — ``pydantic.ValidationError``
is a ``ValueError`` subclass) — always BEFORE any dispatch.

### Method `IntentClassifierNode.close`

Release the Redis client connection pool.

`close() -> None`
