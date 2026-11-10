# parrot.bots.studio.tools.catalog

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/bots/studio/tools/catalog.py)

Shared skills catalog tool (TASK-2515) and its database-mode path.

## Function `publish_skill_to_catalog`

Publish a new shared skill (TASK-2515 catalog).

`publish_skill_to_catalog(name: str, description: str, category: str, triggers: list[str], body: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Unique skill name within the shared catalog. |
| `description` | `str` |  | Human-readable description. |
| `category` | `str` |  | One of ``parrot.skills.models.SkillCategory``'s values (out-of-vocabulary values map to ``"general"``). |
| `triggers` | `list[str]` |  | Trigger phrases/commands. |
| `body` | `str` |  | Skill markdown body (including frontmatter). |

Returns: `dict` — The published catalog entry, serialized.

## Alias `tool`

Re-exported from [`parrot.tools.tool`](API-Reference-parrot.tools).
