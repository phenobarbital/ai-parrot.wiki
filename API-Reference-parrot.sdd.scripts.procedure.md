# parrot.sdd.scripts.procedure

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/sdd/scripts/procedure.py)

``parrot sdd procedure`` — build, inspect and check the procedure graph (FEAT-891).

## Attribute `COMMANDS_DIR`

## Alias `PLANE_DIR`

Re-exported from [`parrot.knowledge.wiki.procedure.models.PLANE_DIR`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Alias `PROBE_COSTS`

Re-exported from [`parrot.sdd.scripts.procedure_probes.PROBE_COSTS`](API-Reference-parrot.sdd.scripts.procedure_probes).

## Alias `ProcedurePlane`

Re-exported from [`parrot.knowledge.wiki.procedure.plane.ProcedurePlane`](API-Reference-parrot.knowledge.wiki.procedure.plane).

## Alias `ProcedureSettings`

Re-exported from [`parrot.sdd.config.ProcedureSettings`](API-Reference-parrot.sdd.config).

## Alias `ProcedureSpec`

Re-exported from [`parrot.knowledge.wiki.procedure.models.ProcedureSpec`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Alias `Resolution`

Re-exported from [`parrot.knowledge.wiki.procedure.models.Resolution`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Alias `SddConfigError`

Re-exported from [`parrot.sdd.config.SddConfigError`](API-Reference-parrot.sdd.config).

## Alias `SddProbeRunner`

Re-exported from [`parrot.sdd.scripts.procedure_probes.SddProbeRunner`](API-Reference-parrot.sdd.scripts.procedure_probes).

## Function `build`

Validate manifest and skill specs, then rebuild the procedure plane.

`build(root: Path) -> dict[str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |

Returns: `dict[str, int]`

## Alias `checkout_root`

Re-exported from [`parrot.sdd.scripts.procedure_advice.checkout_root`](API-Reference-parrot.sdd.scripts.procedure_advice).

## Alias `find_shared_root`

Re-exported from [`parrot.knowledge.wiki.project.find_shared_root`](API-Reference-parrot.knowledge.wiki.project).

## Alias `is_stale`

Re-exported from [`parrot.knowledge.wiki.procedure.index.is_stale`](API-Reference-parrot.knowledge.wiki.procedure.index).

## Alias `load_manifest`

Re-exported from [`parrot.knowledge.wiki.procedure.producers.load_manifest`](API-Reference-parrot.knowledge.wiki.procedure.producers).

## Alias `load_sdd_config`

Re-exported from [`parrot.sdd.config.load_sdd_config`](API-Reference-parrot.sdd.config).

## Function `main`

Dispatch build, list, show, next, check, or brief and return its process exit code.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

Returns: `int`

## Alias `manifest_specs`

Re-exported from [`parrot.knowledge.wiki.procedure.producers.manifest_specs`](API-Reference-parrot.knowledge.wiki.procedure.producers).

## Alias `read_index`

Re-exported from [`parrot.knowledge.wiki.procedure.index.read_index`](API-Reference-parrot.knowledge.wiki.procedure.index).

## Function `render_brief`

Render the task-start procedure block, or an empty string when nothing applies.

`render_brief(resolution: Resolution, *, max_lines: int) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `resolution` | `Resolution` |  |  |
| `max_lines` | `int` |  |  |

Returns: `str`

## Alias `resolve`

Re-exported from [`parrot.knowledge.wiki.procedure.resolver.resolve`](API-Reference-parrot.knowledge.wiki.procedure.resolver).

## Alias `scope_for`

Re-exported from [`parrot.sdd.scripts.procedure_probes.scope_for`](API-Reference-parrot.sdd.scripts.procedure_probes).

## Alias `skill_directories`

Re-exported from [`parrot.sdd.scripts.procedure_sources.skill_directories`](API-Reference-parrot.sdd.scripts.procedure_sources).

## Alias `skill_specs`

Re-exported from [`parrot.knowledge.wiki.procedure.producers.skill_specs`](API-Reference-parrot.knowledge.wiki.procedure.producers).

## Alias `source_paths`

Re-exported from [`parrot.sdd.scripts.procedure_sources.source_paths`](API-Reference-parrot.sdd.scripts.procedure_sources).

## Alias `validate_graph`

Re-exported from [`parrot.knowledge.wiki.procedure.validate.validate_graph`](API-Reference-parrot.knowledge.wiki.procedure.validate).
