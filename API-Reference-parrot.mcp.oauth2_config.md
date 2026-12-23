# parrot.mcp.oauth2_config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/mcp/oauth2_config.py)

MCP OAuth2 configuration models and presets registry.

Provides ``MCPOAuth2Config`` (per-server OAuth2 settings) and
``MCPOAuth2Preset`` (pre-built provider templates). Presets follow the
same in-code registry pattern as ``MCPServerDescriptor``.

## Class `MCPOAuth2Config`

OAuth2 configuration for a single MCP server connection.

All fields are optional to support RFC 7591 dynamic client registration:
when ``client_id`` is ``None`` the MCP SDK's ``OAuthContext`` handles
dynamic registration automatically.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `client_id` | `Optional[str]` | `None` | OAuth2 client ID.  ``None`` signals RFC 7591 dynamic registration. |
| `client_secret` | `Optional[str]` | `None` | OAuth2 client secret (optional; not used for public clients or PKCE-only flows). |
| `auth_url` | `Optional[str]` | `None` | Authorization endpoint URL. |
| `token_url` | `Optional[str]` | `None` | Token endpoint URL. |
| `scopes` | `List[str]` |  | Requested OAuth2 scopes. |
| `grant_type` | `MCPOAuth2GrantType` | `MCPOAuth2GrantType.AUTHORIZATION_CODE` | OAuth2 grant type (default: authorization_code). |
| `redirect_path` | `str` | `'/api/auth/oauth2/mcp/callback'` | Path for the OAuth2 callback route. |
| `redirect_base_url` | `str` | `''` | Base URL (scheme + host + port) for the OAuth2 redirect URI, e.g. 'https://myapp.example.com'. When empty, the NAVIGATOR_BASE_URL environment variable is used, falling back to 'http://127.0.0.1:8000'. Set this explicitly in non-local deployments. |
| `extra_token_params` | `Optional[Dict[str, str]]` | `None` | Additional parameters to include in token requests. |

## Class `MCPOAuth2GrantType`

OAuth2 grant types supported for MCP server authentication.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `AUTHORIZATION_CODE` |  | Standard browser-based OAuth2 flow with PKCE. |
| `CLIENT_CREDENTIALS` |  | Machine-to-machine flow without user interaction. |

## Class `MCPOAuth2Preset`

Pre-built OAuth2 configuration template for a known MCP provider.

Presets supply default values for ``MCPOAuth2Config`` fields.  Callers
typically look up a preset by name, then override individual fields with
user-supplied values (e.g. ``client_id``).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registry slug (e.g. ``"netsuite"``). |
| `display_name` | `str` |  | Human-readable name (e.g. ``"NetSuite"``). |
| `auth_url` | `str` |  | Default authorization endpoint URL (may contain template vars). |
| `token_url` | `str` |  | Default token endpoint URL (may contain template vars). |
| `scopes` | `List[str]` |  | Default scopes for this provider. |
| `grant_type` | `MCPOAuth2GrantType` | `MCPOAuth2GrantType.AUTHORIZATION_CODE` | Default grant type. |
| `url_template` | `Optional[str]` | `None` | Template for the MCP server URL (``{account_id}`` etc.). |
| `required_params` | `List[str]` |  | Parameters the caller MUST supply. |

## Function `get_mcp_oauth2_preset`

Look up an MCP OAuth2 preset by its registry slug.

`get_mcp_oauth2_preset(name: str) -> MCPOAuth2Preset | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Registry slug of the preset (e.g. ``"netsuite"``). |

Returns: `MCPOAuth2Preset | None` — class:`MCPOAuth2Preset` if found, ``None`` otherwise.

## Function `list_mcp_oauth2_presets`

Return all registered MCP OAuth2 presets.

`list_mcp_oauth2_presets() -> list[MCPOAuth2Preset]`

Returns: `list[MCPOAuth2Preset]` — List of all :class:`MCPOAuth2Preset` instances.
