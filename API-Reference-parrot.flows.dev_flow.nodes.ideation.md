# parrot.flows.dev_flow.nodes.ideation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_flow/nodes/ideation.py)

IdeationNode — natural language → committed SDD document (FEAT-412).

Implements the normative Open-Questions HITL round-trip of spec §2. This is
the node that makes the dev-flow *interactive*: it turns a
:class:`DevRequestBrief` into a committed ``sdd/proposals/<slug>.*.md`` by
dispatching the ``sdd-ideation`` subagent, and resolves the document's Open
Questions with the human through ``open_questions`` gates before handing a
:class:`FeatureBrief` to the (reused) ``PlannerNode``.

Sequence::

    1. mode  = "brainstorm" (new_feature) | "proposal" (enhancement)
    2. dispatch sdd-ideation           → IdeationOutput
    3. while output.open_questions and rounds_used < DEV_FLOW_IDEATION_MAX_ROUNDS:
           ONE gate carrying ALL of this round's questions
           await wait_gate  →  approved ? re-dispatch with answers : raise
    4. committed is False  → raise (the planner's worktree would not see it)
    5. publish ctx["feature_brief"] = FeatureBrief(...) and return it

Design notes:

* **Gate expiry is fail-closed** (``on_expiry="fail"``): silence is not
  consent for spec decisions, so an expired gate reaches ``wait_gate`` with
  status ``"expired"`` and raises into ``failure_handler``.
* **Rounds are bounded.** Questions still ``[ ]`` when the budget is spent
  stay in the document and flow into the spec's §8 via the planner — they do
  NOT block the run.
* **"Re-dispatch" is a NEW dispatch**, not a dispatcher-side resume: the
  payload carries the prior ``document_path`` plus the ``answers`` mapping,
  and the subagent resumes/extends the document in place.
* **No ``session_host``** in shared state → the node logs a warning and runs
  gatelessly (autonomous mode), mirroring ``DevelopmentNode``'s plan-gate
  fallback. Any open questions are simply left in the document.
* Park/resume (``DEV_LOOP_GATE_PARK``) is entirely runner-side: waiting here
  is a plain ``await``, which is what lets a parked run release its
  concurrency slot while a human takes hours to answer.
* The subagent is dispatched via ``system_prompt_override``, NOT
  ``profile.subagent``: the latter resolves prompts through ``dev_loop``'s
  own loader, which deliberately does not know the dev-flow-owned
  ``sdd-ideation`` prompt (spec §3 Module 3 — the dev_flow package owns its
  prompts). This keeps shared ``dev_loop`` code untouched.

## Class `IdeationNode`

Turns a natural-language request into a committed SDD document.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatcher` | `ClaudeCodeDispatcher` |  | A :class:`ClaudeCodeDispatcher` shared by every node in the flow. |
| `wiki_search` | `DevLoopWikiSearch \| None` | `None` | Optional :class:`DevLoopWikiSearch` used to inject ranked repo context into the dispatch. Best-effort — a ``None`` search, or a search that finds nothing, simply yields no context. |
| `ideation_max_rounds` | `int \| None` | `None` | Override for ``conf.DEV_FLOW_IDEATION_MAX_ROUNDS``. ``None`` (default) reads the conf key at execute time. |
| `model` | `str \| None` | `None` | FEAT-486 — model for this (research-primary) seat, replacing the ``claude-sonnet-4-6`` literal this node used to hardcode in its dispatch profile. ``None`` (default) reads ``conf.DEV_FLOW_IDEATION_MODEL`` at dispatch time, itself defaulting to ``claude-opus-5``. Normally supplied by ``DevFlowModelPlan.research_primary`` through the factory. |
| `coordinator` | `ComplementaryResearchCoordinator \| None` | `None` | Optional :class:`ComplementaryResearchCoordinator` (FEAT-482). ``None`` (default) means no complementary research partner ever runs — the dispatch payload's partner fields stay empty, matching pre-feature behavior exactly. When provided, it is called on round 1 only; it never raises (it owns its own degradation), so a disabled/degraded/timed-out partner simply yields empty partner fields too. |
| `extra_mcp_servers` | `dict[str, Any] \| None` | `None` | Optional extra MCP server configs (same shape as ``ClaudeCodeDispatchProfile.mcp_servers``) merged UNDER the built-in ``wikitoolkit`` entry — on a key collision the built-in wins (with a warning). Use this to expose the FEAT-485 ``parrot mcp-local <toolkit>`` servers to the research-primary seat. ``None`` (default) keeps the dispatch profile byte-identical to pre-seam behavior. |
| `extra_mcp_tools` | `list[str] \| None` | `None` | Optional explicit ``mcp__...`` allow rules for the extra servers, appended to ``allowed_tools``. ``None`` (default) derives one server-level ``mcp__<name>`` rule per extra server. Ignored when ``extra_mcp_servers`` is unset. |
| `name` | `str` | `'ideation'` | Node id, default ``"ideation"``. |

### Method `IdeationNode.execute`

Run the ideation phase and return the resulting :class:`FeatureBrief`.

Reads ``dev_brief`` / ``run_id`` / ``session_host`` from the shared
state; writes ``ideation_output`` and ``feature_brief``.

`execute(ctx: FlowContext | dict[str, Any], deps: DependencyResults | None = None, **kwargs: Any) -> FeatureBrief`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `FlowContext \| dict[str, Any]` |  | Flow context (``FlowContext`` or plain dict in tests). |
| `deps` | `DependencyResults \| None` | `None` | Dependency results (unused — routing is edge-driven). |
| `**kwargs` | `Any` | `{}` | Extra execution context (ignored). |

Returns: `FeatureBrief` — class:`FeatureBrief` pointing at the committed document, also published to ``ctx["feature_brief"]`` — the exact key ``PlannerNode`` reads.

Raises:

- `ValueError` — ``ctx["dev_brief"]`` is missing or is not a
natural-language :class:`DevRequestBrief` (this node is only
reachable for the ``enhancement``/``new_feature`` intents).
- `RuntimeError` — An Open-Questions gate was rejected or expired, the
subagent reported ``committed=False``, or the document it
reported cannot be read.
