# parrot.skills.routing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/skills/routing.py)

Cosine-ranked skill routing under one per-turn body budget.

## Attribute `EmbedFn`

## Class `RoutedSkill`

One full skill body chosen for the request tail.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `source` | `Literal['file', 'registry']` |  |  |
| `similarity` | `float` |  |  |
| `token_count` | `int` |  |  |
| `content` | `str` |  |  |
| `untrusted` | `bool` | `False` | Agent-authored content (registry skills, learned file skills); rendered inside an untrusted fence. |

## Alias `SkillDefinition`

Re-exported from [`parrot.skills.models.SkillDefinition`](API-Reference-parrot.skills.models).

## Alias `SkillRegistry`

Re-exported from [`parrot.skills.store.SkillRegistry`](API-Reference-parrot.skills.store).

## Class `SkillRouter`

Merge both skill populations within count and token budgets.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embed` | `EmbedFn` |  |  |
| `index_provider` | `Callable[[], Optional[SkillRoutingIndex]]` |  |  |
| `registry_provider` | `Callable[[], Union[SkillRegistry, Sequence[SkillRegistry], None]]` |  |  |
| `max_skills` | `int` |  |  |
| `max_tokens` | `int` |  |  |
| `threshold` | `float` |  |  |
| `logger` | `Optional[logging.Logger]` | `None` |  |

### Method `SkillRouter.route`

Embed once, merge, rank and budget candidates; fail open on errors.

`route(question: str, *, exclude: Collection[str] = ()) -> List[RoutedSkill]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `exclude` | `Collection[str]` | `()` |  |

Returns: `List[RoutedSkill]`

## Class `SkillRoutingIndex`

Replacement index over name, description and trigger embeddings.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embed` | `EmbedFn` |  |  |

### Method `SkillRoutingIndex.rebuild`

Replace entries atomically; an empty input clears the index.

`rebuild(skills: Sequence[SkillDefinition]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skills` | `Sequence[SkillDefinition]` |  |  |

### Method `SkillRoutingIndex.search`

Return qualifying cosine matches in descending order.

`search(query_embedding: np.ndarray, *, threshold: float, max_results: int) -> List[Tuple[SkillDefinition, float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query_embedding` | `np.ndarray` |  |  |
| `threshold` | `float` |  |  |
| `max_results` | `int` |  |  |

Returns: `List[Tuple[SkillDefinition, float]]`

## Alias `SkillSource`

Re-exported from [`parrot.skills.models.SkillSource`](API-Reference-parrot.skills.models).

## Function `render_active_skill`

Body of a ``/trigger`` skill; learned (agent-authored) ones are fenced like routed ones.

`render_active_skill(skill: SkillDefinition) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill` | `SkillDefinition` |  |  |

Returns: `str`

## Function `render_routed_skills`

Trusted bodies verbatim; untrusted ones fenced with an escaped closing tag, plus one security note.

`render_routed_skills(routed: Sequence[RoutedSkill]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `routed` | `Sequence[RoutedSkill]` |  |  |

Returns: `str`
