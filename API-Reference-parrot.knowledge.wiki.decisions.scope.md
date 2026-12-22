# parrot.knowledge.wiki.decisions.scope

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/scope.py)

Typed target resolution and scope for decision targets (FEAT-784 Module 4).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `DecisionDiagnostic`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDiagnostic`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionTarget`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionTarget`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Class `ResolvedTarget`

Outcome of resolving one exact target id.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `target` | `DecisionTarget` |  |
| `page_id` | `str \| None` |  |
| `ancestors` | `list[str]` |  |
| `descendants` | `list[str]` |  |
| `state` | `Literal['resolved', 'missing', 'unsupported', 'stale', 'incomplete']` |  |

## Alias `SCOPE_INCOMPLETE`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SCOPE_INCOMPLETE`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `StructuralService`

Re-exported from [`parrot.knowledge.wiki.structural.service.StructuralService`](API-Reference-parrot.knowledge.wiki.structural.service).

## Alias `TARGET_FOREIGN`

Re-exported from [`parrot.knowledge.wiki.decisions.models.TARGET_FOREIGN`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `TARGET_UNRESOLVED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.TARGET_UNRESOLVED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Class `TargetResolver`

Exact-id validation against the structural plane and the confined repository root.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  |  |
| `root` | `Path` |  |  |
| `structural` | `StructuralService` |  |  |

### Method `TargetResolver.resolve`

Exact id only; missing ⇒ TARGET_UNRESOLVED (+ suggestions); foreign/outside root ⇒ TARGET_FOREIGN.

`resolve(target_id: str) -> tuple[ResolvedTarget | None, list[DecisionDiagnostic]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target_id` | `str` |  | Exact typed target id. |

Returns: `tuple[ResolvedTarget | None, list[DecisionDiagnostic]]` — The resolved target (or ``None`` when foreign) plus diagnostics.

### Method `TargetResolver.ancestors_of`

file: then every dir: ancestor up to the repo root (``dir:.``).

`ancestors_of(page_id: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page_id` | `str` |  | A ``sym:``, ``file:`` or ``dir:`` id. |

Returns: `list[str]` — Ancestor ids, nearest first; empty for an unsupported id or ``dir:.``.

### Method `TargetResolver.expand_dir`

(descendant page ids, complete) — complete=False when scan coverage is partial.

`expand_dir(dir_id: str) -> tuple[list[str], bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dir_id` | `str` |  | A ``dir:`` id. |

Returns: `tuple[list[str], bool]` — Sorted descendant ``file:`` ids and whether every one has a hashed page.

## Alias `dir_concept_id`

Re-exported from [`parrot.knowledge.wiki.repo_scan.dir_concept_id`](API-Reference-parrot.knowledge.wiki.repo_scan).

## Alias `discover_repo_files`

Re-exported from [`parrot.knowledge.wiki.repo_scan.discover_repo_files`](API-Reference-parrot.knowledge.wiki.repo_scan).

## Alias `file_concept_id`

Re-exported from [`parrot.knowledge.wiki.repo_scan.file_concept_id`](API-Reference-parrot.knowledge.wiki.repo_scan).
