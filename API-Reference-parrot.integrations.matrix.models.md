# parrot.integrations.matrix.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-integrations/src/parrot/integrations/matrix/models.py)

Pydantic configuration models for Matrix Application Service.

## Class `MatrixAppServiceConfig`

Configuration for Matrix Application Service mode.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `as_token` | `str` |  |  |
| `hs_token` | `str` |  |  |
| `homeserver` | `str` | `'http://localhost:8008'` |  |
| `server_name` | `str` | `'parrot.local'` |  |
| `listen_host` | `str` | `'0.0.0.0'` |  |
| `listen_port` | `int` | `9090` |  |
| `bot_localpart` | `str` | `'parrot'` |  |
| `as_id` | `str` | `'ai-parrot'` |  |
| `namespace_regex` | `str` | `'parrot-.*'` |  |
| `agent_mxid_map` | `Dict[str, str]` |  |  |
| `auto_join_rooms` | `List[str]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `bot_mxid` | `str` | Full MXID of the AS bot user. |

### Method `MatrixAppServiceConfig.agent_mxid`

Full MXID for a named agent.

`agent_mxid(agent_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  |  |

Returns: `str`
