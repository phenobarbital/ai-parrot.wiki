# parrot.sdd.jira_auto

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/sdd/jira_auto.py)

Prepare immutable Jira publication intents for new SDD artifacts.

## Class `JiraAutoConfigError`

The local automatic-Jira switch is missing or invalid.

## Alias `JiraSyncSettings`

Re-exported from [`parrot.sdd.config.JiraSyncSettings`](API-Reference-parrot.sdd.config).

## Alias `JiraSyncUnavailable`

Re-exported from [`parrot.knowledge.wiki.ledger.jira_export.JiraSyncUnavailable`](API-Reference-parrot.knowledge.wiki.ledger.jira_export).

## Alias `JiraWriter`

Re-exported from [`parrot.knowledge.wiki.ledger.jira_export.JiraWriter`](API-Reference-parrot.knowledge.wiki.ledger.jira_export).

## Alias `build_writer`

Re-exported from [`parrot.knowledge.wiki.ledger.jira_export.build_writer`](API-Reference-parrot.knowledge.wiki.ledger.jira_export).

## Function `dispatch`

Publish or reconcile eligible intents and return their recovery status.

`dispatch(root: Path, ref: str, *, identity: str | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `ref` | `str` |  |  |
| `identity` | `str \| None` | `None` |  |

Returns: `int`

## Alias `load_sdd_config`

Re-exported from [`parrot.sdd.config.load_sdd_config`](API-Reference-parrot.sdd.config).

## Attribute `logger`

## Function `main`

Run prepare, dispatch or reconcile in the publishing checkout.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

Returns: `int`

## Alias `parse_brief`

Re-exported from [`parrot.sdd.scripts.brief_meta.parse_brief`](API-Reference-parrot.sdd.scripts.brief_meta).

## Function `prepare`

Write an eligible new artifact intent in the publishing worktree. Return its path.

`prepare(root: Path, source: Path, *, work_kind: Literal['feature', 'enhancement', 'hotfix']) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `source` | `Path` |  |  |
| `work_kind` | `Literal['feature', 'enhancement', 'hotfix']` |  |  |

Returns: `Path | None`

## Function `reconcile`

Settle one uncertain ``sending`` claim after an operator has checked Jira.

`reconcile(root: Path, namespace: str, identity: str, *, key: str | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Publishing checkout. |
| `namespace` | `str` |  | Intent namespace (``spec``, ``brief`` or ``group``). |
| `identity` | `str` |  | Intent identity within the namespace. |
| `key` | `str \| None` | `None` | The ticket that exists for this claim; ``None`` releases the claim so dispatch may create one. |

Returns: `int` — ``0`` when the receipt was updated, ``1`` when there is no ``sending`` claim to settle.
