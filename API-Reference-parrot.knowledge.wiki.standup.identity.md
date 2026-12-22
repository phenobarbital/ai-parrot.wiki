# parrot.knowledge.wiki.standup.identity

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/standup/identity.py)

Resolve wiki ownership and G9-safe Jira identity.

## Alias `StandupConfig`

Re-exported from [`parrot.knowledge.wiki.project.StandupConfig`](API-Reference-parrot.knowledge.wiki.project).

## Class `StandupIdentity`

Identity used for personal brief filtering; no persisted email.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `wiki` | `str` |  |  |
| `jira_account_id` | `str \| None` | `None` |  |
| `jira_display_name` | `str \| None` | `None` |  |
| `git_email` | `str \| None` | `None` |  |
| `aliases` | `list[str]` |  |  |

## Alias `authoring_identity`

Re-exported from [`parrot.knowledge.wiki.identity.authoring_identity`](API-Reference-parrot.knowledge.wiki.identity).

## Alias `parrot_home`

Re-exported from [`parrot.knowledge.wiki.project.parrot_home`](API-Reference-parrot.knowledge.wiki.project).

## Function `resolve_identity`

Resolve configured/cache/probed identity, retaining wiki-only fallback.

`resolve_identity(cfg: StandupConfig, *, explicit: str | None = None, root: Path) -> StandupIdentity`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `StandupConfig` |  | Standup configuration containing configured identity values. |
| `explicit` | `str \| None` | `None` | Optional ``--me`` value. |
| `root` | `Path` |  | Project root retained for the public resolver contract. |

Returns: `StandupIdentity` — The resolved safe identity. Jira failures intentionally leave its Jira fields unset so an offline brief remains deterministic.
