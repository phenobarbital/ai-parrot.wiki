# parrot.integrations.matrix.crew.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/config.py)

Configuration models for MatrixCrewTransport.

Pydantic v2 models for configuring a multi-agent crew
operating on a Matrix homeserver via the Application Service protocol.

## Class `ChannelConfig`

A declared agent channel materialised as a Matrix room.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Alias localpart (``#<name>:<server_name>``). |
| `visibility` | `Literal['public', 'private']` | `'public'` | ``public`` (anyone may join) or ``private`` (invite-only). |
| `agents` | `List[str]` |  | Member agent names (keys of ``MatrixCrewConfig.agents``). |
| `answer_policy` | `Literal['mention', 'swarm', 'silent']` | `'mention'` | How un-mentioned human text is handled — ``mention`` (ignore unless @mentioned), ``swarm`` (start a collaborative session), or ``silent`` (never respond). |
| `room_id` | `Optional[str]` | `None` | Pre-existing room id; a new room is created when ``None``. |
| `topic` | `Optional[str]` | `None` | Optional room topic set at creation time. |

## Class `CollaborativeConfig`

Configuration for collaborative multi-agent investigation sessions.

Controls how ``!investigate`` commands trigger collaborative sessions,
including round counts, timeouts, summarizer agent, and verbosity.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `command_prefix` | `str` | `'!investigate'` | Trigger command that initiates a collaborative session. |
| `max_rounds` | `int` | `1` | Number of cross-pollination rounds (1-10). |
| `agent_timeout` | `float` | `120.0` | Per-agent response timeout in seconds. |
| `session_timeout` | `float` | `600.0` | Maximum total session duration in seconds. |
| `summarizer_agent` | `Optional[str]` | `None` | Agent name for final synthesis (None = post raw results). |
| `session_verbosity` | `Literal['full', 'minimal', 'silent']` | `'full'` | 'full' posts all announcements, 'minimal' reduces them. |
| `include_chat_context` | `bool` | `True` | Pass recent chat history to the summarizer. |
| `max_concurrent_sessions` | `int` | `3` | Maximum number of concurrent sessions per room. |
| `cooldown_seconds` | `float` | `10.0` | Minimum gap between session triggers in a room. |

## Class `MatrixCrewAgentEntry`

Configuration for a single agent in the Matrix crew.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `chatbot_id` | `str` |  | BotManager lookup key. |
| `display_name` | `str` |  | Human-readable name shown in Matrix. |
| `mxid_localpart` | `str` |  | Localpart of the virtual MXID (e.g. "analyst"). |
| `avatar_url` | `Optional[str]` | `None` | Optional mxc:// URL for the agent's avatar. |
| `dedicated_room_id` | `Optional[str]` | `None` | Agent's own private room (optional). |
| `skills` | `List[str]` |  | Skill descriptions shown on the status board. |
| `tags` | `List[str]` |  | Routing tags for message routing. |
| `file_types` | `List[str]` |  | Accepted file MIME types. |

## Class `MatrixCrewConfig`

Root configuration for a Matrix multi-agent crew.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `homeserver_url` | `str` |  | Matrix homeserver URL. |
| `server_name` | `str` |  | Server domain name (e.g. "example.com"). |
| `as_token` | `str` |  | Application Service token. |
| `hs_token` | `str` |  | Homeserver token. |
| `bot_mxid` | `str` |  | Coordinator bot MXID. |
| `general_room_id` | `str` |  | Shared room for all agents. |
| `agents` | `Dict[str, MatrixCrewAgentEntry]` |  | Mapping of agent_name to MatrixCrewAgentEntry. |
| `appservice_port` | `int` | `8449` | AS HTTP listener port. |
| `pinned_registry` | `bool` | `True` | Whether to pin the status board in the general room. |
| `typing_indicator` | `bool` | `True` | Whether to show typing while processing. |
| `streaming` | `bool` | `True` | Whether to use edit-based streaming. |
| `unaddressed_agent` | `Optional[str]` | `None` | Default agent for unmentioned messages. |
| `max_message_length` | `int` | `4096` | Chunk responses beyond this length. |
| `collaborative` | `Optional[CollaborativeConfig]` | `None` | Optional collaborative session configuration. |
| `channels` | `List[ChannelConfig]` |  | Declared agent channels (public/private rooms with policy). |
| `tunnels` | `TunnelConfig` |  | Configuration for private agent-to-agent tunnels. |
| `space` | `SpaceConfig` |  | Optional Matrix Space grouping for channels and tunnels. |
| `human_namespace_patterns` | `List[str]` |  | Regex patterns identifying bridged human MXIDs (e.g. Slack/Signal/Discord puppets) so they are treated the same as native Matrix humans. |

### Method `MatrixCrewConfig.validate_channels`

Validate declared channels.

Ensures channel names are unique, every channel's ``agents`` entry
refers to a known agent (only enforced when ``agents`` is
non-empty, mirroring ``validate_summarizer_agent``), and any
channel using ``answer_policy="swarm"`` has ``collaborative``
configured.

`validate_channels() -> MatrixCrewConfig`

Returns: `MatrixCrewConfig` — Self after validation.

Raises:

- `ValueError` — On duplicate channel names, unknown member agents,
or a ``swarm`` channel without ``collaborative`` configured.

### Method `MatrixCrewConfig.channel`

Look up a declared channel by name.

`channel(name: str) -> Optional[ChannelConfig]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Channel name (alias localpart). |

Returns: `Optional[ChannelConfig]` — The matching ``ChannelConfig``, or ``None`` if not found.

### Method `MatrixCrewConfig.validate_summarizer_agent`

Ensure summarizer_agent references a known agent in the agents dict.

Validation is only enforced when ``agents`` is non-empty.  An empty
``agents`` dict is allowed (e.g. minimal / test configurations), so
referencing a ``summarizer_agent`` before agents are declared is valid.

`validate_summarizer_agent() -> MatrixCrewConfig`

Returns: `MatrixCrewConfig` — Self after validation.

Raises:

- `ValueError` — If ``collaborative.summarizer_agent`` is set, the
``agents`` dict is non-empty, and the summarizer name is not a
key in ``agents``.

### Method `MatrixCrewConfig.validate_unique_chatbot_ids`

Ensure no two agents share the same ``chatbot_id``.

FEAT-463 attaches a per-agent ``AgentSwarmToolkit`` to each
agent's bot (resolved via ``BotManager.get_bot(chatbot_id)``) at
``MatrixCrewTransport.start()``. If two agents shared a
``chatbot_id``, both would resolve to the same bot instance and
the second toolkit's same-named tools would be silently skipped
by ``ToolManager.register_tool()`` (a tool-name collision,
warn-and-skip since ``AgentSwarmToolkit`` sets no
``tool_prefix``) — leaving that bot's ``ask_agent`` /
``post_to_channel`` tool calls permanently bound to the *other*
agent's identity.

`validate_unique_chatbot_ids() -> MatrixCrewConfig`

Returns: `MatrixCrewConfig` — Self after validation.

Raises:

- `ValueError` — If two or more agents declare the same ``chatbot_id``.

### Method `MatrixCrewConfig.from_yaml`

Load configuration from a YAML file with ``${ENV_VAR}`` substitution.

`from_yaml(path: str) -> MatrixCrewConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path to the YAML configuration file. |

Returns: `MatrixCrewConfig` — A validated MatrixCrewConfig instance.

Raises:

- `FileNotFoundError` — If the YAML file does not exist.
- `yaml.YAMLError` — If the YAML is malformed.
- `ValidationError` — If the data fails Pydantic validation.
- `ValueError` — If the YAML file is empty.

## Class `SpaceConfig`

Optional Matrix Space grouping for channels and tunnels.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `False` | Whether a Space is created and children are linked. |
| `name` | `str` | `'Parrot Swarm'` | Space room name. |
| `room_id` | `Optional[str]` | `None` | Pre-existing Space room id; created when ``None``. |

## Class `TunnelConfig`

Configuration for private agent-to-agent tunnels.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` | Whether tunnels may be created. |
| `ttl_minutes` | `int` | `120` | Idle timeout before a tunnel is tombstoned (0 = forever). |
| `max_hops` | `int` | `3` | Maximum number of relayed hops before a task is rejected. |
| `default_timeout` | `float` | `60.0` | Default ``ask`` timeout in seconds. |
| `echo_summary_to_channel` | `bool` | `True` | Whether to post a one-line echo of a cross-pollination question in the originating channel. |

## Attribute `logger`
