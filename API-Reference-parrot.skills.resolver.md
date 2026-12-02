# parrot.skills.resolver

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/skills/resolver.py)

One request-local decision for explicit triggers and optional routing.

## Alias `RoutedSkill`

Re-exported from [`parrot.skills.routing.RoutedSkill`](API-Reference-parrot.skills.routing).

## Alias `SkillDefinition`

Re-exported from [`parrot.skills.models.SkillDefinition`](API-Reference-parrot.skills.models).

## Alias `SkillRouter`

Re-exported from [`parrot.skills.routing.SkillRouter`](API-Reference-parrot.skills.routing).

## Class `SkillTurn`

Resolved model-facing question and separately rendered routing tail.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `triggered` | `str \| None` |  |  |
| `routed` | `list[RoutedSkill]` |  |  |
| `routed_context` | `str` |  |  |
| `direct_response` | `Optional[str]` | `None` |  |

## Class `SkillTurnResolver`

Preserve preset skills, detect once and optionally route remaining text.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `view_provider` | `Callable[[], Any]` |  |  |
| `router` | `Optional[SkillRouter]` | `None` |  |
| `logger` | `Optional[logging.Logger]` | `None` |  |

### Method `SkillTurnResolver.resolve`

Resolve one turn without mutating its canonical input.

`resolve(question: str) -> SkillTurn`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |

Returns: `SkillTurn`

## Class `TriggerMatch`

Detected skill plus the question sent to the model.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill` | `Optional[SkillDefinition]` |  |  |
| `question` | `str` |  |  |
| `is_direct` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `skill` | `Optional[SkillDefinition]` |  |  |
| `question` | `str` |  |  |
| `is_direct` | `bool` | `False` |  |

## Alias `current_active_skill`

Re-exported from [`parrot.skills.tenancy.current_active_skill`](API-Reference-parrot.skills.tenancy).

## Function `detect_trigger`

Detect only a leading slash; preserve reserved listing behavior.

`detect_trigger(query: str, view: Any) -> TriggerMatch`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  |  |
| `view` | `Any` |  |  |

Returns: `TriggerMatch`

## Alias `render_routed_skills`

Re-exported from [`parrot.skills.routing.render_routed_skills`](API-Reference-parrot.skills.routing).

## Alias `set_active_skill`

Re-exported from [`parrot.skills.tenancy.set_active_skill`](API-Reference-parrot.skills.tenancy).
