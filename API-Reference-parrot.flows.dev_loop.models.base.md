# parrot.flows.dev_loop.models.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_loop/models/base.py)

Pydantic v2 contracts for the dev-loop orchestration flow (FEAT-129).

This module is the foundation for ``parrot.flows.dev_loop``. Every other
sub-module (dispatcher, nodes, flow factory, streaming multiplexer)
imports its data structures from here.

The module intentionally has **zero internal dependencies** beyond the
Pydantic v2 runtime. In particular, it MUST NOT import anything from
``claude_agent_sdk`` at top level so that ``import parrot.flows.dev_loop``
succeeds even when the optional ``[claude-agent]`` extra is not installed.

See ``sdd/specs/dev-loop-orchestration.spec.md`` §2 "Data Models" for the
authoritative contracts.
See ``sdd/specs/feat-129-upgrades.spec.md`` §3 Module 1 for the FEAT-132
``WorkBrief`` rename and ``kind`` field.

## Attribute `AcceptanceCriterion`

## Class `AdversarialFinding`

A finding from an advisory reviewer, awaiting or carrying a triage disposition (FEAT-375).

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `source` | `str` |  |
| `disposition` | `Optional[Literal['confirm', 'reject', 'escalate']]` |  |
| `triage_reason` | `str` |  |
| `finding_id` | `str` |  |

## Attribute `Brief`

## Attribute `BugBrief`

## Alias `ChangeSet`

Re-exported from [`parrot.flows.dev_loop.session_state.ChangeSet`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `ChangedFile`

Re-exported from [`parrot.flows.dev_loop.session_state.ChangedFile`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `CheckedPattern`

Re-exported from [`parrot.memory.dynamics.models.CheckedPattern`](API-Reference-parrot.memory.dynamics.models).

## Class `CodeReviewFinding`

A single finding from the code review (FEAT-270).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  |  |
| `severity` | `Literal['critical', 'major', 'minor', 'nit']` |  |  |
| `file` | `str` | `''` |  |
| `line` | `int` | `0` |  |

## Class `CodeReviewVerdict`

Extended verdict emitted by all code review dispatchers (FEAT-270).

Public replacement for the previous ``_CodeReviewVerdict`` private model
in ``nodes/qa.py``. A verdict with no findings and no modified files is a
pass, matching the old model's backward-compatible defaults.

The ``findings`` validator coerces plain strings (the format the old model
accepted) into ``CodeReviewFinding(message=s, severity="minor")`` so an LLM
that returns the legacy format doesn't fail Pydantic validation.

``findings`` is ``SerializeAsAny``-wrapped (FEAT-375 code-review fix) so
that subclass instances — e.g. ``AdversarialFinding``, tagged with
``source``/``disposition``/``triage_reason`` by the advisory reviewers —
keep those extra fields when this verdict is ``.model_dump()``'d, instead
of being silently truncated down to the base ``CodeReviewFinding`` shape.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `passed` | `bool` | `True` |  |
| `findings` | `List[SerializeAsAny[CodeReviewFinding]]` |  |  |
| `summary` | `str` | `''` |  |
| `files_modified` | `List[str]` |  |  |

## Class `CriterionResult`

Result of running a single acceptance criterion in QA.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `kind` | `Literal['flowtask', 'shell', 'manual']` | `'shell'` |  |
| `exit_code` | `int` | `0` |  |
| `duration_seconds` | `float` | `0.0` |  |
| `stdout_tail` | `str` |  |  |
| `stderr_tail` | `str` |  |  |
| `passed` | `bool` |  |  |

## Attribute `DevAgentBackend`

## Class `DevAgentPoolConfig`

Declares the pool of dev sub-agents for a dev-loop run (FEAT-323).

Travels on ``WorkBrief.dev_agents`` / ``dev_isolation``, or is parsed
from the ``DEV_LOOP_DEV_AGENTS`` / ``DEV_LOOP_DEV_ISOLATION`` env
vars. When absent entirely, ``DevelopmentNode`` runs the single-agent
path unchanged.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agents` | `List[DevAgentSpec]` |  | Dev-agent specs that make up the pool. |
| `isolation_mode` | `Literal['shared', 'isolated']` | `'shared'` | 'shared': all dispatches share the single worktree (precondition: disjoint task files). 'isolated': one sub-worktree per worker, merged sequentially back to the feature branch. |

## Class `DevAgentSpec`

A single dev-agent declaration inside a ``DevAgentPoolConfig``.

Materialized by the pool builder into an existing
``DevLoopCodeDispatcher`` instance; ``count`` replicas of the same
backend/model share the same dispatcher (and its semaphore).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `DevAgentBackend` |  | Backend → existing dispatcher (claude-code, codex, ...). |
| `model` | `str` | `''` | '' ⇒ use the backend's default model. |
| `count` | `int` | `1` | Number of replicas of this spec in the pool. |
| `escalation_model` | `str` | `''` | FEAT-377 TASK-1912 (G3): model used on retry/redispatch instead of `model` — same backend, stronger tier (e.g. 'claude-code' sonnet -> opus). Consulted by DevAgentPool.run_wave's single retry AND the QA repair-loop's development redispatch (attempt >= 2). '' (default) disables escalation — the retry uses `model`, byte-identical to pre-TASK-1912 behavior. No built-in per-backend ladder in v1 (decided 2026-07-26, spec §8) — explicit only. |

## Class `DevelopmentOutput`

Structured output from the ``sdd-worker`` dispatch.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `files_changed` | `List[str]` |  | EVERY file this dispatch created, modified, or deleted — repo-relative paths (e.g. 'packages/ai-parrot/src/parrot/loaders/base.py'). This MUST include the test modules you created or edited, not just the source files: downstream QA scopes the test run to these paths, so a test module you omit here is a test that never runs. Derive the list from `git diff --name-only <base>...HEAD` plus `git status --porcelain`, never from memory. |
| `commit_shas` | `List[str]` |  |  |
| `summary` | `str` |  |  |
| `checked_patterns` | `list[CheckedPattern]` |  | Untrusted checked-pattern claims from this delivery. The coder engine must match them to its own attempt, exposure, and validation evidence before using them for a memory review. |
| `incomplete_tasks` | `List[str]` |  | TASK-NNN ids that could not be completed after a retry (FEAT-323 pool mode). Empty for the single-agent path and for back-compat with pre-FEAT-323 payloads. |
| `worker_summaries` | `List[WorkerSummary]` |  | Per-worker summaries when dispatched via a ``DevAgentPool`` (FEAT-323). Empty for the single-agent path. |
| `merge_performed` | `bool` | `False` | True only when a ``SubWorktreeManager`` actually merged at least one wave of sub-worktrees back into the integrated feature worktree (pool path, ``isolation_mode='isolated'``). False for the single-agent path, for ``isolation_mode='shared'`` (no sub-worktrees exist, so nothing is ever merged), and for any payload an agent emits itself — an ``sdd-worker`` dispatch has no way to know whether the orchestrator will merge anything afterwards. Read by ``SynthesisNode`` to decide whether post-merge reconciliation has anything to reconcile at all. |
| `lessons` | `List[LessonDraft]` |  | Candidate lessons learned during this attempt. |

## Class `DispatchEvent`

Envelope for stream-json events published to Redis.

The dispatcher wraps every SDK message and every lifecycle transition
in a ``DispatchEvent`` and ``XADD``s it to
``flow:{run_id}:dispatch:{node_id}``. The streaming multiplexer
consumes the same envelope on the way out to the UI.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['dispatch.queued', 'dispatch.started', 'dispatch.message', 'dispatch.tool_use', 'dispatch.tool_result', 'dispatch.output_invalid', 'dispatch.failed', 'dispatch.completed']` |  |  |
| `ts` | `float` |  | POSIX timestamp seconds. |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `payload` | `Dict[str, Any]` |  | Raw SDK event dict, or error context. |

## Class `DispatchLabels`

Identity of the work a dispatch is doing (FEAT-496).

Stamped onto every ``DispatchEvent`` payload published during the
dispatch, so any single event answers "what task, which seat, which
agent". Every field defaults to empty — a dispatch without labels
publishes exactly the payloads it publishes today, minus the labels.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `task_id` | `str` | `''` |  |
| `task_title` | `str` | `''` |  |
| `task_file` | `str` | `''` |  |
| `seat` | `str` | `''` |  |
| `agent` | `str` | `''` |  |
| `model` | `str` | `''` |  |
| `subagent` | `str` | `''` |  |
| `judge_id` | `str` | `''` |  |
| `attempt` | `int` | `1` |  |

### Method `DispatchLabels.as_payload`

Return only the non-empty fields, never padding a payload with blanks.

`as_payload() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — A dict of non-default field values suitable for merging into a dispatch event payload. ``attempt`` is included only when it is greater than ``1`` (the default first-attempt value).

## Class `FeatureBrief`

Document-based intake for the feature-mode dev-loop topology.

Unlike :class:`WorkBrief` (log-driven bug/enhancement/new_feature
triage), a ``FeatureBrief`` points at an existing SDD document
(brainstorm, proposal, or already-resolved spec) and lets
``PlannerNode`` generate whatever SDD artifacts are still missing
(spec via ``/sdd-spec``, task index via ``/sdd-task``) plus the
feature worktree. Jira is optional end-to-end in feature-mode: only
linked when ``jira_issue_key`` is populated.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['feature']` | `'feature'` |  |
| `document_path` | `str` |  | Path to the brainstorm/proposal/spec markdown driving this run. Must exist and be a readable file — validated eagerly at model construction so an invalid brief fails before any dispatch. |
| `document_kind` | `Literal['brainstorm', 'proposal', 'spec']` |  | Which SDD phase the document represents. 'spec' skips PlannerNode's /sdd-spec step and goes straight to /sdd-task (or validates an existing task index). |
| `jira_issue_key` | `Optional[str]` | `None` | Optional Jira issue key. Feature-mode never creates a Jira issue; when set, downstream nodes only link/transition/comment on the existing ticket. |
| `dev_agents` | `Optional[List[DevAgentSpec]]` | `None` | Optional explicit dev-agent pool. When unset, PlannerNode derives the pool from the width of the first ``TaskScheduler`` wave, capped at ``development_pool_max``. |
| `judge_panel` | `Optional['JudgePanelConfig']` | `None` | Optional QA judge-panel override. When unset, ``JudgePanelReviewDispatcher`` uses ``default_judge_panel()`` or the ``DEV_LOOP_JUDGE_PANEL`` conf key. |

## Class `FeedbackDecision`

Structured output from the ``sdd-feedback`` dispatch.

The LLM only *proposes* a decision — :class:`FeedbackRouterNode`
re-checks the deterministic ``accept_with_notes`` envelope and the
``DEV_LOOP_QA_MAX_RETRIES`` stop rule in Python, post-parse, and
downgrades the decision when the proposal violates either.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `decision` | `Literal['retry', 'escalate', 'accept_with_notes']` |  |  |
| `dev_brief` | `str` | `''` | Actionable brief injected into the retry dispatch. |
| `notes` | `str` | `''` | Appended to the PR body when decision='accept_with_notes'. |

## Class `FlowtaskCriterion`

Run a Flowtask YAML/JSON pipeline and assert its exit code.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['flowtask']` |  |
| `task_path` | `str` |  |
| `args` | `List[str]` |  |

## Attribute `JudgeBackend`

## Class `JudgePanelConfig`

N-judge QA panel configuration for :class:`JudgePanelReviewDispatcher`.

Simple majority decision; a tie or an abstention that breaks
majority escalates (fail-closed) rather than passing by default.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `judges` | `List[JudgeSpec]` |  |  |
| `decision` | `Literal['majority']` | `'majority'` |  |

## Class `JudgeSpec`

A single judge declaration inside a :class:`JudgePanelConfig`.

``agent`` is validated eagerly against :data:`JudgeBackend` so a
misconfigured ``DEV_LOOP_JUDGE_PANEL`` (or a programmatic
``JudgePanelConfig``) fails at config-load time with a clear message
instead of surfacing as a swallowed
``asyncio.gather(..., return_exceptions=True)`` failure deep inside
``JudgePanelReviewDispatcher.review()`` at dispatch time (code-review
finding). The Literal alone already rejects an unknown backend; the
explicit validator exists so the error NAMES the supported set.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `JudgeBackend` |  | Review backend (claude-code, codex, mantle). |
| `model` | `str` | `''` | '' ⇒ use the backend's default model. |

## Alias `LessonDraft`

Re-exported from [`parrot.knowledge.wiki.experience.models.LessonDraft`](API-Reference-parrot.knowledge.wiki.experience.models).

## Class `LogSource`

A pointer to a log location that ``ResearchNode`` will fetch.

The ``inline`` kind carries the log content itself: use it when the
reporter pastes a stack trace, log excerpt, or error message directly
instead of pointing at a CloudWatch group, ES index, or file on disk.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['cloudwatch', 'elasticsearch', 'attached_file', 'inline']` |  |  |
| `locator` | `str` |  | Log-group name, ES index, or file path depending on `kind`. For `inline`, the raw pasted log/stack-trace/error text itself. |
| `time_window_minutes` | `int` | `60` |  |

## Class `ManualCriterion`

Human-readable acceptance statement that the QA subagent must NOT run.

Used for criteria that are inherently subjective or require human
judgement ("the dashboard renders without flicker", "the migration
note in the PR mentions both downtime and rollback"). The
:class:`QANode` filters these out before dispatch, then re-appends a
synthesized :class:`CriterionResult` with ``kind="manual"`` and
``passed=True`` so the deterministic gate does not block the flow.
The text is also embedded in the Jira ticket description and in
``QAReport.notes`` so the human reviewer can sign off explicitly.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['manual']` | `'manual'` |  |
| `name` | `str` |  | Short identifier for the criterion. |
| `text` | `str` |  | Human-readable statement the reviewer must verify. |
| `blocking` | `bool` | `False` | FEAT-322: when True, QANode opens a blocking manual_criterion HITL gate and awaits its resolution before returning — the run pauses (phase='awaiting_gate') until a human approves/rejects or the gate's TTL expires. Default False preserves today's behavior exactly: the criterion is synthesized as passed=True without blocking (see QANode._merge_manual_results). |

## Class `PerspectiveSynthesis`

Deterministic merge of primary + adversarial verdicts (FEAT-375 G7).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agreements` | `List[AdversarialFinding]` |  |  |
| `disagreements` | `List[AdversarialFinding]` |  |  |
| `judge_summary` | `str` | `''` |  |

## Class `PlannerOutput`

Structured output from the ``sdd-planner`` dispatch.

Mirrors :class:`ResearchOutput`'s field shape (minus the
always-present Jira key, since feature-mode Jira is optional and
never created by the planner).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spec_path` | `str` |  | Path to the spec, inside the worktree. |
| `task_index_path` | `str` |  | Path to the per-spec task index JSON. |
| `feat_id` | `str` |  | e.g. 'FEAT-378' |
| `branch_name` | `str` |  | e.g. 'feat-378-devloop-enhancement' |
| `worktree_path` | `str` |  | Absolute on-disk worktree path. |
| `repo_path` | `str` | `''` | Absolute path of the primary repository the Development node will `cd` into. Defaults to '' — callers fall back to ``worktree_path``. |
| `jira_issue_key` | `Optional[str]` | `None` | Passed through from ``FeatureBrief.jira_issue_key`` when present. The planner NEVER creates a Jira issue. |
| `suggested_pool` | `Optional[DevAgentPoolConfig]` | `None` | Pool sized from the first ``TaskScheduler`` wave width. |

## Class `QAReport`

Structured output from the ``sdd-qa`` dispatch.

The QA node returns this payload regardless of pass/fail; the *flow*
decides routing based on ``passed``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `passed` | `bool` |  |  |
| `criterion_results` | `List[CriterionResult]` |  |  |
| `lint_passed` | `bool` |  |  |
| `lint_output` | `str` | `''` |  |
| `notes` | `str` | `''` |  |
| `code_review_passed` | `bool` | `True` | Result of the additive `sdd-codereview` gate (FEAT-250). Defaults to True so legacy QA paths that do not run code-review are unaffected. The final `passed` is ``deterministic_passed and code_review_passed``. |
| `code_review_findings` | `List[str]` |  | Qualitative findings emitted by the code-review gate. |
| `attempt` | `int` | `1` | FEAT-377 TASK-1910: which QA attempt produced this report (1-based). Lives ON the report — not merely in shared state — because the engine's `cel_evaluator` coerces the node result via `model_dump()`, so the qa→development retry / qa→failure_handler exhaustion CEL predicates can only reference fields on `QAReport` itself. |

## Class `RepoSpec`

A git repository the dev-loop run operates on.

Declared on the flow config (``DEV_LOOP_REPOS``); the repo-provisioning
step clones/pulls each spec under ``DEV_LOOP_REPO_BASE_PATH`` before the
Development node runs.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `alias` | `str` |  | Short name; also the clone directory name under the base path. |
| `url` | `str` |  | HTTPS URL or 'owner/name' slug to clone. |
| `branch` | `str` | `'main'` | Base branch to clone and branch from. |
| `private` | `bool` | `False` | When True, use the toolkit's token / `gh` auth for the clone. |

### Method `RepoSpec.alias_is_safe_dirname`

Reject alias values that could escape the clone base directory.

Guards against path-traversal attacks when the JSON form of
``DEV_LOOP_REPOS`` is used (e.g. ``{"alias": "../../etc", ...}``).

`alias_is_safe_dirname(v: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` | `str` |  | Raw alias value. |

Returns: `str` — The alias unchanged if it is safe.

Raises:

- `ValueError` — If the alias contains path separators, starts with
a dot, or is one of the reserved names ``.`` / ``..``.

## Class `ResearchOutput`

Structured output from the ``sdd-research`` dispatch.

The research subagent creates the Jira ticket, the spec, the worktree
and (optionally) initial task artifacts, then emits this payload.

The model accepts a small set of common aliases under
``populate_by_name=True`` so subagent outputs that drift on field
names (``jira_key``, ``feature_id``, ``branch``, ``worktree``) still
validate. Pydantic's serialiser keeps the canonical names on
output.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `jira_issue_key` | `str` |  | e.g. 'OPS-4321' |
| `spec_path` | `str` |  | Path to the spec, inside the worktree. |
| `feat_id` | `str` |  | e.g. 'FEAT-130' |
| `branch_name` | `str` |  | e.g. 'feat-130-fix-customer-sync' |
| `worktree_path` | `str` |  | Absolute on-disk worktree path. |
| `repo_path` | `str` | `''` | Absolute path of the primary cloned repository the Development node will `cd` into. Set by the repo-provisioning step (FEAT-250). Defaults to '' for back-compat; when empty, callers fall back to ``worktree_path``. |
| `log_excerpts` | `List[str]` |  | Short, redacted log excerpts gathered during research. |
| `base_branch` | `str` | `''` | Branch this run's branch was cut from, resolved deterministically by ResearchNode from the COMMITTED spec frontmatter — never from the subagent's self-report. '' means unresolved; handoff nodes must block rather than guess a default (FEAT-466). |
| `index_path` | `str` | `''` | Explicit task-index path inside the worktree, e.g. 'sdd/briefs/<slug>.index.json' for a FEAT-698 brief run. '' means no explicit index: DevelopmentNode falls back to the per-spec index scan keyed by feat_id. |

## Class `RevisionBrief`

Input to a revision-mode run (no new PR; update an existing one).

Built by the PR-comment / PR-review webhook handler and passed to
``DevLoopRunner.run_revision(...)``. The revision flow enters at the
Development node with ``cwd=repo_path`` (the existing clone + branch),
re-runs QA, then pushes to the same branch and comments on the same PR.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_path` | `str` |  | Existing clone on disk (the Development node's cwd). |
| `branch` | `str` |  | Existing feature branch already checked out. |
| `pr_number` | `int` |  | The open draft PR to update. |
| `repository` | `str` |  | 'owner/name' of the repository. |
| `jira_issue_key` | `str` |  | Linked Jira issue key. |
| `feedback` | `str` |  | The reviewer comment text to act on. |
| `head_sha` | `str` |  | Head SHA at trigger time; used for dedup (mirrors GitHubReviewer). |
| `acceptance_criteria` | `Optional[List[AcceptanceCriterion]]` | `None` | The original feature's acceptance criteria (FEAT-377 TASK-1908). When present and non-empty, `run_revision` re-verifies them alongside the lint gate instead of running lint-only. `None` (the default) preserves legacy lint-only revision QA exactly — no caller populates this yet; graph memory write-back (TASK-1915) is the intended future source. |

## Alias `SeatUsageSummary`

Re-exported from [`parrot.flows.dev_loop.session_state.SeatUsageSummary`](API-Reference-parrot.flows.dev_loop.session_state).

## Class `ShellCriterion`

Run an allow-listed shell command and assert its exit code.

The command head (first whitespace-separated token) is validated by
``BugIntakeNode`` against the ``ACCEPTANCE_CRITERION_ALLOWLIST``
setting at intake time.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `kind` | `Literal['shell']` |  |
| `command` | `str` |  |

## Class `SynthesisReport`

Structured output from the ``SynthesisNode`` reconciliation dispatch.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `consistent` | `bool` |  | False when the synthesis agent found unresolved inter-worker inconsistencies or the integration pytest run failed. |
| `adjustments` | `List[str]` |  | Reconciliation adjustments the agent made/committed. |
| `summary` | `str` | `''` |  |

## Class `TaskScopedBrief`

Per-dispatch brief for a single task, used by the ``DevAgentPool``.

Wraps the (single, shared) ``ResearchOutput`` with the ``task_id`` the
dispatched sub-agent must implement in isolation, per the
``sdd-worker.md`` conditional instruction (FEAT-323 Module 7).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `research` | `ResearchOutput` |  |  |
| `task_id` | `str` |  | TASK-NNN id this dispatch must implement. |
| `coder_feedback` | `str` | `''` | Confirmed corrections from this coder model's prior deliveries. |
| `validation_verdict` | `str` | `''` | Rendered engine validation verdict of the failed previous attempt (FEAT-709 same-seat repair); empty on a first attempt. |
| `experience_briefing` | `str` |  | Known pitfalls for this task. |
| `task_file` | `str` | `''` | Repo-relative path of the task's markdown artifact, e.g. 'sdd/tasks/active/TASK-2719-tests-fable-research-primary.md'. Read THIS path — do NOT reconstruct the filename from `task_id`: the slug is per-task and is NOT the feature slug, so a reconstructed name is a guess that costs a turn. Empty when the per-spec index entry carries no `file`. |

## Class `TriageBrief`

Brief for the primary worker's triage dispatch (FEAT-375).

Neutral by construction: carries only the advisory findings, the
acceptance criteria, and the worktree path — no field for the caller's
reasoning, so ratification of the adversarial reviewer is structurally
impossible.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `findings` | `List[AdversarialFinding]` |  |  |
| `acceptance_criteria` | `List[AcceptanceCriterion]` |  |  |
| `worktree_path` | `str` |  |  |
| `summary` | `str` | `''` |  |

## Class `TriageReport`

Every input finding MUST appear with a disposition — none dropped (FEAT-375).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `findings` | `List[AdversarialFinding]` |  |  |
| `files_modified` | `List[str]` |  |  |
| `summary` | `str` | `''` |  |

## Class `WorkBrief`

User-facing input contract for the dev-loop flow.

Renamed from ``BugBrief`` in FEAT-132. The legacy name is preserved as
a module-level alias (``BugBrief = WorkBrief``) so existing
``from parrot.flows.dev_loop import BugBrief`` callers keep working
without edits.

Field declaration order is intentional: ``kind`` is first so the JSON
schema rendered by the dispatcher's ``_build_prompt`` surfaces it at
the top of the field list.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `WorkKind` | `'bug'` | Intake classification: 'bug' for defect triage, 'enhancement' for changes to existing behaviour, 'new_feature' for net-new capability. Picked up by IntentClassifierNode for routing and by ResearchNode for Jira issuetype selection. |
| `summary` | `str` |  | Short human-readable headline. Becomes the Jira ticket `summary` field, which Atlassian caps at 255 characters. |
| `description` | `str` | `''` | Long-form incident details (steps to reproduce, hypotheses, links). Embedded in the Jira ticket description; never forwarded to the `summary` field. |
| `affected_component` | `str` |  |  |
| `log_sources` | `List[LogSource]` |  |  |
| `acceptance_criteria` | `List[AcceptanceCriterion]` |  |  |
| `escalation_assignee` | `str` |  | Jira accountId or email of the failure escalation assignee. |
| `reporter` | `str` |  | Jira accountId or email of the original human reporter. |
| `existing_issue_key` | `Optional[str]` | `None` | Optional Jira issue key (e.g. 'NAV-8241') the caller knows tracks this incident already. When set, ResearchNode skips the create-issue step and posts a re-triggered comment on the named ticket instead. When unset, ResearchNode searches the project for an open ticket with a matching summary before falling back to creating a new one. |
| `dev_agents` | `Optional[List['DevAgentSpec']]` | `None` | Optional per-run dev-agent pool declaration (FEAT-323). When set, ``DevelopmentNode`` dispatches this pool of sub-agents instead of the single-agent path. Falls back to the ``DEV_LOOP_DEV_AGENTS`` env var, then to the single-agent behaviour, when unset. |
| `dev_isolation` | `Optional[Literal['shared', 'isolated']]` | `None` | Optional per-run isolation mode override for the dev-agent pool (FEAT-323). Falls back to ``DEV_LOOP_DEV_ISOLATION``, then to ``DevAgentPoolConfig.isolation_mode`` (default 'shared'), when unset. |
| `flow_type` | `Optional[Literal['feature', 'hotfix']]` | `None` | FEAT-466 per-run override of the SDD flow type. None ⇒ derive from `kind` (bug ⇒ hotfix, otherwise feature). |
| `base_branch` | `Optional[str]` | `None` | FEAT-466 per-run override of the base branch. None ⇒ derive from `flow_type`/`kind` (hotfix ⇒ main, feature ⇒ dev). |

## Attribute `WorkKind`

## Class `WorkerSummary`

Per-worker summary emitted by a ``DevAgentPool`` dispatch wave.

One instance per sub-agent in the pool (FEAT-323), aggregated onto
``DevelopmentOutput.worker_summaries`` by ``DevelopmentNode`` when it
runs in pool mode.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `worker_id` | `str` |  | Synthetic node id, e.g. 'development.w1'. |
| `agent` | `str` |  | Backend used for this worker, e.g. 'codex'. |
| `model` | `str` |  | Model name/id used by this worker. |
| `tasks_completed` | `List[str]` |  | TASK-NNN ids completed by this worker. |
| `tasks_failed` | `List[str]` |  | TASK-NNN ids that failed on this worker. |
| `summary` | `str` | `''` | Free-text summary from the worker. |

## Function `default_judge_panel`

Return the resolved default 3-judge panel (spec §2).

claude-code/claude-sonnet-4-6 (write-enabled) + codex/gpt-5.5 and
mantle/gpt-5.6-sol (both read-only adversarial seats, dispatched via
the ``sdd-secondopinion`` profile and ``BedrockMantleClient``
respectively).

The third seat used to be ``gemini/auto``. It is now ``mantle``: the
Gemini/``agy`` family is banned from every reviewer role (see
:data:`JudgeBackend`), and the panel must stay at THREE judges rather
than simply losing one. ``JudgePanelReviewDispatcher.review()`` is
fail-closed on ``errored_count * 2 >= panel_size``, so a two-judge
panel would (a) require unanimity to pass and (b) collapse to
``passed=False`` the moment a single judge hit an infra error —
exactly the Gemini ``IneligibleTierError`` failure mode that motivated
the removal. Three judges keep a real 2-of-3 majority and tolerate one
judge being down.

`default_judge_panel() -> JudgePanelConfig`

Returns: `JudgePanelConfig` — The default :class:`JudgePanelConfig`.

## Function `parse_brief`

Parse a raw brief dict into a :class:`WorkBrief` or :class:`FeatureBrief`.

Loader shim around the ``Brief`` discriminated union: routes on the
``kind`` field when present (``"feature"`` → ``FeatureBrief``,
anything else → ``WorkBrief``), and falls back to ``WorkBrief`` when
``kind`` is absent entirely — preserving ``WorkBrief.kind``'s own
``"bug"`` default for pre-FEAT-378 callers (zero behavior change).

`parse_brief(data: Dict[str, Any]) -> Union[WorkBrief, FeatureBrief]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  | Raw brief mapping, e.g. loaded from YAML. |

Returns: `Union[WorkBrief, FeatureBrief]` — A validated ``WorkBrief`` or ``FeatureBrief`` instance.

Raises:

- `pydantic.ValidationError` — If the dict fails validation against
the resolved model.
