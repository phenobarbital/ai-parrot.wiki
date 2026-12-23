# parrot.knowledge.wiki.jira_sync

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/jira_sync.py)

Jira sweep: scope/watermark resolution, render, write, orphans (FEAT-454, M4).

The orchestrator: resolve the effective JQL scope and watermark, page
through matching issues via :class:`JiraInterface`, render each with
:mod:`parrot.knowledge.wiki.jira_render` and write only when the bytes
differ, accumulate satellite entity notes, detect orphans, mark
unreachable tickets, and advance the watermark **only** after a fully
successful pass.

Three invariants carry the most risk here:

- **G5** — the watermark must never advance over a corpus that was not
  fetched. ``last_run_status`` is written as ``"partial"`` *before* the
  fetch starts, so a crash (or ``SIGKILL``) mid-sweep leaves the on-disk
  state honest — the next run does not trust an incomplete watermark.
- **G3** — one document per ticket, updated in place; a byte-identical
  re-render leaves the file's mtime untouched.
- **G8** — the corpus root resolves to an absolute path outside the repo
  working tree even when ``PARROT_HOME`` is unset.

No LLM call is possible on this path: :func:`sweep_jira_issues` accepts no
client and no model config.

## Attribute `BACKFILL_SWEEP_CONCURRENCY`

## Attribute `DEFAULT_SWEEP_CONCURRENCY`

## Alias `EXTRACTOR_VERSION`

Re-exported from [`parrot.knowledge.wiki.jira_render.EXTRACTOR_VERSION`](API-Reference-parrot.knowledge.wiki.jira_render).

## Alias `JiraInterface`

Re-exported from [`parrot.interfaces.jira.JiraInterface`](API-Reference-parrot.interfaces.jira).

## Alias `JiraPerson`

Re-exported from [`parrot.interfaces.jira.JiraPerson`](API-Reference-parrot.interfaces.jira).

## Class `JiraScopeState`

Per-JQL-fingerprint watermark and run bookkeeping.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `jql` | `str` |  |  |
| `jql_fingerprint` | `str` |  |  |
| `last_watermark` | `str \| None` | `None` |  |
| `extractor_version` | `int` |  |  |
| `last_run_at` | `str \| None` | `None` |  |
| `last_run_status` | `Literal['ok', 'partial', 'failed']` | `'ok'` |  |

## Class `JiraSyncState`

Persisted at ``<issues-dir>/.parrot/jira_sync.json``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `int` | `1` |  |
| `scopes` | `dict[str, JiraScopeState]` |  |  |

## Attribute `MAX_SWEEP_CONCURRENCY`

## Attribute `SCOPE_SHORTFALL_MIN_COUNT`

## Attribute `SCOPE_SHORTFALL_RATIO`

## Alias `SYNC_MARKER`

Re-exported from [`parrot.knowledge.wiki.jira_render.SYNC_MARKER`](API-Reference-parrot.knowledge.wiki.jira_render).

## Class `SweepReport`

Summary of one sweep run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fetched` | `int` | `0` |  |
| `written` | `int` | `0` |  |
| `unchanged` | `int` | `0` |  |
| `skipped` | `int` | `0` |  |
| `orphaned` | `int` | `0` |  |
| `entity_notes` | `int` | `0` |  |
| `unresolved_link_keys` | `list[str]` |  |  |
| `watermark_advanced` | `bool` | `False` |  |
| `approx_scope_count` | `int \| None` | `None` |  |
| `warnings` | `list[str]` |  |  |
| `errors` | `list[str]` |  |  |

## Alias `group_slug`

Re-exported from [`parrot.knowledge.wiki.jira_render.group_slug`](API-Reference-parrot.knowledge.wiki.jira_render).

## Alias `issue_filename`

Re-exported from [`parrot.knowledge.wiki.jira_render.issue_filename`](API-Reference-parrot.knowledge.wiki.jira_render).

## Function `jql_fingerprint`

Return a stable sha256 fingerprint of a normalized JQL string.

Normalization (collapsed whitespace, lowercased) means a cosmetic edit
to the JQL does not orphan its watermark — but a *semantic* change is
expected to, and intentionally starts a fresh scope.

`jql_fingerprint(jql: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `jql` | `str` |  | The raw JQL string. |

Returns: `str` — A hex sha256 digest.

## Function `load_sync_state`

Load the persisted sync state, or a fresh one if absent/corrupt.

`load_sync_state(issues_dir: Path) -> JiraSyncState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issues_dir` | `Path` |  | The corpus root. |

Returns: `JiraSyncState` — The parsed :class:`JiraSyncState`, or a default instance when the state file is missing or unparseable — malformed state is never a hard error.

## Attribute `logger`

## Alias `parrot_home`

Re-exported from [`parrot.knowledge.wiki.project.parrot_home`](API-Reference-parrot.knowledge.wiki.project).

## Alias `person_slug`

Re-exported from [`parrot.knowledge.wiki.jira_render.person_slug`](API-Reference-parrot.knowledge.wiki.jira_render).

## Alias `render_group_note`

Re-exported from [`parrot.knowledge.wiki.jira_render.render_group_note`](API-Reference-parrot.knowledge.wiki.jira_render).

## Alias `render_issue_document`

Re-exported from [`parrot.knowledge.wiki.jira_render.render_issue_document`](API-Reference-parrot.knowledge.wiki.jira_render).

## Alias `render_person_note`

Re-exported from [`parrot.knowledge.wiki.jira_render.render_person_note`](API-Reference-parrot.knowledge.wiki.jira_render).

## Function `resolve_issues_dir`

Resolve the corpus root, guaranteed absolute and outside the repo (G8).

Precedence: ``explicit``, then ``JIRA_WIKI_ISSUES_DIR``, then
``${PARROT_HOME}/wikis/issues``. :func:`parrot.knowledge.wiki.project
.parrot_home` already resolves ``PARROT_HOME`` to an absolute,
expanded path (defaulting to ``~/.parrot``) — reused here rather than
re-implemented, so a relative default can never leak into the working
tree.

`resolve_issues_dir(explicit: Path | str | None = None) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `explicit` | `Path \| str \| None` | `None` | An explicit override, if any. |

Returns: `Path` — An absolute path.

## Function `save_sync_state`

Persist the sync state to ``<issues_dir>/.parrot/jira_sync.json``.

`save_sync_state(issues_dir: Path, state: JiraSyncState) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `issues_dir` | `Path` |  | The corpus root. |
| `state` | `JiraSyncState` |  | The state to persist. |

## Alias `split_at_marker`

Re-exported from [`parrot.knowledge.wiki.jira_render.split_at_marker`](API-Reference-parrot.knowledge.wiki.jira_render).

## Function `sweep_jira_issues`

Sweep ``jql`` into ``issues_dir``: fetch, render, write, report.

No LLM call is possible on this path — this function takes no client
and no model configuration.

`sweep_jira_issues(interface: JiraInterface, issues_dir: Path, *, jql: str, since: datetime | None = None, force: bool = False, dry_run: bool = False, concurrency: int = DEFAULT_SWEEP_CONCURRENCY, enforce_scope_count: bool = False, progress: Callable[[int], None] | None = None, progress_every: int = 0) -> SweepReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interface` | `JiraInterface` |  | The shared Jira read interface (TASK-2400). |
| `issues_dir` | `Path` |  | The corpus root (see :func:`resolve_issues_dir`). |
| `jql` | `str` |  | The caller-declared JQL scope. |
| `since` | `datetime \| None` | `None` | Overrides the stored watermark with an explicit ``updated >=`` bound, when given. |
| `force` | `bool` | `False` | Re-render every issue in scope, ignoring the watermark (still respects byte-identical unchanged detection). |
| `dry_run` | `bool` | `False` | Report what would change; write nothing at all — not the documents, not the entity notes, not the state file. |
| `concurrency` | `int` | `DEFAULT_SWEEP_CONCURRENCY` | Issues fetched (and parsed) concurrently. ``1`` reproduces the strictly sequential sweep. Render order never affects the result: every document is rendered from its own issue, and the aggregates are order-independent (a max, and sets keyed by entity). |
| `enforce_scope_count` | `bool` | `False` | On a full sweep, treat a fetch that came up materially short of Jira's approximate count for the scope as an *error* — so the watermark is not advanced over a corpus that was never fully fetched. Off by default: the count is approximate, so it is a warning unless a caller (``--backfill``) asks for the stricter contract. |
| `progress` | `Callable[[int], None] \| None` | `None` | Optional callback invoked with the running ``fetched`` count, for long backfills. |
| `progress_every` | `int` | `0` | Invoke ``progress`` every N issues (``0`` disables). |

Returns: `SweepReport` — class:`SweepReport` summarizing the run.

## Alias `wiki_write_lock`

Re-exported from [`parrot.knowledge.wiki.project.wiki_write_lock`](API-Reference-parrot.knowledge.wiki.project).
