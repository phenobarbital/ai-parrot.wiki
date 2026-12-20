# parrot.knowledge.wiki.experience.service

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/experience/service.py)

Experience service facade; all public methods fail open.

## Alias `ExperienceConfig`

Re-exported from [`parrot.knowledge.wiki.experience.models.ExperienceConfig`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `ExperienceIndex`

Re-exported from [`parrot.knowledge.wiki.experience.index.ExperienceIndex`](API-Reference-parrot.knowledge.wiki.experience.index).

## Class `ExperienceService`

Facade over the repository-plane index and append-only logs.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path \| None` |  | Shared repository root when one was resolved. |
| `plane_dir` | `Path \| None` |  | Repository experience plane, if it is available. |
| `config` | `ExperienceConfig` |  | Effective experience configuration. |

### Method `ExperienceService.from_root`

Resolve a shared-root service, including a benign unavailable state.

`from_root(root: Path | None = None) -> ExperienceService`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path \| None` | `None` | A path within the repository, or ``None`` for the current directory. |

Returns: `ExperienceService` — A configured service which no-ops if its plane cannot be used.

### Method `ExperienceService.refresh`

Refresh stale generations off the hook path.

`refresh() -> None`

### Method `ExperienceService.record`

Append a redacted candidate and return its identity.

Tier routing deliberately reads the submitted trigger before the
executable is reduced to its basename.

`record(draft: LessonDraft, *, session: str, source: LessonSource, seat: str = '') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `draft` | `LessonDraft` |  |  |
| `session` | `str` |  |  |
| `source` | `LessonSource` |  |  |
| `seat` | `str` | `''` |  |

Returns: `str`

### Method `ExperienceService.match_failure`

Read the best published deterministic match without rebuilding.

`match_failure(command: str, error: str, *, session: str) -> Lesson | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  |  |
| `error` | `str` |  |  |
| `session` | `str` |  |  |

Returns: `Lesson | None`

### Method `ExperienceService.brief`

Return confirmed-only bounded bullets, or an empty string.

`brief(title: str, files: Sequence[str], *, max_entries: int | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  |  |
| `files` | `Sequence[str]` |  |  |
| `max_entries` | `int \| None` | `None` |  |

Returns: `str`

### Method `ExperienceService.list_lessons`

Return current reduced lessons filtered by state and tier.

`list_lessons(*, state: LessonState | None = None, tier: LessonTier | None = None) -> list[Lesson]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `LessonState \| None` | `None` |  |
| `tier` | `LessonTier \| None` | `None` |  |

Returns: `list[Lesson]`

### Method `ExperienceService.get_lesson`

Return a reduced lesson if available.

`get_lesson(lesson_id: str) -> Lesson | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lesson_id` | `str` |  |  |

Returns: `Lesson | None`

### Method `ExperienceService.retire`

Append terminal retirement without deleting history.

`retire(lesson_id: str, *, reason: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lesson_id` | `str` |  |  |
| `reason` | `str` |  |  |

Returns: `bool`

## Alias `Lesson`

Re-exported from [`parrot.knowledge.wiki.experience.models.Lesson`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `LessonDraft`

Re-exported from [`parrot.knowledge.wiki.experience.models.LessonDraft`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `LessonSource`

Re-exported from [`parrot.knowledge.wiki.experience.models.LessonSource`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `LessonState`

Re-exported from [`parrot.knowledge.wiki.experience.models.LessonState`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `LessonTier`

Re-exported from [`parrot.knowledge.wiki.experience.models.LessonTier`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `WikiProjectConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiProjectConfig`](API-Reference-parrot.knowledge.wiki.project).

## Alias `append_event`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.append_event`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `authoring_identity`

Re-exported from [`parrot.knowledge.wiki.identity.authoring_identity`](API-Reference-parrot.knowledge.wiki.identity).

## Alias `failure_signature`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.failure_signature`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `find_shared_root`

Re-exported from [`parrot.knowledge.wiki.project.find_shared_root`](API-Reference-parrot.knowledge.wiki.project).

## Alias `is_repo_local_command`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.is_repo_local_command`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `leading_command`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.leading_command`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `lesson_id_for`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.lesson_id_for`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Attribute `logger`

## Alias `match_score`

Re-exported from [`parrot.knowledge.wiki.experience.reducer.match_score`](API-Reference-parrot.knowledge.wiki.experience.reducer).

## Alias `redact`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.redact`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `reduce_events`

Re-exported from [`parrot.knowledge.wiki.experience.reducer.reduce_events`](API-Reference-parrot.knowledge.wiki.experience.reducer).

## Alias `solution_rev_for`

Re-exported from [`parrot.knowledge.wiki.experience.models.solution_rev_for`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `validate_event`

Re-exported from [`parrot.knowledge.wiki.experience.models.validate_event`](API-Reference-parrot.knowledge.wiki.experience.models).
