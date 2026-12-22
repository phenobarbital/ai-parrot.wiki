# parrot.knowledge.wiki.experience.graduation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/experience/graduation.py)

Host-only graduation with deterministic ledger identity.

## Alias `ExperienceEvent`

Re-exported from [`parrot.knowledge.wiki.experience.models.ExperienceEvent`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `ExperienceService`

Re-exported from [`parrot.knowledge.wiki.experience.service.ExperienceService`](API-Reference-parrot.knowledge.wiki.experience.service).

## Alias `LedgerService`

Re-exported from [`parrot.knowledge.wiki.ledger.service.LedgerService`](API-Reference-parrot.knowledge.wiki.ledger.service).

## Alias `Lesson`

Re-exported from [`parrot.knowledge.wiki.experience.models.Lesson`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `append_event`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.append_event`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `compute_issue_id`

Re-exported from [`parrot.knowledge.wiki.ledger.events.compute_issue_id`](API-Reference-parrot.knowledge.wiki.ledger.events).

## Function `graduate`

Open qualifying issues and retire closed issues owned by this ledger.

`graduate(service: ExperienceService, ledger: LedgerService, *, ledger_name: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `ExperienceService` |  |  |
| `ledger` | `LedgerService` |  |  |
| `ledger_name` | `str` |  |  |

Returns: `list[str]`

## Function `graduation_issue_id`

Return the deterministic recurring-pitfall issue ID.

`graduation_issue_id(lesson: Lesson) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lesson` | `Lesson` |  |  |

Returns: `str`

## Attribute `logger`

## Alias `validate_event`

Re-exported from [`parrot.knowledge.wiki.experience.models.validate_event`](API-Reference-parrot.knowledge.wiki.experience.models).
