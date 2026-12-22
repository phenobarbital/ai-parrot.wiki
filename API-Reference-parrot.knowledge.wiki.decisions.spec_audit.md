# parrot.knowledge.wiki.decisions.spec_audit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/spec_audit.py)

One wiring for every decision-audit surface: MCP, CLI and gate script (FEAT-784 M9).

## Alias `ADR_SOURCE_UNAVAILABLE`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_SOURCE_UNAVAILABLE`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Attribute `APPROVALS_REL`

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Attribute `TAXONOMY_REL`

## Function `approvals_path`

Return the approvals manifest path under ``root``.

`approvals_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |

Returns: `Path` — ``<root>/sdd/decisions/approvals.jsonl``.

## Function `is_configured`

Configured when the taxonomy OR the approvals manifest exists (spec §2 portability). No store access.

`is_configured(root: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |

Returns: `bool` — True when the decision audit is configured for this repository.

## Function `open_consequence_service`

Build a ``ConsequenceService`` with a non-repairing structural plane (spec S6).

`open_consequence_service(root: Path, *, store: Any = None, config: Any = None, base_branch: str = 'dev') -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |
| `store` | `Any` | `None` | Already-open wiki store (MCP); resolved from ``root`` when omitted. |
| `config` | `Any` | `None` | ``WikiProjectConfig`` (MCP); resolved from ``root`` when omitted. |
| `base_branch` | `str` | `'dev'` | Branch the approval adapter verifies commits against. |

Returns: `Any` — A ``ConsequenceService``.

Raises:

- `DecisionError` — ``ADR_SOURCE_UNAVAILABLE`` when the wiki plane was never built.

## Function `taxonomy_path`

Return the subsystem taxonomy path under ``root``.

`taxonomy_path(root: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root. |

Returns: `Path` — ``<root>/sdd/taxonomy/subsystems.yaml``.
