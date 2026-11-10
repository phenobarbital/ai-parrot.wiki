# parrot.skills.file_registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/skills/file_registry.py)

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

### Method `SkillFileRegistry.load`

Eagerly load all .md skill files from both directories.

`load() -> None`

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

## Alias `discover_skills_in_dir`

Re-exported from [`parrot.skills.parsers.discover_skills_in_dir`](API-Reference-parrot.skills.parsers).
