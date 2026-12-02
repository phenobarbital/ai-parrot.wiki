# parrot.sdd.scripts.experience_cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/sdd/scripts/experience_cli.py)

CLI lifecycle operations for the experience plane.

## Alias `ExperienceService`

Re-exported from [`parrot.knowledge.wiki.experience.service.ExperienceService`](API-Reference-parrot.knowledge.wiki.experience.service).

## Alias `LedgerService`

Re-exported from [`parrot.knowledge.wiki.ledger.service.LedgerService`](API-Reference-parrot.knowledge.wiki.ledger.service).

## Alias `Lesson`

Re-exported from [`parrot.knowledge.wiki.experience.models.Lesson`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `LessonDraft`

Re-exported from [`parrot.knowledge.wiki.experience.models.LessonDraft`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `LessonTrigger`

Re-exported from [`parrot.knowledge.wiki.experience.models.LessonTrigger`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `export_shared`

Re-exported from [`parrot.knowledge.wiki.experience.sync.export_shared`](API-Reference-parrot.knowledge.wiki.experience.sync).

## Alias `find_shared_root`

Re-exported from [`parrot.knowledge.wiki.project.find_shared_root`](API-Reference-parrot.knowledge.wiki.project).

## Alias `graduate`

Re-exported from [`parrot.knowledge.wiki.experience.graduation.graduate`](API-Reference-parrot.knowledge.wiki.experience.graduation).

## Attribute `logger`

## Function `main`

Dispatch lifecycle verbs; 0 on success/absent plane, 2 on invalid usage.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

Returns: `int`

## Alias `register_namespace`

Re-exported from [`parrot.knowledge.wiki.experience.sync.register_namespace`](API-Reference-parrot.knowledge.wiki.experience.sync).

## Alias `sync_global`

Re-exported from [`parrot.knowledge.wiki.experience.sync.sync_global`](API-Reference-parrot.knowledge.wiki.experience.sync).
