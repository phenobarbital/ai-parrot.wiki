# parrot.handlers.studio.storage.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/studio/storage/models.py)

Agent Studio storage types (spec §2.4). Records are frozen; payloads are Pydantic.

## Alias `AgentMCPServerSpec`

Re-exported from [`parrot.tools.spec.AgentMCPServerSpec`](API-Reference-parrot.tools.spec).

## Alias `CreateAgentRequest`

Re-exported from [`parrot.handlers.studio.models.CreateAgentRequest`](API-Reference-parrot.handlers.studio.models).

## Attribute `INVALID_CONFIG_MESSAGE`

## Alias `MCP_SECRET_FIELDS`

Re-exported from [`parrot.tools.spec.MCP_SECRET_FIELDS`](API-Reference-parrot.tools.spec).

## Attribute `RESERVED_CONFIG_KEY_MESSAGE`

Type: `Final`

## Attribute `STUDIO_FORBIDDEN_CONFIG_KEYS`

Type: `Final`

## Attribute `STUDIO_KEY_PREFIX`

Type: `Final`

## Attribute `STUDIO_MODEL_PARAM_KEYS`

Type: `Final`

## Attribute `STUDIO_RESERVED_CONFIG_KEYS`

Type: `Final`

## Attribute `STUDIO_TENANT_CONFIG_KEYS`

Type: `Final[frozenset[str]]`

## Attribute `STUDIO_TOOLING_REF_PREFIX`

Type: `Final`

## Class `StudioAgentBundle`

Name + definition + tooling + assets. Secret-bearing fields are refused.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `definition` | `StudioAgentDefinition` |  |  |
| `toolkits` | `list[ToolkitSpec]` |  |  |
| `mcp_servers` | `list[AgentMCPServerSpec]` |  |  |
| `assets` | `list[StudioAssetInput]` |  |  |

## Class `StudioAgentDefinition`

What POST /agents accepts, minus transport flags and the name.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | `Literal[1]` | `1` |  |
| `bot_class` | `str` | `'BasicBot'` |  |
| `llm` | `str \| None` | `None` |  |
| `model_params` | `StudioModelParams` |  |  |
| `system_prompt` | `str \| None` | `None` |  |
| `description` | `str \| None` | `None` |  |
| `category` | `str` | `'general'` |  |
| `tools` | `list[str]` |  |  |
| `config` | `dict[str, Any]` |  |  |

### Method `StudioAgentDefinition.from_create_request`

Normalise the FEAT-467 payload; drops ``persist`` and ``name``.

`from_create_request(req: CreateAgentRequest) -> 'StudioAgentDefinition'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `req` | `CreateAgentRequest` |  |  |

Returns: `'StudioAgentDefinition'`

## Class `StudioAgentHead`

Result of the per-lookup revalidation query and of the row lock.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `UUID` |  |  |
| `version` | `int` |  |  |
| `status` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `UUID` |  |  |
| `version` | `int` |  |  |
| `status` | `str` |  |  |

## Class `StudioAgentKey`

Qualified runtime key of a Studio agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` |  |  |
| `name` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` |  |  |
| `name` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `qualified` | `str` | ``studio:<tenant>:<name>``, or ``studio:-:<name>`` for tenant None. |

### Method `StudioAgentKey.parse`

Parse a qualified key; raise ``ValueError`` on a malformed one.

`parse(qualified: str) -> 'StudioAgentKey'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `qualified` | `str` |  |  |

Returns: `'StudioAgentKey'`

## Class `StudioAgentPatch`

PATCH /agents/{name} body. Merge-patch of the General fields; omitted = unchanged.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `description` | `str \| None` | `None` |  |
| `llm` | `str \| None` | `None` |  |
| `model_params` | `StudioModelParams \| None` | `None` |  |
| `system_prompt` | `str \| None` | `None` |  |
| `category` | `str \| None` | `None` |  |
| `expected_version` | `int \| None` | `None` |  |

## Class `StudioAgentRecord`

An ``ai_agents`` row.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `UUID` |  |  |
| `tenant` | `str \| None` |  |  |
| `name` | `str` |  |  |
| `owner` | `str` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `tuple[str, ...]` |  |  |
| `definition` | `StudioAgentDefinition` |  |  |
| `status` | `str` |  |  |
| `version` | `int` |  |  |
| `created_at` | `datetime` |  |  |
| `updated_at` | `datetime` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `UUID` |  |  |
| `tenant` | `str \| None` |  |  |
| `name` | `str` |  |  |
| `owner` | `str` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `tuple[str, ...]` |  |  |
| `definition` | `StudioAgentDefinition` |  |  |
| `status` | `str` |  |  |
| `version` | `int` |  |  |
| `created_at` | `datetime` |  |  |
| `updated_at` | `datetime` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `key` | `StudioAgentKey` | Qualified key of this agent. |
| `tooling_ref` | `str` | ``studio-agent:<agent_id>`` (canonical lowercase hyphenated UUID). |

## Class `StudioAgentSnapshot`

One consistent read of an agent and all its children.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `StudioAgentRecord` |  |  |
| `assets` | `tuple[StudioAssetRecord, ...]` |  |  |
| `tooling` | `tuple[StudioToolingRecord, ...]` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `StudioAgentRecord` |  |  |
| `assets` | `tuple[StudioAssetRecord, ...]` |  |  |
| `tooling` | `tuple[StudioToolingRecord, ...]` |  |  |

## Class `StudioAssetInput`

One asset (identity / kb / skills) of an agent bundle.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['identity', 'kb', 'skills']` |  |  |
| `name` | `str` |  |  |
| `content` | `str` |  |  |
| `content_type` | `str` | `'text/markdown'` |  |

## Class `StudioAssetRecord`

An ``ai_agent_assets`` row.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `UUID` |  |  |
| `kind` | `str` |  |  |
| `name` | `str` |  |  |
| `content` | `str \| None` |  |  |
| `content_type` | `str` |  |  |
| `size` | `int` |  |  |
| `sha256` | `str` |  |  |
| `storage_uri` | `str \| None` |  |  |
| `updated_at` | `datetime` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `UUID` |  |  |
| `kind` | `str` |  |  |
| `name` | `str` |  |  |
| `content` | `str \| None` |  |  |
| `content_type` | `str` |  |  |
| `size` | `int` |  |  |
| `sha256` | `str` |  |  |
| `storage_uri` | `str \| None` |  |  |
| `updated_at` | `datetime` |  |  |

## Class `StudioAssetTooLarge`

Asset or per-agent quota exceeded (413).

## Class `StudioDraftRecord`

An ``ai_agent_drafts`` row.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `draft_id` | `UUID` |  |  |
| `tenant` | `str \| None` |  |  |
| `owner` | `str` |  |  |
| `name` | `str` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `tuple[str, ...]` |  |  |
| `bundle` | `StudioAgentBundle` |  |  |
| `validation` | `dict` |  |  |
| `status` | `str` |  |  |
| `version` | `int` |  |  |
| `activated_agent_id` | `UUID \| None` |  |  |
| `created_at` | `datetime` |  |  |
| `updated_at` | `datetime` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `draft_id` | `UUID` |  |  |
| `tenant` | `str \| None` |  |  |
| `owner` | `str` |  |  |
| `name` | `str` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `tuple[str, ...]` |  |  |
| `bundle` | `StudioAgentBundle` |  |  |
| `validation` | `dict` |  |  |
| `status` | `str` |  |  |
| `version` | `int` |  |  |
| `activated_agent_id` | `UUID \| None` |  |  |
| `created_at` | `datetime` |  |  |
| `updated_at` | `datetime` |  |  |

## Class `StudioModelParams`

LLM sampling settings. The ONLY source of these values for a Studio agent.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `temperature` | `float \| None` | `None` |  |
| `max_tokens` | `int \| None` | `None` |  |
| `top_k` | `int \| None` | `None` |  |
| `top_p` | `float \| None` | `None` |  |

## Class `StudioNameConflict`

Duplicate name in the partition (409).

## Class `StudioNotFound`

Row vanished under the lock (404).

## Class `StudioPartition`

The ONLY way to address rows. tenant=None is the non-tenant partition.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant` | `str \| None` |  |  |
| `GLOBAL` | `'StudioPartition'` |  |  |

### Method `StudioPartition.from_scope`

Build a partition from any object exposing ``.tenant`` (duck-typed).

`from_scope(scope: Any) -> 'StudioPartition'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `Any` |  |  |

Returns: `'StudioPartition'`

## Class `StudioSkillRecord`

An ``ai_skills`` row.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `UUID` |  |  |
| `tenant` | `str \| None` |  |  |
| `owner` | `str` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `tuple[str, ...]` |  |  |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `category` | `str` |  |  |
| `triggers` | `list` |  |  |
| `body` | `str` |  |  |
| `version` | `int` |  |  |
| `status` | `str` |  |  |
| `search_index_stale` | `bool` |  |  |
| `created_at` | `datetime` |  |  |
| `updated_at` | `datetime` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `skill_id` | `UUID` |  |  |
| `tenant` | `str \| None` |  |  |
| `owner` | `str` |  |  |
| `visibility` | `str` |  |  |
| `allowed_groups` | `tuple[str, ...]` |  |  |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `category` | `str` |  |  |
| `triggers` | `list` |  |  |
| `body` | `str` |  |  |
| `version` | `int` |  |  |
| `status` | `str` |  |  |
| `search_index_stale` | `bool` |  |  |
| `created_at` | `datetime` |  |  |
| `updated_at` | `datetime` |  |  |

## Class `StudioStaleAuthorization`

``authorized_version`` moved; the handler re-authorises once.

## Class `StudioStorageError`

A statement failed (asyncdb error tuple) → 500.

## Class `StudioStorageUnavailable`

Storage not reachable (503 studio_storage_unavailable).

## Class `StudioToolingRecord`

An ``ai_agent_tooling`` row.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `UUID` |  |  |
| `kind` | `str` |  |  |
| `slug` | `str` |  |  |
| `position` | `int` |  |  |
| `config` | `dict` |  |  |
| `secret_refs` | `dict` |  |  |
| `vault_owner` | `str \| None` |  |  |
| `updated_at` | `datetime` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `UUID` |  |  |
| `kind` | `str` |  |  |
| `slug` | `str` |  |  |
| `position` | `int` |  |  |
| `config` | `dict` |  |  |
| `secret_refs` | `dict` |  |  |
| `vault_owner` | `str \| None` |  |  |
| `updated_at` | `datetime` |  |  |

## Class `StudioToolingRefused`

Tenant tooling policy refused the tooling (422 tooling_not_permitted).

## Class `StudioVersionConflict`

Client ``expected_version`` is stale (409 version_conflict).

## Class `StudioWriteGuard`

Preconditions checked under the agent (or draft) row lock, in the write transaction.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `authorized_version` | `int \| None` | `None` |  |
| `expected_version` | `int \| None` | `None` |  |
| `authorized_id` | `Any` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `authorized_version` | `int \| None` | `None` |  |
| `expected_version` | `int \| None` | `None` |  |
| `authorized_id` | `Any` | `None` |  |

### Method `StudioWriteGuard.for_record`

The guard authorizing exactly ``record`` (an agent or draft record); no guard fields when ``None``.

`for_record(record: Any, *, expected_version: int | None = None) -> 'StudioWriteGuard'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `record` | `Any` |  |  |
| `expected_version` | `int \| None` | `None` |  |

Returns: `'StudioWriteGuard'`

### Method `StudioWriteGuard.check`

Under the row lock: VersionConflict, then StaleAuthorization (version, then identity). Returns ``head``.

`check(head: 'StudioAgentHead', name: str) -> 'StudioAgentHead'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `head` | `'StudioAgentHead'` |  |  |
| `name` | `str` |  |  |

Returns: `'StudioAgentHead'`

## Alias `ToolkitSpec`

Re-exported from [`parrot.tools.spec.ToolkitSpec`](API-Reference-parrot.tools.spec).

## Alias `build_schema_envelope`

Re-exported from [`parrot.tools.config_schema.build_schema_envelope`](API-Reference-parrot.tools.config_schema).

## Alias `is_secret_name`

Re-exported from [`parrot.tools.config_schema.is_secret_name`](API-Reference-parrot.tools.config_schema).

## Function `model_param_errors`

Per-field detail entries for a validation error made only of :class:`StudioModelParams` errors.

Each entry is ``{"field", "constraint", "limit", "message"}``: ``constraint`` is the violated bound
(``gt``/``ge``/``lt``/``le``, with ``limit`` its value) or ``"type"`` (``limit`` ``None``) for a value of
the wrong type. Returns ``None`` when ANY error is about something else (an unknown key, a reserved key,
another field), so the caller keeps its own refusal code.

`model_param_errors(exc: ValidationError) -> list[dict[str, Any]] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exc` | `ValidationError` |  |  |

Returns: `list[dict[str, Any]] | None`

## Alias `secret_paths`

Re-exported from [`parrot.tools.config_schema.secret_paths`](API-Reference-parrot.tools.config_schema).
