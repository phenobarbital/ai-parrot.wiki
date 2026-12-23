# parrot.flows.dev_flow.complementary_research

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_flow/complementary_research.py)

``ComplementaryResearchCoordinator`` — the shared research seam (FEAT-482 Module 4).

The single seam both ``IdeationNode`` (dev_flow) and ``ResearchNode``
(dev_loop) call to fan a complementary research partner out alongside
their own primary Claude dispatch. This is the feature's **soft-
degradation boundary**: its contract is narrow and absolute — it returns
``Optional[ComplementaryFindings]`` and **never raises into a caller**.
Every failure (disabled, timeout, credential error, Bedrock outage,
structured-output parse failure, empty/trivial output, artifact
write/commit failure) becomes ``None`` (or ``document_path=""`` for the
write/commit case alone) plus a warning log and a ``partner.degraded``
event — never an exception.

Mirrors the best-effort contract of
``parrot.flows.dev_loop.wiki_search.DevLoopWikiSearch.build_research_context``
(``wiki_search.py:91``): "returns None on ANY internal error, never
raises." The composition shape (fan a second seat out, merge) mirrors
``ParallelPerspectiveReviewDispatcher`` (``code_review.py:341``), though
this coordinator wraps a single partner call under a deadline rather than
an ``asyncio.gather`` of two review seats.

**Concurrency note**: the primary Claude dispatch itself needs the
partner's findings as *input* (they ride in the first dispatch's payload),
so it can never run concurrently with ``coordinator.research()`` — that
would be a race, not a fan-out. What each calling node DOES run this
coordinator concurrently with is its own other best-effort context-
gathering work (wiki search, graph memory) via ``asyncio.gather``, since
this coordinator's own deadline (``DEV_FLOW_RESEARCH_PARTNER_TIMEOUT``,
default 600s) can dominate those calls' latency if awaited sequentially
after them. See ``IdeationNode.execute()`` and ``ResearchNode.execute()``
for the two call sites.

See ``sdd/specs/devflow-complementary-research.spec.md`` §3 Module 4.

## Class `ComplementaryResearchCoordinator`

Shared research seam for `IdeationNode` and `ResearchNode` (FEAT-482).

Resolves the configured research-partner backend, runs it under a
deadline, renders + commits `sdd/proposals/<slug>.research.md` on
success, and returns `ComplementaryFindings` — or `None` on ANY
failure, including when the seat is disabled. Never raises.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str \| None` | `None` | FEAT-486 — an explicit ``"gpt"``/``"nova"`` selection that bypasses the ``DEV_FLOW_RESEARCH_PARTNER`` config lookup in :meth:`research`. ``None`` (default) keeps the original conf-driven path byte-identical, INCLUDING the "unset ⇒ disabled" pure-addition guarantee. |
| `model` | `str \| None` | `None` | FEAT-486 — an explicit model id for the partner, forwarded to the constructed partner and used to stamp ``ComplementaryFindings.model``. ``None`` (default) resolves the per-backend conf key as before. |

### Method `ComplementaryResearchCoordinator.research`

Run the complementary research partner, or degrade to `None`.

`research(*, brief: BaseModel, question: str, cwd: str, slug: str, run_id: str, node_id: str, session_host: SessionHost | None = None) -> ComplementaryFindings | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  | The originating dev-flow/dev-loop brief, forwarded to the partner unchanged (never the primary seat's framing). |
| `question` | `str` |  | The research question posed to the partner. |
| `cwd` | `str` |  | The repo checkout — both the partner's read-only root and where `sdd/proposals/<slug>.research.md` is written/committed. |
| `slug` | `str` |  | The feature/request slug; names the artifact file. |
| `run_id` | `str` |  | The flow run id, logged for correlation only. |
| `node_id` | `str` |  | The flow node id, logged for correlation only. |
| `session_host` | `SessionHost \| None` | `None` | The run's `SessionHost`, if any — forwarded to the partner, otherwise unused by this coordinator. |

Returns: `ComplementaryFindings | None` — `ComplementaryFindings` on success, or `None` when the seat is disabled, times out, fails, returns empty/trivial output, or any other error occurs. NEVER raises.
