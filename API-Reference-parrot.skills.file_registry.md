# parrot.skills.file_registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/skills/file_registry.py)

Filesystem-based skill registry with eager loading.

Scans AGENTS_DIR/{agent_id}/skills/ (authored) and skills/learned/ (LLM-generated)
at configure time, discovers both single-file (``{name}.md``) and composite
(``{name}/SKILL.md``) skill layouts, validates, and indexes by trigger name.

## Alias `SkillDefinition`

Re-exported from [`parrot.skills.models.SkillDefinition`](API-Reference-parrot.skills.models).

## Class `SkillFileRegistry`

Filesystem-based skill registry with eager loading.

Loads .md skill files from a skills directory and an optional learned
subdirectory, validates them, and indexes by trigger name in a dict.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skills_dir` | `Path` |  | Path to the authored skills directory. |
| `learned_dir` | `Optional[Path]` | `None` | Path to the learned skills directory. Defaults to ``skills_dir / "learned"``. |
| `max_tokens` | `Optional[int]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `max_tokens` | `int` | Return the effective parser limit. |
| `rejects` | `List[SkillLoadReject]` | Return a defensive list copy of current rejects. |
| `trigger_conflicts` | `List[SkillTriggerConflict]` | Defensive copy of the partial trigger collisions of the last load and hot-adds. |

### Method `SkillFileRegistry.record_rejects`

Append records already logged by an external discovery operation.

`record_rejects(rejects: Iterable[SkillLoadReject]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rejects` | `Iterable[SkillLoadReject]` |  |  |

### Method `SkillFileRegistry.load`

Eagerly load all .md skill files from both directories.

`load() -> None`

### Method `SkillFileRegistry.reject_file`

Record a hot-added skill file the parser refused; the caller logs the one warning.

`reject_file(path: Path, name: str, error: Exception) -> SkillLoadReject`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |
| `name` | `str` |  |  |
| `error` | `Exception` |  |  |

Returns: `SkillLoadReject`

### Method `SkillFileRegistry.get`

Look up a skill by its trigger name.

`get(trigger: str) -> Optional[SkillDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `trigger` | `str` |  | The trigger string, e.g. ``"/resumen"``. |

Returns: `Optional[SkillDefinition]` — The matching SkillDefinition or None.

### Method `SkillFileRegistry.get_by_name`

Look up a skill by its name.

`get_by_name(name: str) -> Optional[SkillDefinition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The skill name as declared in the frontmatter ``name:`` field. |

Returns: `Optional[SkillDefinition]` — The matching SkillDefinition or None if not found.

### Method `SkillFileRegistry.add`

Hot-add a skill. Used for learned skills saved during session.

`add(skill: SkillDefinition) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill` | `SkillDefinition` |  | The validated SkillDefinition to add. |

### Method `SkillFileRegistry.list_skills`

Return all loaded skills.

`list_skills() -> List[SkillDefinition]`

Returns: `List[SkillDefinition]`

### Method `SkillFileRegistry.has_trigger`

Check if a trigger is registered.

`has_trigger(trigger: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `trigger` | `str` |  | The trigger string to check. |

Returns: `bool`

## Alias `SkillLoadReject`

Re-exported from [`parrot.skills.models.SkillLoadReject`](API-Reference-parrot.skills.models).

## Alias `SkillSource`

Re-exported from [`parrot.skills.models.SkillSource`](API-Reference-parrot.skills.models).

## Alias `SkillTokenLimitError`

Re-exported from [`parrot.skills.models.SkillTokenLimitError`](API-Reference-parrot.skills.models).

## Alias `SkillTriggerConflict`

Re-exported from [`parrot.skills.models.SkillTriggerConflict`](API-Reference-parrot.skills.models).

## Alias `discover_skills_in_dir`

Re-exported from [`parrot.skills.parsers.discover_skills_in_dir`](API-Reference-parrot.skills.parsers).

## Alias `resolve_skill_max_tokens`

Re-exported from [`parrot.skills.parsers.resolve_skill_max_tokens`](API-Reference-parrot.skills.parsers).
