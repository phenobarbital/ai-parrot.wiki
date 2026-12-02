# parrot.flows.dev_loop.code_review

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/flows/dev_loop/code_review.py)

AbstractCodeReviewDispatcher ABC + factory (FEAT-270).

Decouples the QA node's code-review gate from any specific development
dispatcher. Concrete review dispatchers wrap the existing Claude/Codex
development dispatchers with a write-enabled review profile, allowing the
reviewer to fix issues it discovers and commit fixes to the worktree branch.

See ``sdd/specs/new-codereviewers.spec.md`` for the full design.

## Class `AbstractCodeReviewDispatcher`

ABC for all code review dispatchers.

Wraps an underlying development dispatcher (Claude/Codex) and
adds review-specific behavior: building the review prompt/profile,
enforcing the ``CodeReviewVerdict`` output contract (see
``parrot.flows.dev_loop.models``), and allowing the reviewer to fix +
commit issues it finds.

Concrete subclasses only need to implement ``build_review_profile()``
and set ``agent_name``; the ``review()`` dispatch + degrade loop is
handled by the ABC.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `agent_name` | `str` |  |
| `advisory` | `bool` | FEAT-375: True for reviewers that never modify files and whose findings must be triaged (CONFIRM/REJECT/ESCALATE) by the primary worker rather than trusted at face value. False (default) for the existing write-enabled reviewers (unchanged). |

### Method `AbstractCodeReviewDispatcher.review`

Run code review, optionally fix issues, return a verdict.

Delegates to the underlying development dispatcher's ``dispatch()``
with the review profile. On any infrastructure error, degrades to a
passing verdict with a nit-level finding noting the failure.

`review(*, brief: BaseModel, run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, round: str = '', labels: Optional[DispatchLabels] = None) -> CodeReviewVerdict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  | The review brief (acceptance criteria + worktree path). |
| `run_id` | `str` |  | The flow run id, used for the Redis stream key. |
| `node_id` | `str` |  | The flow node id, used for the Redis stream key. |
| `cwd` | `str` |  | Working directory for the review session. |
| `session_host` | `Optional[SessionHost]` | `None` | FEAT-322 — the run's ``SessionHost``, if any (threaded through to the underlying dispatcher so dispatch-level events fold into session state). |
| `round` | `str` | `''` | FEAT-378 — the QA round identifier (e.g. ``"qa-1"``), threaded through so :class:`JudgePanelReviewDispatcher` can stamp ``JudgeVerdictRecorded.round``. Unused by this base implementation and every non-panel dispatcher. |
| `labels` | `Optional[DispatchLabels]` | `None` | FEAT-496 — identity of the work this review is doing (e.g. ``judge_id`` for a panel judge). Display metadata only; forwarded to the underlying dispatcher's ``dispatch()`` and never affects the decision made here. |

Returns: `CodeReviewVerdict`

### Method `AbstractCodeReviewDispatcher.build_review_profile`

Return the dispatcher-specific review profile.

`build_review_profile() -> BaseModel`

Returns: `BaseModel`

## Class `ClaudeCodeReviewDispatcher`

Wraps :class:`ClaudeCodeDispatcher` with a write-enabled review profile.

Delegates to the ``sdd-codereview`` subagent (via the shared
``ClaudeCodeDispatcher``) with ``permission_mode="default"`` and the full
read/write tool set, allowing the reviewer to fix issues it finds and
commit the fixes to the worktree branch.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatcher` | `ClaudeCodeDispatcher` |  |  |
| `model` | `str \| None` | `None` |  |

### Method `ClaudeCodeReviewDispatcher.build_review_profile`

`build_review_profile() -> ClaudeCodeReviewProfile`

Returns: `ClaudeCodeReviewProfile`

## Class `CodeReviewDispatcherFactory`

Factory for creating code review dispatchers.

### Method `CodeReviewDispatcherFactory.register`

Decorator to register a code review dispatcher.

`register(name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

### Method `CodeReviewDispatcherFactory.create`

Create a code review dispatcher by name.

`create(name: str, **kwargs) -> AbstractCodeReviewDispatcher`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `AbstractCodeReviewDispatcher`

## Class `CodexAdversarialReviewDispatcher`

Read-only adversarial second-opinion reviewer (FEAT-375 G1).

Wraps :class:`CodexCodeDispatcher` with the read-only, neutral-brief
``CodexAdversarialReviewProfile``: unlike ``CodexCodeReviewDispatcher``,
this reviewer NEVER modifies files. Its findings are advisory only and
must be triaged (CONFIRM/REJECT/ESCALATE) by the primary worker
downstream (QANode, TASK-1903) rather than trusted or auto-applied.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatcher` | `CodexCodeDispatcher` |  |  |
| `model` | `str \| None` | `None` |  |
| `review_scope` | `str` | `'uncommitted'` |  |
| `review_base` | `str` | `''` |  |
| `review_commit` | `str` | `''` |  |

### Method `CodexAdversarialReviewDispatcher.build_review_profile`

`build_review_profile() -> CodexAdversarialReviewProfile`

Returns: `CodexAdversarialReviewProfile`

### Method `CodexAdversarialReviewDispatcher.review`

Run the advisory review, then enforce the no-writes contract.

Post-dispatch hardening (spec §2/§3 Module 4): ``files_modified`` is
forced to ``[]`` regardless of what the underlying dispatch reports
(the adversarial reviewer must never be trusted to have modified
anything — it runs in a read-only sandbox by profile, but this is
belt-and-suspenders), and every finding is tagged with this
reviewer's ``source`` so downstream triage can attribute it.

`review(*, brief: BaseModel, run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, round: str = '', labels: Optional[DispatchLabels] = None) -> CodeReviewVerdict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  |  |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `cwd` | `str` |  |  |
| `session_host` | `Optional[SessionHost]` | `None` |  |
| `round` | `str` | `''` |  |
| `labels` | `Optional[DispatchLabels]` | `None` |  |

Returns: `CodeReviewVerdict`

## Class `CodexCodeReviewDispatcher`

Wraps :class:`CodexCodeDispatcher` with a write-enabled sandbox profile.

Uses ``sandbox="workspace-write"`` and ``approval_policy="on-request"`` so
the reviewer can fix issues it finds and commit the fixes to the
worktree branch, mirroring the Claude reviewer's write-enabled behavior.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dispatcher` | `CodexCodeDispatcher` |  |  |
| `model` | `str \| None` | `None` |  |

### Method `CodexCodeReviewDispatcher.build_review_profile`

`build_review_profile() -> CodexCodeReviewProfile`

Returns: `CodexCodeReviewProfile`

## Class `JudgePanelReviewDispatcher`

N-judge QA panel: configurable majority-decision code review (FEAT-378).

Generalizes :class:`ParallelPerspectiveReviewDispatcher`'s single
hardcoded Claude-shaped judge (``_run_judge``, :460) into a
configurable panel: each judge in ``judges`` independently reviews the
SAME neutral ``brief`` via a dispatcher materialized by
``agent_builder.build_dispatcher()`` (mapping ``JudgeSpec`` →
``DevAgentSpec``), then verdicts are combined by simple majority.

Judge → review-dispatcher mapping: ``"claude-code"`` uses the
write-enabled :class:`ClaudeCodeReviewDispatcher`; ``"codex"`` uses
:class:`CodexAdversarialReviewDispatcher` — the adversarial,
``sdd-secondopinion``-profiled reviewer (spec §2: "adversarial =
sdd-secondopinion as a judge"); ``"mantle"`` uses
:class:`~parrot.flows.dev_loop.dispatchers.mantle.MantleAdversarialReviewDispatcher`,
read-only by construction over ``gpt-5.6-sol``. Any other value is
rejected by :data:`JudgeBackend` before it reaches here.

Decision rule (spec §2, fail-closed): ``passed`` = strict majority of
the NON-errored judges. A tie among active judges, OR an
abstention/infra-error that breaks majority (i.e. errored judges are
themselves a majority of the panel), escalates — ``passed=False`` —
rather than passing by default. All findings are tagged
``source=<judge backend>`` (``AdversarialFinding.source``, reusing the
``ParallelPerspectiveReviewDispatcher`` convention) so QANode's
existing CONFIRM/REJECT/ESCALATE triage path can attribute them.
``files_modified`` on the merged verdict is the deduplicated union of
every judge's own reported edits.

Concurrency note: this panel runs every judge concurrently against
the SAME ``cwd`` via ``asyncio.gather``, with no synchronization
between their edits. With the current :data:`JudgeBackend` set that
is no longer reachable in practice — ``"claude-code"`` is the only
write-enabled backend left, and ``"codex"``/``"mantle"`` are both
read-only adversarial seats — but a panel configured with two
``claude-code`` judges still hits it. Flagged, not solved.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `judges` | `Optional[List[JudgeSpec]]` | `None` |  |
| `decision` | `str` | `'majority'` |  |
| `redis_url` | `str` |  |  |
| `max_concurrent` | `int` | `4` |  |
| `stream_ttl_seconds` | `int` | `3600` |  |
| `config_getter` | `ConfigGetter` | `_default_config_getter` |  |

### Method `JudgePanelReviewDispatcher.build_review_profile`

Not applicable — :meth:`review` fans out to per-judge dispatchers.

`build_review_profile() -> BaseModel`

Returns: `BaseModel`

### Method `JudgePanelReviewDispatcher.with_judges`

Return a copy of this panel that votes with ``judges`` instead.

The panel dispatcher is built ONCE — at server start, or lazily by
``DevLoopRunner._feature_codereview_dispatcher`` — and then baked
into a flow topology that is itself cached and reused across runs.
A per-run judge override (``FeatureBrief.judge_panel``, which the
console's "Review & judges" tab populates) therefore cannot mutate
the shared instance without leaking into every other run sharing
it. This returns a new dispatcher carrying the same transport
settings (redis, concurrency, TTL, config getter) and nothing else
of the original's state, so the override is scoped to one run.

`with_judges(judges: List[JudgeSpec]) -> JudgePanelReviewDispatcher`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `judges` | `List[JudgeSpec]` |  | The judges this run should vote with; must be non-empty (an empty list means "no override" and is the caller's to filter out). |

Returns: `JudgePanelReviewDispatcher` — A new :class:`JudgePanelReviewDispatcher`.

Raises:

- `ValueError` — If ``judges`` is empty.

### Method `JudgePanelReviewDispatcher.review`

`review(*, brief: BaseModel, run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, round: str = '', labels: Optional[DispatchLabels] = None) -> CodeReviewVerdict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  |  |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `cwd` | `str` |  |  |
| `session_host` | `Optional[SessionHost]` | `None` |  |
| `round` | `str` | `''` |  |
| `labels` | `Optional[DispatchLabels]` | `None` |  |

Returns: `CodeReviewVerdict`

## Class `ParallelPerspectiveReviewDispatcher`

Composite reviewer: primary (write-enabled) + adversary, merged (FEAT-375 G7).

Runs the primary write-enabled reviewer and the codex-adversarial
reviewer concurrently on the same brief, then deterministically merges
their verdicts: findings that name the same file with a
whitespace/case-normalized-identical message are agreements (tagged
with both sources); everything else is a disagreement (tagged with its
single source). ``passed`` is the AND of both sides; ``files_modified``
is always the primary's (the adversary never modifies files).

An optional LLM-judge dispatch may append a synthesis narrative to the
merged verdict's ``summary`` — but only when explicitly enabled via
``judge_enabled=True`` with a ``judge_dispatcher`` provided. A failing
judge dispatch degrades silently (logged) to the deterministic merge.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `primary` | `AbstractCodeReviewDispatcher` |  |  |
| `adversary` | `AbstractCodeReviewDispatcher` |  |  |
| `judge_dispatcher` | `Optional[Any]` | `None` |  |
| `judge_enabled` | `bool` | `False` |  |

### Method `ParallelPerspectiveReviewDispatcher.build_review_profile`

Not applicable — :meth:`review` composes two reviewers directly.

`build_review_profile() -> BaseModel`

Returns: `BaseModel`

### Method `ParallelPerspectiveReviewDispatcher.review`

`review(*, brief: BaseModel, run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, round: str = '', labels: Optional[DispatchLabels] = None) -> CodeReviewVerdict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  |  |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `cwd` | `str` |  |  |
| `session_host` | `Optional[SessionHost]` | `None` |  |
| `round` | `str` | `''` |  |
| `labels` | `Optional[DispatchLabels]` | `None` |  |

Returns: `CodeReviewVerdict`
