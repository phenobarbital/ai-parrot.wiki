# parrot.skills.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/skills/models.py)

SkillRegistry Models for AI-Parrot Framework.

Git-like versioned skill/knowledge registry that allows:
- Agents to document learned skills and patterns
- Version control with unified diffs
- Skill discovery and retrieval
- Provenance tracking (who created/updated)

## Class `ContentType`

How the version content is stored.

## Class `DeprecateSkillArgs`

Arguments for deprecating a skill.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` |  | Skill ID to deprecate |
| `reason` | `str` | `''` | Reason for deprecation |

## Class `ExtractedSkill`

LLM-extracted skill from conversation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Concise skill name |
| `description` | `str` |  | What this skill does (1-2 sentences) |
| `content` | `str` |  | Full skill content in Markdown format |
| `category` | `str` | `'general'` | Skill category |
| `tags` | `list[str]` |  | Relevant tags |
| `triggers` | `list[str]` |  | When to use this skill |
| `confidence` | `float` | `0.8` | Confidence this is worth saving |

## Class `ReadSkillArgs`

Arguments for reading a skill.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` |  | Skill ID to read |
| `version` | `int \| None` | `None` | Specific version, or None for latest |

## Class `SearchSkillArgs`

Arguments for searching skills.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Search query |
| `category` | `str \| None` | `None` | Filter by category |
| `tags` | `list[str] \| None` | `None` | Filter by tags (any match) |
| `include_deprecated` | `bool` | `False` | Include deprecated skills |
| `max_results` | `int` | `5` | Maximum results |

## Class `Skill`

A versioned skill/knowledge document.

Contains metadata + version history.
The actual content is stored in SkillVersion objects.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` | `(lambda: str(uuid.uuid4()))()` |  |
| `namespace` | `str` | `'default'` |  |
| `owner_agent_id` | `str` | `''` |  |
| `owner_user_id` | `str` | `''` |  |
| `metadata` | `SkillMetadata` | `(lambda: SkillMetadata(name='Untitled Skill', description=''))()` |  |
| `status` | `SkillStatus` | `SkillStatus.ACTIVE` |  |
| `current_version` | `int` | `0` |  |
| `version_count` | `int` | `0` |  |
| `created_at` | `datetime` | `datetime.now()` |  |
| `updated_at` | `datetime` | `datetime.now()` |  |
| `access_count` | `int` | `0` |  |
| `usefulness_score` | `float` | `0.0` |  |
| `embedding` | `list[float] \| None` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` | `field(default_factory=lambda: str(uuid.uuid4()))` |  |
| `namespace` | `str` | `'default'` |  |
| `owner_agent_id` | `str` | `''` |  |
| `owner_user_id` | `str` | `''` |  |
| `metadata` | `SkillMetadata` | `field(default_factory=lambda: SkillMetadata(name='Untitled Skill', description=''))` |  |
| `status` | `SkillStatus` | `SkillStatus.ACTIVE` |  |
| `current_version` | `int` | `0` |  |
| `version_count` | `int` | `0` |  |
| `created_at` | `datetime` | `field(default_factory=datetime.now)` |  |
| `updated_at` | `datetime` | `field(default_factory=datetime.now)` |  |
| `access_count` | `int` | `0` |  |
| `usefulness_score` | `float` | `0.0` |  |
| `embedding` | `list[float] \| None` | `field(default=None, repr=False)` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `searchable_text` | `str` | Text for embedding generation. |

### Method `Skill.to_dict`

`to_dict() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `Skill.from_dict`

`from_dict(data: dict[str, Any]) -> Skill`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  |  |

Returns: `Skill`

## Class `SkillCategory`

Categories for organizing skills.

## Class `SkillDefinition`

Parsed skill from a .md file with YAML frontmatter.

Represents a lightweight behavioral instruction that activates
on demand via deterministic /trigger patterns.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `triggers` | `list[str]` |  |  |
| `source` | `SkillSource` | `SkillSource.AUTHORED` |  |
| `priority` | `int` | `90` |  |
| `version` | `str` | `'1.0'` |  |
| `category` | `str \| None` | `None` |  |
| `template_body` | `str` |  |  |
| `token_count` | `int` |  |  |
| `file_path` | `Path` |  |  |
| `assets_dir` | `Path \| None` | `None` | Filesystem dir for composite skills; None for single-file. |
| `global_only` | `bool` | `False` | Tenant skill trees may not shadow this skill by name or trigger (FEAT-707). |
| `suggestions` | `list[SkillSuggestion]` |  | Follow-up chips emitted when this skill is the turn's skill (FEAT-752). |
| `procedure` | `dict[str, Any] \| None` | `None` | Optional graph fields (FEAT-891); validated into a ProcedureSpec by the producer. |
| `MAX_TOKENS` | `int` | `1500` |  |

## Class `SkillLoadReject`

One rejected file with an inspectable reason.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |
| `name` | `str \| None` | `None` |  |
| `reason` | `Literal['token_limit', 'invalid']` |  |  |
| `detail` | `str` |  |  |
| `token_count` | `int \| None` | `None` |  |
| `max_tokens` | `int \| None` | `None` |  |

## Class `SkillLoadReport`

Agent/view discovery result at the effective body limit.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_tokens` | `int` |  |  |
| `loaded` | `list[str]` |  |  |
| `rejected` | `list[SkillLoadReject]` |  |  |
| `trigger_conflicts` | `list[SkillTriggerConflict]` | `[]` |  |

## Class `SkillMetadata`

Searchable metadata for a skill.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `category` | `SkillCategory` | `SkillCategory.GENERAL` |  |
| `tags` | `list[str]` | `list()` |  |
| `triggers` | `list[str]` | `list()` |  |
| `related_tools` | `list[str]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `category` | `SkillCategory` | `SkillCategory.GENERAL` |  |
| `tags` | `list[str]` | `field(default_factory=list)` |  |
| `triggers` | `list[str]` | `field(default_factory=list)` |  |
| `related_tools` | `list[str]` | `field(default_factory=list)` |  |

### Method `SkillMetadata.to_dict`

`to_dict() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `SkillMetadata.from_dict`

`from_dict(data: dict[str, Any]) -> SkillMetadata`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  |  |

Returns: `SkillMetadata`

## Class `SkillSearchResult`

Result from skill search.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill` | `Skill` |  |  |
| `content` | `str` |  |  |
| `similarity_score` | `float` |  |  |
| `relevance_score` | `float` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `skill` | `Skill` |  |  |
| `content` | `str` |  |  |
| `similarity_score` | `float` |  |  |
| `relevance_score` | `float` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `summary` | `str` | Brief summary for context injection. |

## Class `SkillSource`

Origin of the skill.

## Class `SkillStatus`

Lifecycle status of a skill.

## Class `SkillSuggestion`

A follow-up chip declared under ``suggestions:`` in skill frontmatter (FEAT-752).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  |  |
| `prompt` | `str` |  |  |
| `output_mode` | `str \| None` | `None` |  |

## Class `SkillTokenLimitError`

A parsed skill body exceeds the effective limit.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `token_count` | `int` |  |  |
| `max_tokens` | `int` |  |  |

## Class `SkillTriggerConflict`

A registered skill whose triggers were partly taken by earlier skills.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  |  |
| `name` | `str` |  |  |
| `skipped_triggers` | `list[str]` |  |  |
| `owners` | `dict[str, str]` |  |  |

## Class `SkillVersion`

A single immutable version of a skill.

Version 0: stores full content
Version 1+: stores unified diff against previous version

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version_id` | `str` | `(lambda: str(uuid.uuid4()))()` |  |
| `skill_id` | `str` | `''` |  |
| `version_number` | `int` | `0` |  |
| `content_type` | `ContentType` | `ContentType.FULL` |  |
| `content` | `str` | `''` |  |
| `content_hash` | `str` | `''` |  |
| `created_by` | `str` | `''` |  |
| `created_at` | `datetime` | `datetime.now()` |  |
| `commit_message` | `str` | `''` |  |
| `parent_version_id` | `str \| None` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version_id` | `str` | `field(default_factory=lambda: str(uuid.uuid4()))` |  |
| `skill_id` | `str` | `''` |  |
| `version_number` | `int` | `0` |  |
| `content_type` | `ContentType` | `ContentType.FULL` |  |
| `content` | `str` | `''` |  |
| `content_hash` | `str` | `''` |  |
| `created_by` | `str` | `''` |  |
| `created_at` | `datetime` | `field(default_factory=datetime.now)` |  |
| `commit_message` | `str` | `''` |  |
| `parent_version_id` | `str \| None` | `None` |  |

### Method `SkillVersion.to_dict`

`to_dict() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `SkillVersion.from_dict`

`from_dict(data: dict[str, Any]) -> SkillVersion`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  |  |

Returns: `SkillVersion`

## Class `SkillVersionsArgs`

Arguments for listing skill versions.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `str` |  | Skill ID |

## Class `UploadSkillArgs`

Arguments for uploading/updating a skill.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Skill name (human readable) |
| `content` | `str` |  | Full skill content in Markdown |
| `description` | `str` | `''` | Brief description of what this skill does |
| `category` | `str` | `'general'` | Category: tool_usage, workflow, domain, error_handling, etc. |
| `tags` | `list[str]` |  | Tags for search |
| `triggers` | `list[str]` |  | Patterns that should activate this skill |
| `commit_message` | `str` | `''` | Why this version was created |
| `skill_id` | `str \| None` | `None` | Existing skill_id to update, or None for new |
