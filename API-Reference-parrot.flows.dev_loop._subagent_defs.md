# parrot.flows.dev_loop._subagent_defs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/_subagent_defs.py)

Loader for SDD subagent definitions used by the dev-loop dispatcher.

The dev-loop flow binds one of several subagents per dispatch:

* ``sdd-research`` — bug triage, Jira ticket, ``/sdd-spec``, ``/sdd-task``,
  worktree creation.
* ``sdd-worker`` — feature implementation inside the worktree.
* ``sdd-qa`` — deterministic acceptance verification under
  ``permission_mode="plan"``.
* ``sdd-codereview`` — read-only qualitative code-review gate (FEAT-250)
  under ``permission_mode="plan"``.
* ``sdd-secondopinion`` — read-only adversarial second-opinion review
  (FEAT-375): advisory findings only, never modifies files.
* ``sdd-planner`` — feature-mode document-driven planning (FEAT-378):
  generates missing SDD artifacts (spec/task index) and the feature
  worktree from a brainstorm/proposal/spec document.
* ``sdd-feedback`` — feature-mode QA-failure feedback routing (FEAT-378):
  read-only, proposes ``retry``/``escalate``/``accept_with_notes`` over a
  QAReport + judge-panel verdicts; the deterministic envelope and stop
  rule are enforced in Python, never trusted from the proposal alone.
* ``sdd-coder`` — task-scoped, code-only coder used by every FEAT-549
  seat; dual-sourced (repo twin at ``.claude/agents/sdd-coder.md``).

``load_subagent_definition`` reads the packaged SDD asset at
``parrot/sdd/_assets/claude/agents/<name>.md`` (FEAT-633 C2) — the ONLY
copy of every prompt that Claude Code also loads from ``.claude/agents/``.
That asset is generated from ``.claude/agents/`` by
``scripts/sdd/check_asset_sync.py --write`` and gated in CI, so it keeps
working when ``ai-parrot`` is installed as a wheel outside the repo.
``sdd-codereview`` is dev-loop-internal only (no ``.claude/agents/`` twin)
and is still read from ``_subagent_data/sdd-codereview.md``.

This module exposes a single helper, :func:`load_subagent_definition`,
that returns the **body** of a definition (with the YAML frontmatter
stripped) suitable for use as a plain ``system_prompt`` string when
constructing a programmatic ``claude_agent_sdk.AgentDefinition``.

## Alias `CODER_RULE_NAMES`

Re-exported from [`parrot.flows.conventions.CODER_RULE_NAMES`](API-Reference-parrot.flows.conventions).

## Alias `CONVENTIONS_PREAMBLE`

Re-exported from [`parrot.flows.conventions.CONVENTIONS_PREAMBLE`](API-Reference-parrot.flows.conventions).

## Alias `load_project_conventions`

Re-exported from [`parrot.flows.conventions.load_project_conventions`](API-Reference-parrot.flows.conventions).

## Function `load_subagent_definition`

Return the system-prompt body of an SDD subagent.

`load_subagent_definition(name: str, *, host: Literal['claude', 'google'] = 'claude') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | One of ``"sdd-research"``, ``"sdd-worker"``, ``"sdd-qa"``, ``"sdd-codereview"``, ``"sdd-secondopinion"``, ``"sdd-planner"``, ``"sdd-feedback"``, ``"sdd-coder"``. |
| `host` | `Literal['claude', 'google']` | `'claude'` | Prompt host. ``"google"`` reads the packaged Antigravity prompt at ``parrot/sdd/_assets/agents/agents/<name>/agent.md``. |

Returns: `str` — The Markdown body of the subagent definition with the YAML frontmatter stripped.

Raises:

- `ValueError` — If ``name`` is not one of the known subagents.
- `FileNotFoundError` — If the package-bundled data file is missing
(indicates a packaging error), or the requested host has no
packaged prompt.
