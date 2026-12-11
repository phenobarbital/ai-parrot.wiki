# parrot.knowledge.wiki.glossary.locations

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/locations.py)

Where glossary planes live (FEAT-917).

## Attribute `AGENT_DIRNAME`

## Alias `BANK_NAME`

Re-exported from [`parrot.knowledge.wiki.glossary.bank.BANK_NAME`](API-Reference-parrot.knowledge.wiki.glossary.bank).

## Attribute `DB_NAME`

## Attribute `DeploymentLayer`

## Attribute `SHARED_DIRNAME`

## Attribute `TENANTS_DIRNAME`

## Function `layer_dirs`

Return plane directories in precedence order, highest first.

``agent_id`` is trusted configuration and may contain spaces, but it must
still be a single, non-empty path component. ``tenant`` is request input
and is validated as an untrusted path segment. Directories are returned
whether or not they exist.

`layer_dirs(agents_dir: Path, agent_id: str, tenant: str | None) -> list[tuple[DeploymentLayer, Path]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agents_dir` | `Path` |  | Root directory holding agent and shared glossary planes. |
| `agent_id` | `str` |  | Configured bot or agent name. |
| `tenant` | `str \| None` |  | Optional request tenant identifier. |

Returns: `list[tuple[DeploymentLayer, Path]]` — Deployment layers and their canonical directories in precedence order.

Raises:

- `ValueError` — If ``agent_id`` or ``tenant`` is unsafe.

## Alias `secure_path`

Re-exported from [`parrot.utils.paths.secure_path`](API-Reference-parrot.utils.paths).

## Alias `validate_path_segment`

Re-exported from [`parrot.utils.paths.validate_path_segment`](API-Reference-parrot.utils.paths).
