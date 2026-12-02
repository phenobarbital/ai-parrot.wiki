# parrot.integrations.a2a.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/a2a/models.py)

Data models for exposing AI-Parrot agents as A2A (Agent-to-Agent) services.

## Class `A2AAgentConfig`

Configuration for a single agent exposed via the A2A protocol.

Models a ``kind: a2a`` entry in ``integrations_bots.yaml``. Wraps a
registered agent with ``A2AServer``, optionally protected by
``A2ASecurityMiddleware`` (JWT, API key, mTLS, HMAC, or Basic auth), and
optionally wired to a ``CredentialBroker`` built from the inline
``credentials`` list.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `chatbot_id` | `str` |  |  |
| `kind` | `str` | `'a2a'` |  |
| `url` | `Optional[str]` | `None` |  |
| `base_path` | `str` | `'/a2a'` |  |
| `port` | `Optional[int]` | `None` |  |
| `tags` | `List[str]` | `list()` |  |
| `welcome_message` | `Optional[str]` | `None` |  |
| `system_prompt_override` | `Optional[str]` | `None` |  |
| `output_mode` | `str` | `'text'` |  |
| `jwt_secret` | `Optional[str]` | `None` |  |
| `api_key` | `Optional[str]` | `None` |  |
| `api_key_header` | `str` | `'X-API-Key'` |  |
| `mtls_ca_cert` | `Optional[str]` | `None` |  |
| `hmac_secret` | `Optional[str]` | `None` |  |
| `basic_credentials` | `Optional[Dict[str, str]]` | `None` |  |
| `security_policy` | `Optional[Dict[str, Any]]` | `None` |  |
| `enable_credential_broker` | `bool` | `False` |  |
| `credentials` | `List[Dict[str, Any]]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Agent name (used as key in YAML and for env var fallback prefix). |
| `chatbot_id` | `str` |  | ID/name of the bot in BotManager (used with get_bot()). |
| `kind` | `str` | `'a2a'` | Integration type discriminator — always ``"a2a"``. |
| `url` | `Optional[str]` | `None` | Public base URL for this A2A agent (used in the AgentCard). |
| `base_path` | `str` | `'/a2a'` | Base path for the A2A routes (default ``"/a2a"``). |
| `port` | `Optional[int]` | `None` | Dedicated TCP port for this agent. When ``None`` the agent's routes are mounted on the shared aiohttp app. |
| `tags` | `List[str]` | `field(default_factory=list)` | Tags describing the agent, surfaced in the AgentCard. |
| `welcome_message` | `Optional[str]` | `None` | Message sent when a new conversation starts. |
| `system_prompt_override` | `Optional[str]` | `None` | Override the agent's default system prompt. |
| `output_mode` | `str` | `'text'` | Output mode requested from the agent on every A2A turn (default ``"text"`` — markdown-free plain text, since A2A consumers such as Microsoft Copilot render TextParts literally). Set to ``"default"`` to keep the agent's native (markdown) output. |
| `jwt_secret` | `Optional[str]` | `None` | Shared secret for JWT auth on inbound A2A requests. |
| `api_key` | `Optional[str]` | `None` | Shared secret for API-Key auth on inbound A2A requests. |
| `api_key_header` | `str` | `'X-API-Key'` | Header name that carries ``api_key`` (default ``"X-API-Key"``). |
| `mtls_ca_cert` | `Optional[str]` | `None` | Path to the CA cert used to validate client certs for mTLS auth. |
| `hmac_secret` | `Optional[str]` | `None` | Shared secret for HMAC-signed request auth. |
| `basic_credentials` | `Optional[Dict[str, str]]` | `None` | Mapping of username to password for Basic auth. |
| `security_policy` | `Optional[Dict[str, Any]]` | `None` | Raw ``SecurityPolicy`` fields (require_auth, allowed_schemes, allowed_agents, etc.), forwarded as-is. |
| `enable_credential_broker` | `bool` | `False` | If True, build a ``CredentialBroker`` from ``credentials`` and pass it to ``A2AServer``. |
| `credentials` | `List[Dict[str, Any]]` | `field(default_factory=list)` | Inline list of provider credential dicts (raw, parsed into ``ProviderCredentialConfig`` at startup time). |

### Method `A2AAgentConfig.from_dict`

Create config from dictionary (YAML parsed data).

`from_dict(name: str, data: Dict[str, Any]) -> A2AAgentConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Agent name used as YAML key and env var prefix. |
| `data` | `Dict[str, Any]` |  | Parsed YAML dictionary for this agent. |

Returns: `A2AAgentConfig` — Fully initialised ``A2AAgentConfig`` instance.
