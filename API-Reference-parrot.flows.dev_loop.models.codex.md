# parrot.flows.dev_loop.models.codex

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_loop/models/codex.py)

Codex dispatch/review profiles for the dev-loop flow (FEAT-129/270/375).

## Class `CodexAdversarialReviewProfile`

Advisory review profile for the Codex adversarial second-opinion (FEAT-375).

Read-only, neutral-brief, no-writes profile: the dispatcher runs
``codex exec review`` (or ``codex exec resume --last``) in a read-only
sandbox with the ``sdd-secondopinion`` subagent brief, which by
construction never receives the primary agent's reasoning.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `subagent` | `Literal['sdd-secondopinion']` |  |
| `sandbox` | `Literal['read-only']` |  |
| `approval_policy` | `Literal['never']` |  |
| `review_scope` | `Literal['uncommitted', 'base', 'commit']` |  |
| `review_base` | `str` |  |
| `review_commit` | `str` |  |
| `resume_last` | `bool` |  |
| `timeout_seconds` | `int` |  |
| `ignore_user_config` | `bool` |  |

## Class `CodexCodeDispatchProfile`

Declarative profile consumed by ``CodexCodeDispatcher.dispatch()``.

The v1 Codex integration is intentionally scoped to Development. The
profile still keeps ``subagent`` explicit so the dispatcher can load the
same SDD subagent prompt body used by the Claude Code path.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `subagent` | `Literal['sdd-worker', 'sdd-secondopinion', 'sdd-coder']` | `'sdd-worker'` |  |
| `model` | `str` | `'gpt-5.5'` |  |
| `sandbox` | `Literal['read-only', 'workspace-write', 'danger-full-access']` | `'workspace-write'` |  |
| `approval_policy` | `Literal['untrusted', 'on-request', 'never']` | `'never'` |  |
| `timeout_seconds` | `int` | `1800` |  |
| `reasoning_effort` | `Optional[Literal['minimal', 'low', 'medium', 'high', 'xhigh']]` | `None` | Emitted as ``-c model_reasoning_effort=<x>``. None keeps the operator's ~/.codex/config.toml value. |
| `ignore_user_config` | `bool` | `False` | When True, pass --ignore-user-config. Development dispatches default to False (FEAT-563) so the tracked project .codex/hooks.json test-scope guard applies; review profiles pin True so reviewers stay isolated. |
| `ignore_rules` | `bool` | `False` | When True, pass --ignore-rules. Defaults to False so repository AGENTS.md / rules still guide the coding agent. |

## Class `CodexCodeReviewProfile`

Review profile for the Codex code review dispatcher (FEAT-270).

Inherits ``CodexCodeDispatchProfile`` so it carries the ``ignore_user_config``
and ``ignore_rules`` fields that ``CodexCodeDispatcher._build_command()`` accesses.
Overrides defaults for the write-enabled review use case.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `subagent` | `Literal['sdd-worker']` |  |
| `model` | `str` |  |
| `sandbox` | `Literal['read-only', 'workspace-write', 'danger-full-access']` |  |
| `approval_policy` | `Literal['untrusted', 'on-request', 'never']` |  |
| `timeout_seconds` | `int` |  |
| `ignore_user_config` | `bool` |  |
