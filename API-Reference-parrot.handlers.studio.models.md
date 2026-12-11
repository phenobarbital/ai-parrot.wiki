# parrot.handlers.studio.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/studio/models.py)

Shared Pydantic request/response models for ``/api/v1/astudio/*``.

FEAT-467 TASK-2511 (spec §2 Data Models). Handlers import from here
rather than declaring per-endpoint duplicates, so the request/response
contract for the Studio API stays in one place across the
``handlers/studio/`` package.

## Class `AgentMcpServersPutRequest`

``PUT /astudio/agents/{name}/mcp-servers`` payload (replaces the list).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `servers` | `list[dict[str, Any]]` |  |  |

## Class `AgentMcpServersResponse`

``GET /astudio/agents/{name}/mcp-servers`` — masked dumps.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |
| `editable` | `bool` |  |  |
| `reason` | `str \| None` | `None` |  |
| `servers` | `list[dict[str, Any]]` |  |  |

## Class `AgentToolkitsResponse`

``GET /astudio/agents/{name}/toolkits`` — specs are masked dumps.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |
| `editable` | `bool` |  |  |
| `reason` | `str \| None` | `None` |  |
| `toolkits` | `list[dict[str, Any]]` |  |  |
| `unavailable` | `list[str]` |  |  |
| `failed` | `list[dict[str, str]]` |  |  |

## Class `ByokKeyRequest`

``POST /astudio/keys`` payload (TASK-2516).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  | LLM provider id — validated against ``parrot.clients.factory.SUPPORTED_CLIENTS`` by the handler. |
| `api_key` | `SecretStr` |  | The provider API key. ``SecretStr`` so it never appears in logs/reprs; never returned in plaintext (spec §7 BYOK security). |

## Class `CreateAgentRequest`

``POST /astudio/agents`` payload (TASK-2512).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Agent slug — validated against :data:`handlers.studio._base.STUDIO_SLUG_RE` by the handler. |
| `bot_class` | `str` | `'BasicBot'` | Agent base class name (e.g. ``"BasicBot"``, ``"Agent"``). |
| `llm` | `str \| None` | `None` | Optional ``"provider:model"`` string. |
| `description` | `str \| None` | `None` | Optional human-readable description. |
| `persist` | `bool` | `False` | When ``True``, also writes an ``agent:``-keyed YAML definition via ``AgentRegistry.create_agent_definition`` (FEAT-467 TASK-2509) under ``AGENTS_DIR/agents/<category>/``. |
| `category` | `str` | `'general'` | YAML category sub-directory (only relevant when ``persist=True``). |
| `config` | `dict[str, Any]` |  | Free-form startup config merged into the agent's kwargs. |
| `visibility` | `Literal['private', 'tenant', 'groups']` | `'private'` | ``private`` \| ``tenant`` \| ``groups`` (FEAT-605; read by the create handler, which validates it against the caller's scope before stamping it). |
| `allowed_groups` | `list[str]` |  | Groups granted access when ``visibility == "groups"``. |

## Class `DraftValidationReport`

Static-validation result for a generated draft agent (TASK-2513).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `passed` | `bool` |  | ``True`` when the draft cleared AST/import-allowlist/ single-subclass validation. |
| `errors` | `list[dict[str, Any]]` |  | Validation findings — each a dict with ``line``, ``code``, and ``message`` keys. |

## Alias `ReloadResult`

Re-exported from [`parrot.manager.manager.ReloadResult`](API-Reference-parrot.manager.manager).

## Alias `SkillCategory`

Re-exported from [`parrot.skills.models.SkillCategory`](API-Reference-parrot.skills.models).

## Class `SkillPublishRequest`

``POST /astudio/skills`` payload (TASK-2515).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Skill name (unique within the shared org-wide catalog). |
| `description` | `str` |  | Human-readable description. |
| `category` | `SkillCategory` |  | Constrained to :class:`~parrot.skills.models.SkillCategory`; out-of-vocabulary values map to ``general`` (handler-side). |
| `triggers` | `list[str]` |  | Trigger phrases/commands for the skill. |
| `body` | `str` |  | Skill markdown body (including frontmatter). |
| `visibility` | `Literal['private', 'tenant', 'groups']` | `'private'` | ``private`` \| ``tenant`` \| ``groups`` (FEAT-605; read by the publish handler, which validates it against the caller's scope before stamping it). |
| `allowed_groups` | `list[str]` |  | Groups granted access when ``visibility == "groups"``. |

## Class `StudioCapabilities`

``GET {prefix}/me`` body (FEAT-605 C7).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str \| None` |  |  |
| `tenant` | `str \| None` |  |  |
| `may_author` | `bool` |  |  |
| `may_administer` | `bool` |  |  |
| `enabled` | `bool` |  |  |
| `is_superuser` | `bool` |  |  |

## Class `StudioError`

Common Studio error response shape.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  | Human-readable error description. |
| `code` | `str \| None` | `None` | Optional machine-readable error code (e.g. ``"not_found"``). |
| `details` | `dict[str, Any] \| list[dict[str, Any]] \| None` | `None` | Optional structured detail payload (validation errors, offending fields, etc.). |

## Class `ToolkitConfigPutRequest`

``PUT /astudio/agents/{name}/toolkits/{slug}`` payload (FEAT-593).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `params` | `dict[str, Any]` |  |  |
| `user_overridable` | `list[str]` |  |  |

## Class `ToolkitOptionsResponse`

``GET …/toolkits/{slug}/options/{param}``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `options` | `list[dict[str, str]]` |  |  |

## Class `ToolkitPersistResponse`

Response of every agent-level tooling write.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |
| `slug` | `str \| None` | `None` |  |
| `reload_required` | `bool` | `True` |  |
| `persisted` | `bool` | `True` |  |
| `version` | `int \| None` | `None` |  |

## Class `VisibilityUpdateRequest`

``PATCH …/visibility`` body (FEAT-605).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `visibility` | `Literal['private', 'tenant', 'groups']` |  |  |
| `allowed_groups` | `list[str]` |  |  |
