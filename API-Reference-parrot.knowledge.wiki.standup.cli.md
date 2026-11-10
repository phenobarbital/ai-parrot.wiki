# parrot.knowledge.wiki.standup.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/standup/cli.py)

Click entry point for the shared standup pipeline.

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `StandupOptions`

Re-exported from [`parrot.knowledge.wiki.standup.pipeline.StandupOptions`](API-Reference-parrot.knowledge.wiki.standup.pipeline).

## Alias `StandupStoreError`

Re-exported from [`parrot.knowledge.wiki.standup.pipeline.StandupStoreError`](API-Reference-parrot.knowledge.wiki.standup.pipeline).

## Alias `WikiConfigError`

Re-exported from [`parrot.knowledge.wiki.project.WikiConfigError`](API-Reference-parrot.knowledge.wiki.project).

## Alias `create_wiki_store`

Re-exported from [`parrot.knowledge.wiki.store.create_wiki_store`](API-Reference-parrot.knowledge.wiki.store).

## Alias `find_project_root`

Re-exported from [`parrot.knowledge.wiki.project.find_project_root`](API-Reference-parrot.knowledge.wiki.project).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Alias `render_markdown`

Re-exported from [`parrot.knowledge.wiki.standup.render.render_markdown`](API-Reference-parrot.knowledge.wiki.standup.render).

## Alias `resolve_arango_params`

Re-exported from [`parrot.knowledge.wiki.project.resolve_arango_params`](API-Reference-parrot.knowledge.wiki.project).

## Alias `run`

Re-exported from [`parrot.knowledge.wiki.standup.pipeline.run`](API-Reference-parrot.knowledge.wiki.standup.pipeline).

## Alias `sqlite_policy_from_config`

Re-exported from [`parrot.knowledge.wiki.project.sqlite_policy_from_config`](API-Reference-parrot.knowledge.wiki.project).

## Function `standup`

Render a deterministic brief, optionally storing it and adding a model summary.

`standup(period: str, date_: datetime | None, horizon: int | None, team: bool, me: str | None, language: str | None, as_json: bool, no_llm: bool, out: Path | None, no_store: bool, no_file: bool, namespaces: str | None, path_: Path | None, store_opt: Path | None, backend_opt: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `period` | `str` |  |  |
| `date_` | `datetime \| None` |  |  |
| `horizon` | `int \| None` |  |  |
| `team` | `bool` |  |  |
| `me` | `str \| None` |  |  |
| `language` | `str \| None` |  |  |
| `as_json` | `bool` |  |  |
| `no_llm` | `bool` |  |  |
| `out` | `Path \| None` |  |  |
| `no_store` | `bool` |  |  |
| `no_file` | `bool` |  |  |
| `namespaces` | `str \| None` |  |  |
| `path_` | `Path \| None` |  |  |
| `store_opt` | `Path \| None` |  |  |
| `backend_opt` | `str \| None` |  |  |
