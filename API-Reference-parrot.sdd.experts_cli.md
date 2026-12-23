# parrot.sdd.experts_cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/sdd/experts_cli.py)

``parrot sdd experts`` — advisory expert consultation on SDD documents (FEAT-890 M8).

Consultation is advisory: it never blocks and exits 0 when nothing matches.

## Alias `Contribution`

Re-exported from [`parrot.experts.contributions.Contribution`](API-Reference-parrot.experts.contributions).

## Alias `Finding`

Re-exported from [`parrot.experts.contributions.Finding`](API-Reference-parrot.experts.contributions).

## Alias `ScopeGrid`

Re-exported from [`parrot.experts.grid.models.ScopeGrid`](API-Reference-parrot.experts.grid.models).

## Function `consult`

Run matching scopes' flows over a document and persist per-expert contributions.

`consult(*, repo_root: Path, doc: Path, feature_id: str | None, registry: Any, scopes: dict[str, ScopeGrid]) -> list[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_root` | `Path` |  |  |
| `doc` | `Path` |  |  |
| `feature_id` | `str \| None` |  |  |
| `registry` | `Any` |  |  |
| `scopes` | `dict[str, ScopeGrid]` |  |  |

Returns: `list[Path]` — The contribution files written (empty when no scope matches).

## Function `consult_cmd`

Consult the experts whose scope matches DOC's projects/tags (advisory; never blocks).

A malformed ``--feature`` is a usage error. Anything that goes wrong while consulting (registry, scopes,
taxonomy, a failing expert) is logged and reported in one line with exit code 0, so it can never stop
``/sdd-proposal`` or ``/sdd-spec``.

`consult_cmd(doc: Path, feature_id: str | None, root: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `Path` |  |  |
| `feature_id` | `str \| None` |  |  |
| `root` | `Path` |  |  |

## Alias `contribution_dir`

Re-exported from [`parrot.experts.contributions.contribution_dir`](API-Reference-parrot.experts.contributions).

## Function `experts`

Expert delegation helpers.

`experts() -> None`

## Alias `load_contribution`

Re-exported from [`parrot.experts.contributions.load_contribution`](API-Reference-parrot.experts.contributions).

## Alias `load_scopes`

Re-exported from [`parrot.experts.grid.loader.load_scopes`](API-Reference-parrot.experts.grid.loader).

## Attribute `logger`

## Function `match_scopes`

Pick scopes whose ``match`` intersects the document's projects or tags.

`match_scopes(scopes: dict[str, ScopeGrid], projects: list[str], tags: list[str]) -> list[ScopeGrid]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scopes` | `dict[str, ScopeGrid]` |  |  |
| `projects` | `list[str]` |  |  |
| `tags` | `list[str]` |  |  |

Returns: `list[ScopeGrid]`

## Alias `normalize_project`

Re-exported from [`parrot.sdd.scripts.sdd_meta.normalize_project`](API-Reference-parrot.sdd.scripts.sdd_meta).

## Alias `normalize_tag`

Re-exported from [`parrot.sdd.scripts.sdd_meta.normalize_tag`](API-Reference-parrot.sdd.scripts.sdd_meta).

## Function `parse_findings`

Parse an expert answer into findings; fall back to one info finding holding the raw text.

`parse_findings(text: str) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `list[Finding]`

## Alias `parse_taxonomy`

Re-exported from [`parrot.sdd.scripts.sdd_meta.parse_taxonomy`](API-Reference-parrot.sdd.scripts.sdd_meta).

## Function `promote_cmd`

Promote a confirmed finding to an inferred decision.

`promote_cmd(contribution: Path, finding_id: str, root: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contribution` | `Path` |  |  |
| `finding_id` | `str` |  |  |
| `root` | `Path` |  |  |

## Alias `save_contribution`

Re-exported from [`parrot.experts.contributions.save_contribution`](API-Reference-parrot.experts.contributions).

## Function `triage_cmd`

Update the finding status and reason.

`triage_cmd(contribution: Path, finding_id: str, action: str, reason: str, root: Path) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contribution` | `Path` |  |  |
| `finding_id` | `str` |  |  |
| `action` | `str` |  |  |
| `reason` | `str` |  |  |
| `root` | `Path` |  |  |
