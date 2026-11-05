# parrot.knowledge.wiki.standup.pipeline

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/standup/pipeline.py)

Shared deterministic brief orchestration for CLI and MCP.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](ref:parrot.knowledge.wiki.store).

## Alias `BriefDocument`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefDocument`](ref:parrot.knowledge.wiki.standup.models).

## Alias `BriefItem`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefItem`](ref:parrot.knowledge.wiki.standup.models).

## Alias `CollectContext`

Re-exported from [`parrot.knowledge.wiki.standup.collectors.CollectContext`](ref:parrot.knowledge.wiki.standup.collectors).

## Alias `FederatedWikiStore`

Re-exported from [`parrot.knowledge.wiki.federation.FederatedWikiStore`](ref:parrot.knowledge.wiki.federation).

## Alias `HygieneReport`

Re-exported from [`parrot.knowledge.wiki.standup.models.HygieneReport`](ref:parrot.knowledge.wiki.standup.models).

## Alias `NamespaceHandle`

Re-exported from [`parrot.knowledge.wiki.federation.NamespaceHandle`](ref:parrot.knowledge.wiki.federation).

## Alias `Period`

Re-exported from [`parrot.knowledge.wiki.standup.models.Period`](ref:parrot.knowledge.wiki.standup.models).

## Alias `PeriodWindow`

Re-exported from [`parrot.knowledge.wiki.standup.models.PeriodWindow`](ref:parrot.knowledge.wiki.standup.models).

## Alias `SQLiteWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.SQLiteWikiStore`](ref:parrot.knowledge.wiki.store).

## Alias `STATUS_BY_TYPE`

Re-exported from [`parrot.knowledge.wiki.entities.STATUS_BY_TYPE`](ref:parrot.knowledge.wiki.entities).

## Alias `StandupConfig`

Re-exported from [`parrot.knowledge.wiki.project.StandupConfig`](ref:parrot.knowledge.wiki.project).

## Alias `StandupIdentity`

Re-exported from [`parrot.knowledge.wiki.standup.identity.StandupIdentity`](ref:parrot.knowledge.wiki.standup.identity).

## Class `StandupOptions`

Explicit run options; callers control every persistence side effect.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `period` | `Period` | `'day'` |  |
| `anchor` | `date \| None` | `None` |  |
| `horizon_days` | `int \| None` | `None` |  |
| `team` | `bool` | `False` |  |
| `me` | `str \| None` | `None` |  |
| `language` | `Literal['en', 'es'] \| None` | `None` |  |
| `use_llm` | `bool` | `True` |  |
| `write_page` | `bool` | `True` |  |
| `write_file` | `bool` | `True` |  |
| `out_dir` | `Path \| None` | `None` |  |
| `namespaces` | `str \| None` | `None` |  |
| `now` | `datetime \| None` | `None` |  |

## Class `StandupStoreError`

Raised when the local wiki plane cannot be opened; the message says how to fix it.

## Alias `WikiEffectiveConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiEffectiveConfig`](ref:parrot.knowledge.wiki.project).

## Alias `WikiProjectConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiProjectConfig`](ref:parrot.knowledge.wiki.project).

## Alias `authoring_identity`

Re-exported from [`parrot.knowledge.wiki.identity.authoring_identity`](ref:parrot.knowledge.wiki.identity).

## Alias `compute_window`

Re-exported from [`parrot.knowledge.wiki.standup.periods.window`](ref:parrot.knowledge.wiki.standup.periods).

## Alias `create_wiki_store`

Re-exported from [`parrot.knowledge.wiki.store.create_wiki_store`](ref:parrot.knowledge.wiki.store).

## Alias `diff`

Re-exported from [`parrot.knowledge.wiki.standup.delta.diff`](ref:parrot.knowledge.wiki.standup.delta).

## Alias `group_items`

Re-exported from [`parrot.knowledge.wiki.standup.grouping.group_items`](ref:parrot.knowledge.wiki.standup.grouping).

## Alias `identity_module`

Re-exported from [`parrot.knowledge.wiki.standup.identity`](ref:parrot.knowledge.wiki.standup).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](ref:parrot.knowledge.wiki.project).

## Alias `load_sync_state`

Re-exported from [`parrot.knowledge.wiki.jira_sync.load_sync_state`](ref:parrot.knowledge.wiki.jira_sync).

## Attribute `logger`

## Alias `parrot_home`

Re-exported from [`parrot.knowledge.wiki.project.parrot_home`](ref:parrot.knowledge.wiki.project).

## Alias `previous_brief`

Re-exported from [`parrot.knowledge.wiki.standup.delta.previous_brief`](ref:parrot.knowledge.wiki.standup.delta).

## Alias `render_markdown`

Re-exported from [`parrot.knowledge.wiki.standup.render.render_markdown`](ref:parrot.knowledge.wiki.standup.render).

## Alias `resolve_identity`

Re-exported from [`parrot.knowledge.wiki.standup.identity.resolve_identity`](ref:parrot.knowledge.wiki.standup.identity).

## Alias `resolve_issues_dir`

Re-exported from [`parrot.knowledge.wiki.jira_sync.resolve_issues_dir`](ref:parrot.knowledge.wiki.jira_sync).

## Alias `resolve_namespaces`

Re-exported from [`parrot.knowledge.wiki.federation.resolve_namespaces`](ref:parrot.knowledge.wiki.federation).

## Alias `resolve_vault_dir`

Re-exported from [`parrot.knowledge.wiki.project.resolve_vault_dir`](ref:parrot.knowledge.wiki.project).

## Function `run`

Collect, group, diff, synthesize, render and optionally persist a brief.

`run(root: Path, options: StandupOptions, *, store: BaseWikiStore | None = None, effective: WikiEffectiveConfig | None = None) -> BriefDocument`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Project root. |
| `options` | `StandupOptions` |  | Explicit run options; both write flags false makes the run side-effect free. |
| `store` | `BaseWikiStore \| None` | `None` | Optional caller-owned store; it is never closed and is the only write target. |
| `effective` | `WikiEffectiveConfig \| None` | `None` | Optional pre-resolved effective config. |

Returns: `BriefDocument` — The assembled document with source diagnostics and independent write receipts.

Raises:

- `StandupStoreError` — The local plane could not be opened (actionable message).

## Alias `sqlite_policy_from_config`

Re-exported from [`parrot.knowledge.wiki.project.sqlite_policy_from_config`](ref:parrot.knowledge.wiki.project).

## Alias `write`

Re-exported from [`parrot.knowledge.wiki.standup.writer.write`](ref:parrot.knowledge.wiki.standup.writer).
