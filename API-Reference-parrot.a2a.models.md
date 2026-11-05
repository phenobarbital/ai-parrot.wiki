# parrot.a2a.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/a2a/models.py)

A2A Protocol Data Models.

Upgraded to the A2A Protocol Specification v1.0.0 while retaining backward
compatibility with the pre-release v0.3 wire format used by Microsoft Copilot
Studio's ``a2a-dotnet`` parser.

Serialization is *version-aware*: every ``to_dict()`` accepts a ``version``
argument (``"1.0"`` by default). v1.0 emits ProtoJSON ``SCREAMING_SNAKE_CASE``
enum values (``"TASK_STATE_SUBMITTED"``) and v1.0 field shapes; v0.3 emits the
legacy lowercase values (``"submitted"``) and the flat card shape. Every
``from_dict()`` auto-detects the incoming format and accepts BOTH.

## Class `A2AError`

A2A JSON-RPC error object.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `int` |  |  |
| `message` | `str` |  |  |
| `data` | `Optional[Any]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `int` |  |  |
| `message` | `str` |  |  |
| `data` | `Optional[Any]` | `None` |  |

### Method `A2AError.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `A2AError.from_dict`

`from_dict(data: Dict[str, Any]) -> A2AError`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `A2AError`

## Attribute `A2A_ERROR_CODES`

Type: `Dict[str, tuple]`

## Attribute `A2UI_EXTENSION_URI`

## Attribute `A2UI_MEDIA_TYPE`

## Class `APIKeySecurityScheme`

API key security scheme.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `''` |  |
| `location` | `str` | `'header'` |  |
| `description` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `name` |  |
| `location` | `str` | `location` |  |

### Method `APIKeySecurityScheme.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `APIKeySecurityScheme.from_dict`

`from_dict(data: Dict[str, Any]) -> APIKeySecurityScheme`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `APIKeySecurityScheme`

## Class `AgentCapabilities`

Capabilities supported by an agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `streaming` | `bool` | `True` |  |
| `push_notifications` | `bool` | `False` |  |
| `extended_agent_card` | `bool` | `False` |  |
| `extensions` | `List[AgentExtension]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `streaming` | `bool` | `True` |  |
| `push_notifications` | `bool` | `False` |  |
| `extended_agent_card` | `bool` | `False` |  |
| `extensions` | `List[AgentExtension]` | `field(default_factory=list)` |  |

### Method `AgentCapabilities.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `AgentCapabilities.from_dict`

`from_dict(data: Dict[str, Any]) -> AgentCapabilities`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `AgentCapabilities`

## Class `AgentCard`

Self-describing manifest for an agent (A2A v1.0 structure).

Replaces the flat v0.3 ``url`` + ``preferredTransport`` with a structured
``supported_interfaces`` array. The flat accessors remain available as
read-only backward-compat properties (``url``, ``preferred_transport``,
``protocol_version``) so existing consumers keep working.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `version` | `str` |  |  |
| `skills` | `List[AgentSkill]` |  |  |
| `supported_interfaces` | `List[AgentInterface]` | `list()` |  |
| `capabilities` | `AgentCapabilities` | `AgentCapabilities()` |  |
| `default_input_modes` | `List[str]` | `(lambda: ['text/plain', 'application/json'])()` |  |
| `default_output_modes` | `List[str]` | `(lambda: ['text/plain', 'application/json'])()` |  |
| `provider` | `Optional[AgentProvider]` | `None` |  |
| `documentation_url` | `Optional[str]` | `None` |  |
| `security_schemes` | `Optional[Dict[str, SecurityScheme]]` | `None` |  |
| `security_requirements` | `Optional[List[SecurityRequirement]]` | `None` |  |
| `signatures` | `Optional[List[AgentCardSignature]]` | `None` |  |
| `icon_url` | `Optional[str]` | `None` |  |
| `tags` | `List[str]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `version` | `str` |  |  |
| `skills` | `List[AgentSkill]` |  |  |
| `supported_interfaces` | `List[AgentInterface]` | `field(default_factory=list)` |  |
| `capabilities` | `AgentCapabilities` | `field(default_factory=AgentCapabilities)` |  |
| `default_input_modes` | `List[str]` | `field(default_factory=lambda: ['text/plain', 'application/json'])` |  |
| `default_output_modes` | `List[str]` | `field(default_factory=lambda: ['text/plain', 'application/json'])` |  |
| `provider` | `Optional[AgentProvider]` | `None` |  |
| `documentation_url` | `Optional[str]` | `None` |  |
| `security_schemes` | `Optional[Dict[str, SecurityScheme]]` | `None` |  |
| `security_requirements` | `Optional[List[SecurityRequirement]]` | `None` |  |
| `signatures` | `Optional[List[AgentCardSignature]]` | `None` |  |
| `icon_url` | `Optional[str]` | `None` |  |
| `tags` | `List[str]` | `field(default_factory=list)` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `url` | `Optional[str]` | Backward-compat: first interface URL (the v0.3 flat `url`). |
| `preferred_transport` | `str` | Backward-compat: first interface protocol binding. |
| `protocol_version` | `str` | Backward-compat: first interface protocol version. |

### Method `AgentCard.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `AgentCard.from_dict`

`from_dict(data: Dict[str, Any]) -> AgentCard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `AgentCard`

## Class `AgentCardSignature`

A JWS signature over the AgentCard (v1.0). Signing itself is out of scope.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `protected` | `str` |  |  |
| `signature` | `str` |  |  |
| `header` | `Optional[Dict[str, Any]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `protected` | `str` |  |  |
| `signature` | `str` |  |  |
| `header` | `Optional[Dict[str, Any]]` | `None` |  |

### Method `AgentCardSignature.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `AgentCardSignature.from_dict`

`from_dict(data: Dict[str, Any]) -> AgentCardSignature`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `AgentCardSignature`

## Class `AgentConfig`

Configuration for an A2A agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `port` | `int` |  |  |
| `skills` | `List[Dict[str, Any]]` |  |  |
| `system_prompt` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `port` | `int` |  |  |
| `skills` | `List[Dict[str, Any]]` |  |  |
| `system_prompt` | `str` |  |  |

## Class `AgentExtension`

A protocol extension declared by an agent (v1.0).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  |  |
| `description` | `Optional[str]` | `None` |  |
| `required` | `bool` | `False` |  |
| `params` | `Optional[Dict[str, Any]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  |  |
| `description` | `Optional[str]` | `None` |  |
| `required` | `bool` | `False` |  |
| `params` | `Optional[Dict[str, Any]]` | `None` |  |

### Method `AgentExtension.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

## Class `AgentInterface`

v1.0 AgentCard interface entry.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `protocol_binding` | `str` |  |  |
| `protocol_version` | `str` | `'1.0'` |  |
| `tenant` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `protocol_binding` | `str` |  |  |
| `protocol_version` | `str` | `'1.0'` |  |
| `tenant` | `Optional[str]` | `None` |  |

### Method `AgentInterface.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `AgentInterface.from_dict`

`from_dict(data: Dict[str, Any]) -> AgentInterface`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `AgentInterface`

## Class `AgentProvider`

Organization that provides the agent (v1.0).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `organization` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `organization` | `str` |  |  |

### Method `AgentProvider.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `AgentProvider.from_dict`

`from_dict(data: Dict[str, Any]) -> AgentProvider`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `AgentProvider`

## Class `AgentSkill`

A capability exposed by an agent (maps to a tool).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `tags` | `List[str]` | `list()` |  |
| `input_schema` | `Optional[Dict[str, Any]]` | `None` |  |
| `examples` | `List[str]` | `list()` |  |
| `input_modes` | `Optional[List[str]]` | `None` |  |
| `output_modes` | `Optional[List[str]]` | `None` |  |
| `security_requirements` | `Optional[List[SecurityRequirement]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `name` | `str` |  |  |
| `description` | `str` |  |  |
| `tags` | `List[str]` | `field(default_factory=list)` |  |
| `input_schema` | `Optional[Dict[str, Any]]` | `None` |  |
| `examples` | `List[str]` | `field(default_factory=list)` |  |
| `input_modes` | `Optional[List[str]]` | `None` |  |
| `output_modes` | `Optional[List[str]]` | `None` |  |
| `security_requirements` | `Optional[List[SecurityRequirement]]` | `None` |  |

### Method `AgentSkill.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `AgentSkill.from_dict`

`from_dict(data: Dict[str, Any]) -> AgentSkill`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `AgentSkill`

## Class `Artifact`

Output produced by an agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `artifact_id` | `str` |  |  |
| `parts` | `List[Part]` |  |  |
| `name` | `Optional[str]` | `None` |  |
| `description` | `Optional[str]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `artifact_id` | `str` |  |  |
| `parts` | `List[Part]` |  |  |
| `name` | `Optional[str]` | `None` |  |
| `description` | `Optional[str]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

### Method `Artifact.from_a2ui_envelope`

Wrap a display A2UI v1.0 ``createSurface`` envelope into an A2A Artifact.

The already-serialized envelope dict (from ``AIMessage.a2ui_envelope``) is placed
verbatim into a data :class:`Part` with the A2UI-A2A extension metadata — the a2a
layer never re-shapes it (``parrot.outputs.a2ui.serialization`` owns ``version``).
A legacy (pre-v1.0) dialect envelope (``"messageType" in envelope``) is normalized
via :func:`parrot.outputs.a2ui.serialization.deserialize` — the sole owner of that
normalization (FEAT-470 G5) — before the ``createSurface`` key is read; an
unrecognized/unnormalizable legacy shape is rejected, not guessed at.

`from_a2ui_envelope(envelope: Dict[str, Any], *, name: str = 'a2ui-surface', artifact_id: Optional[str] = None, allow_actions: bool = False) -> Artifact`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `Dict[str, Any]` |  | The serialized v1.0 (or legacy) envelope dict. |
| `name` | `str` | `'a2ui-surface'` | Artifact name. |
| `artifact_id` | `Optional[str]` | `None` | Optional explicit id (a UUID4 is generated when omitted). |
| `allow_actions` | `bool` | `False` | When ``True``, skip :func:`_reject_action_components` — the surface's components may declare a top-level ``action`` (FEAT-469 G5: interactive A2UI over A2A). Defaults to ``False`` (unchanged behaviour: FEAT-273/470's display-only restriction), and MUST only be passed ``True`` from a caller that has already confirmed the Agent Card declares the A2UI extension (spec §7 — otherwise the client has no way to handle the action). |

Returns: `Artifact` — class:`Artifact` carrying the envelope per the A2UI-A2A extension.

Raises:

- `TypeError` — If ``envelope`` is not a dict.
- `ValueError` — If the envelope is not a display ``createSurface``, or
(when ``allow_actions`` is ``False``) contains action-bearing
components.

### Method `Artifact.from_response`

Create artifact from an AIMessage or string response.

FEAT-273: when the response carries an ``a2ui_envelope`` (display surface), it is
wrapped via :meth:`from_a2ui_envelope`; otherwise the legacy text path is used
(byte-identical to before).

`from_response(response: Any, name: str = 'response') -> Artifact`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |
| `name` | `str` | `'response'` |  |

Returns: `Artifact`

### Method `Artifact.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

## Class `AuthenticationInfo`

Authentication details for a push notification webhook (v1.0).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scheme` | `str` |  |  |
| `credentials` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scheme` | `str` |  |  |
| `credentials` | `Optional[str]` | `None` |  |

### Method `AuthenticationInfo.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `AuthenticationInfo.from_dict`

`from_dict(data: Dict[str, Any]) -> AuthenticationInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `AuthenticationInfo`

## Class `HTTPAuthSecurityScheme`

HTTP authentication security scheme (Bearer/Basic).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scheme` | `str` | `'bearer'` |  |
| `bearer_format` | `Optional[str]` | `None` |  |
| `description` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scheme` | `str` | `scheme` |  |
| `bearer_format` | `Optional[str]` | `bearer_format` |  |

### Method `HTTPAuthSecurityScheme.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `HTTPAuthSecurityScheme.from_dict`

`from_dict(data: Dict[str, Any]) -> HTTPAuthSecurityScheme`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `HTTPAuthSecurityScheme`

## Class `Message`

Communication unit between agents.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message_id` | `str` |  |  |
| `role` | `Role` |  |  |
| `parts` | `List[Part]` |  |  |
| `context_id` | `Optional[str]` | `None` |  |
| `task_id` | `Optional[str]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |
| `extensions` | `Optional[List[str]]` | `None` |  |
| `reference_task_ids` | `Optional[List[str]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `message_id` | `str` |  |  |
| `role` | `Role` |  |  |
| `parts` | `List[Part]` |  |  |
| `context_id` | `Optional[str]` | `None` |  |
| `task_id` | `Optional[str]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |
| `extensions` | `Optional[List[str]]` | `None` |  |
| `reference_task_ids` | `Optional[List[str]]` | `None` |  |

### Method `Message.user`

`user(content: Union[str, Dict, List[Part]], **kwargs) -> Message`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `Union[str, Dict, List[Part]]` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Message`

### Method `Message.agent`

`agent(content: Union[str, Dict, List[Part]], **kwargs) -> Message`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `Union[str, Dict, List[Part]]` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Message`

### Method `Message.get_text`

Extract all text content from parts.

`get_text() -> str`

Returns: `str`

### Method `Message.get_data`

Extract structured data from parts.

`get_data() -> Optional[Dict[str, Any]]`

Returns: `Optional[Dict[str, Any]]`

### Method `Message.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `Message.from_dict`

`from_dict(data: Dict[str, Any]) -> Message`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `Message`

## Class `MutualTlsSecurityScheme`

Mutual TLS security scheme.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `description` | `Optional[str]` | `None` |  |

### Method `MutualTlsSecurityScheme.from_dict`

`from_dict(data: Dict[str, Any]) -> MutualTlsSecurityScheme`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `MutualTlsSecurityScheme`

## Class `OAuth2SecurityScheme`

OAuth 2.0 security scheme.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `flows` | `Optional[Dict[str, Any]]` | `None` |  |
| `description` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `flows` | `Optional[Dict[str, Any]]` | `flows or {}` |  |

### Method `OAuth2SecurityScheme.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `OAuth2SecurityScheme.from_dict`

`from_dict(data: Dict[str, Any]) -> OAuth2SecurityScheme`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `OAuth2SecurityScheme`

## Class `OpenIdConnectSecurityScheme`

OpenID Connect security scheme.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `open_id_connect_url` | `str` | `''` |  |
| `description` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `open_id_connect_url` | `str` | `open_id_connect_url` |  |

### Method `OpenIdConnectSecurityScheme.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `OpenIdConnectSecurityScheme.from_dict`

`from_dict(data: Dict[str, Any]) -> OpenIdConnectSecurityScheme`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `OpenIdConnectSecurityScheme`

## Class `Part`

Atomic content unit.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `Optional[str]` | `None` |  |
| `file_uri` | `Optional[str]` | `None` |  |
| `file_bytes` | `Optional[bytes]` | `None` |  |
| `file_media_type` | `Optional[str]` | `None` |  |
| `filename` | `Optional[str]` | `None` |  |
| `data` | `Optional[Dict[str, Any]]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `Optional[str]` | `None` |  |
| `file_uri` | `Optional[str]` | `None` |  |
| `file_bytes` | `Optional[bytes]` | `None` |  |
| `file_media_type` | `Optional[str]` | `None` |  |
| `filename` | `Optional[str]` | `None` |  |
| `data` | `Optional[Dict[str, Any]]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

### Method `Part.from_text`

`from_text(text: str) -> Part`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `Part`

### Method `Part.from_data`

`from_data(data: Dict[str, Any]) -> Part`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `Part`

### Method `Part.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `Part.from_dict`

`from_dict(data: Dict[str, Any]) -> Part`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `Part`

## Class `RegisteredAgent`

Definition about a Registered Agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `card` | `AgentCard` |  |  |
| `last_seen` | `datetime` | `datetime.utcnow()` |  |
| `healthy` | `bool` | `True` |  |
| `protocol_version` | `str` | `'0.3'` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `card` | `AgentCard` |  |  |
| `last_seen` | `datetime` | `field(default_factory=datetime.utcnow)` |  |
| `healthy` | `bool` | `True` |  |
| `protocol_version` | `str` | `'0.3'` |  |

## Class `Role`

Message role — v1.0.0 ProtoJSON values.

## Class `SecurityRequirement`

A security requirement: a map of scheme name -> required scopes.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `schemes` | `Dict[str, List[str]]` | `dict()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `schemes` | `Dict[str, List[str]]` | `field(default_factory=dict)` |  |

### Method `SecurityRequirement.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `SecurityRequirement.from_dict`

`from_dict(data: Dict[str, Any]) -> SecurityRequirement`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `SecurityRequirement`

## Class `SecurityScheme`

Base security scheme (v1.0 securitySchemes entry).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `str` |  |  |
| `description` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `str` |  |  |
| `description` | `Optional[str]` | `None` |  |

### Method `SecurityScheme.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `SecurityScheme.from_dict`

`from_dict(data: Dict[str, Any]) -> SecurityScheme`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `SecurityScheme`

## Class `SendMessageConfiguration`

Configuration accompanying a `SendMessage` request (v1.0).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `accepted_output_modes` | `Optional[List[str]]` | `None` |  |
| `task_push_notification_config` | `Optional[TaskPushNotificationConfig]` | `None` |  |
| `history_length` | `Optional[int]` | `None` |  |
| `return_immediately` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `accepted_output_modes` | `Optional[List[str]]` | `None` |  |
| `task_push_notification_config` | `Optional[TaskPushNotificationConfig]` | `None` |  |
| `history_length` | `Optional[int]` | `None` |  |
| `return_immediately` | `bool` | `False` |  |

### Method `SendMessageConfiguration.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `SendMessageConfiguration.from_dict`

`from_dict(data: Dict[str, Any]) -> SendMessageConfiguration`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `SendMessageConfiguration`

## Class `Task`

Unit of work with lifecycle.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `context_id` | `str` |  |  |
| `status` | `TaskStatus` |  |  |
| `artifacts` | `List[Artifact]` | `list()` |  |
| `history` | `List[Message]` | `list()` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `context_id` | `str` |  |  |
| `status` | `TaskStatus` |  |  |
| `artifacts` | `List[Artifact]` | `field(default_factory=list)` |  |
| `history` | `List[Message]` | `field(default_factory=list)` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

### Method `Task.create`

`create(context_id: Optional[str] = None) -> Task`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context_id` | `Optional[str]` | `None` |  |

Returns: `Task`

### Method `Task.working`

`working(message: Optional[str] = None) -> Task`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Optional[str]` | `None` |  |

Returns: `Task`

### Method `Task.complete`

`complete(response: Any) -> Task`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |

Returns: `Task`

### Method `Task.fail`

`fail(error: str) -> Task`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `error` | `str` |  |  |

Returns: `Task`

### Method `Task.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

## Class `TaskPushNotificationConfig`

Configuration for a task's push-notification webhook (v1.0).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `task_id` | `str` |  |  |
| `url` | `str` |  |  |
| `authentication` | `Optional[AuthenticationInfo]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `task_id` | `str` |  |  |
| `url` | `str` |  |  |
| `authentication` | `Optional[AuthenticationInfo]` | `None` |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |

### Method `TaskPushNotificationConfig.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

### Method `TaskPushNotificationConfig.from_dict`

`from_dict(data: Dict[str, Any]) -> TaskPushNotificationConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Dict[str, Any]` |  |  |

Returns: `TaskPushNotificationConfig`

## Class `TaskState`

Task lifecycle states — v1.0.0 ProtoJSON values.

The canonical member value is the v1.0 ``TASK_STATE_*`` string. The legacy
v0.3 lowercase values (``"submitted"`` …) are handled by
:func:`parse_task_state` on deserialization and :func:`serialize_task_state`
on serialization.

## Class `TaskStatus`

Current status of a task.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `TaskState` |  |  |
| `message` | `Optional[Message]` | `None` |  |
| `timestamp` | `Optional[str]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `TaskState` |  |  |
| `message` | `Optional[Message]` | `None` |  |
| `timestamp` | `Optional[str]` | `None` |  |

### Method `TaskStatus.to_dict`

`to_dict(version: str = '1.0') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'1.0'` |  |

Returns: `Dict[str, Any]`

## Function `a2ui_agent_extension`

Build the A2UI v1.0 ``AgentExtension`` declaration (spec §2/G5, FEAT-469).

`a2ui_agent_extension(catalog_ids: list[str]) -> AgentExtension`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `catalog_ids` | `list[str]` |  | The catalog ids this agent supports (passed straight to :func:`parrot.outputs.a2ui.catalog.export.agent_capabilities`). |

Returns: `AgentExtension` — class:`AgentExtension` whose ``params.a2uiAgentCapabilities`` is the agent's :func:`~parrot.outputs.a2ui.catalog.export.agent_capabilities` document.

## Function `parse_role`

Parse a Role from either the v0.3 or the v1.0 format.

`parse_role(value: Union[str, Role]) -> Role`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Union[str, Role]` |  |  |

Returns: `Role`

## Function `parse_task_state`

Parse a TaskState from either the v0.3 or the v1.0 format.

`parse_task_state(value: Union[str, TaskState]) -> TaskState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Union[str, TaskState]` |  |  |

Returns: `TaskState`

## Function `register_a2ui_extension`

Idempotently append the A2UI extension to ``capabilities.extensions`` (FEAT-469).

Appends, never replaces — other extensions may already be registered.
Safe to call more than once (e.g. a shared ``AgentCapabilities`` instance
reused across servers, or a re-``setup()``): a URI already present is
left untouched rather than duplicated.

`register_a2ui_extension(capabilities: AgentCapabilities, catalog_ids: list[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `capabilities` | `AgentCapabilities` |  | The ``AgentCapabilities`` to mutate in place. |
| `catalog_ids` | `list[str]` |  | The catalog ids this agent supports. |

## Function `serialize_role`

Serialize a Role to the wire value for the target protocol version.

`serialize_role(role: Role, version: str = '1.0') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `role` | `Role` |  |  |
| `version` | `str` | `'1.0'` |  |

Returns: `str`

## Function `serialize_task_state`

Serialize a TaskState to the wire value for the target protocol version.

`serialize_task_state(state: TaskState, version: str = '1.0') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `TaskState` |  |  |
| `version` | `str` | `'1.0'` |  |

Returns: `str`
