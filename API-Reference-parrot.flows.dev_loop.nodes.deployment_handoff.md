# parrot.flows.dev_loop.nodes.deployment_handoff

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/nodes/deployment_handoff.py)

DeploymentHandoffNode — push, open PR, transition Jira.

Implements **Module 8** of the dev-loop spec. Pure AI-Parrot — does NOT
call the dispatcher. After QA passes, this node:

1. Pushes the branch (``git push -u origin <branch_name>``).
2. Opens a PR. Primary path: ``gh pr create`` (when the CLI is on
   ``$PATH``). Fallback: a direct ``POST /repos/{owner}/{repo}/pulls``
   call via :mod:`aiohttp`. The fallback uses a personal access token
   from the environment (``GITHUB_TOKEN``).
3. Transitions the Jira ticket to *Ready to Deploy* via
   ``jira_transition_issue``.
4. Posts the PR URL as a Jira comment via ``jira_add_comment``.
5. Retries the PR step **once** with a 2 s backoff before falling back
   to the *Deployment Blocked* status.

The node does NOT raise on the *blocked* path — it returns a structured
``dict`` so the orchestrator can record the outcome cleanly.

## Class `DeploymentHandoffNode`

Fifth (success-path) node — handles PR creation and Jira handoff.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `jira_toolkit` | `Any` |  | ``parrot_tools.jiratoolkit.JiraToolkit`` instance already wired with bot credentials. |
| `git_toolkit` | `Any` | `None` | Optional Git toolkit used for the HTTP fallback when ``gh`` is unavailable. The toolkit's ``create_pull_request`` shape is file-bundle oriented; in v1 we prefer the bare HTTP fallback (``_create_pr_via_rest``) which the test suite patches directly. |
| `gh_cli_path` | `Optional[str]` | `None` | Override path to the ``gh`` CLI binary. |
| `target_repo` | `Optional[str]` | `None` | ``"<owner>/<repo>"`` for the GitHub REST fallback. Reads ``GITHUB_REPOSITORY`` env var when not provided. |
| `base_branch` | `str` | `'dev'` | Default base branch for the PR (default ``"dev"``). |
| `name` | `str` | `'deployment_handoff'` | Node id (default ``"deployment_handoff"``). |
| `require_deployment_approval` | `bool` | `False` | FEAT-322 opt-in — when ``True`` AND a ``SessionHost`` is present in shared state, opens a blocking ``deployment_approval`` HITL gate before the Jira transition. Defaults to ``False`` so existing/legacy runs (which now always have a host seeded by ``DevLoopRunner.run()``, TASK-1851) are NOT unexpectedly gated — mirrors ``ManualCriterion.blocking``'s explicit opt-in philosophy (spec §1 G4 zero-regression). |

### Method `DeploymentHandoffNode.execute`

Push, PR, transition Jira, comment.

`execute(ctx: Union[FlowContext, Dict[str, Any]], deps: Optional[DependencyResults] = None, **kwargs: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Union[FlowContext, Dict[str, Any]]` |  | Flow context whose shared state carries ``research_output``, ``bug_brief``, and optionally ``development_output`` / ``qa_report``. |
| `deps` | `Optional[DependencyResults]` | `None` | Dependency results (unused). |
| `**kwargs` | `Any` | `{}` | Extra execution context (ignored). |

Returns: `Dict[str, Any]` — ``{"status": "ready_to_deploy", "pr_url": "...", "pr_number": int}`` on success (the PR is opened as a DRAFT; ``pr_number`` enables the revision loop to comment on the same PR), or ``{"status": "blocked", "error": "..."}`` after the retry budget is exhausted.
