# parrot.knowledge.wiki.procedure.producers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/procedure/producers.py)

Producers of ProcedureSpec records: SDD manifests and skill frontmatter (FEAT-891).

## Attribute `MANIFEST_DIR`

## Alias `ProcedureManifest`

Re-exported from [`parrot.knowledge.wiki.procedure.models.ProcedureManifest`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Alias `ProcedureSpec`

Re-exported from [`parrot.knowledge.wiki.procedure.models.ProcedureSpec`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Alias `SkillDefinition`

Re-exported from [`parrot.skills.models.SkillDefinition`](API-Reference-parrot.skills.models).

## Alias `SkillSource`

Re-exported from [`parrot.skills.models.SkillSource`](API-Reference-parrot.skills.models).

## Function `load_manifest`

Parse one YAML manifest; raise ValueError naming the file on a schema error.

`load_manifest(path: Path, *, root: Path) -> ProcedureManifest`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |
| `root` | `Path` |  |  |

Returns: `ProcedureManifest`

## Function `manifest_specs`

Merge every sdd/procedures/*.yaml under root (sorted by name); return (specs, source files).

Ids get the manifest's graph prefix; every ``exclude`` id is removed after the merge; a
duplicate id across files raises ValueError naming both files.

`manifest_specs(root: Path) -> tuple[list[ProcedureSpec], list[Path]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `tuple[list[ProcedureSpec], list[Path]]`

## Function `skill_spec`

Return the skill's node (id 'skill:<name>', kind 'skill', body = template_body), or None
when ``skill.procedure`` is None. Source 'learned' forces mode 'advisory' and confirm False.

`skill_spec(skill: SkillDefinition, *, root: Path | None = None) -> ProcedureSpec | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill` | `SkillDefinition` |  |  |
| `root` | `Path \| None` | `None` |  |

Returns: `ProcedureSpec | None`

## Function `skill_specs`

skill_spec over discover_skills_in_dir for each directory; return (specs, skill files).

`skill_specs(directories: Sequence[Path], *, root: Path | None = None) -> tuple[list[ProcedureSpec], list[Path]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `directories` | `Sequence[Path]` |  |  |
| `root` | `Path \| None` | `None` |  |

Returns: `tuple[list[ProcedureSpec], list[Path]]`
