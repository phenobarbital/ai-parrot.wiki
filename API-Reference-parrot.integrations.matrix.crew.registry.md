# parrot.integrations.matrix.crew.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/registry.py)

Thread-safe in-memory agent registry for Matrix multi-agent crew.

Provides CRUD operations on ``MatrixAgentCard`` entries and resolution
by agent name or full MXID.

## Class `MatrixAgentCard`

Agent identity and runtime status for a Matrix crew.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | Internal agent name (key in the crew config). |
| `display_name` | `str` |  | Human-readable display name shown in Matrix. |
| `mxid` | `str` |  | Full ``@user:server`` Matrix ID. |
| `status` | `str` | `'offline'` | Current status — one of ``ready``, ``busy``, ``offline``. |
| `current_task` | `Optional[str]` | `None` | Short description of the current task (when busy). |
| `skills` | `List[str]` |  | Skill descriptions shown on the status board. |
| `joined_at` | `Optional[datetime]` | `None` | Timestamp when the agent joined the crew. |
| `last_seen` | `Optional[datetime]` | `None` | Timestamp of the last status update. |

### Method `MatrixAgentCard.to_status_line`

Render a status line for the pinned status board.

`to_status_line() -> str`

Returns: `str` — A formatted single-line status string, e.g.::

[ready] @analyst -- Financial Analyst | Skills: Stock analysis
[busy: analyzing AAPL] @researcher -- Research Assistant
[offline] @assistant -- General Assistant

## Class `MatrixCrewRegistry`

Thread-safe in-memory registry tracking agent status in a Matrix crew.

All mutating operations use an ``asyncio.Lock`` to ensure consistency
when called from concurrent coroutines.

Usage::

    registry = MatrixCrewRegistry()
    card = MatrixAgentCard(
        agent_name="analyst",
        display_name="Financial Analyst",
        mxid="@analyst:example.com",
    )
    await registry.register(card)
    await registry.update_status("analyst", "busy", "Analyzing AAPL")
    agent = await registry.get("analyst")

### Method `MatrixCrewRegistry.register`

Register an agent in the crew.

Sets ``joined_at``, ``last_seen`` to now, and ``status`` to ``"ready"``.

`register(card: MatrixAgentCard) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `MatrixAgentCard` |  | The ``MatrixAgentCard`` describing the agent to register. |

### Method `MatrixCrewRegistry.unregister`

Remove an agent from the registry.

`unregister(agent_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | The agent's name key in the registry. |

### Method `MatrixCrewRegistry.update_status`

Update an agent's status and optionally its current task.

Also updates the ``last_seen`` timestamp.

`update_status(agent_name: str, status: str, current_task: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | The agent's name key. |
| `status` | `str` |  | New status (``ready``, ``busy``, or ``offline``). |
| `current_task` | `Optional[str]` | `None` | Short description of the current task (when busy). |

### Method `MatrixCrewRegistry.get`

Get an agent card by agent name.

`get(agent_name: str) -> Optional[MatrixAgentCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_name` | `str` |  | The agent's name key. |

Returns: `Optional[MatrixAgentCard]` — The ``MatrixAgentCard`` if found, ``None`` otherwise.

### Method `MatrixCrewRegistry.get_by_mxid`

Find an agent card by its full MXID.

Iterates the registry — O(n), acceptable for small crews.

`get_by_mxid(mxid: str) -> Optional[MatrixAgentCard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mxid` | `str` |  | Full ``@user:server`` Matrix ID. |

Returns: `Optional[MatrixAgentCard]` — The matching ``MatrixAgentCard``, or ``None`` if not found.

### Method `MatrixCrewRegistry.all_agents`

Return all registered agents.

`all_agents() -> List[MatrixAgentCard]`

Returns: `List[MatrixAgentCard]` — List of all ``MatrixAgentCard`` instances in registration order.

### Method `MatrixCrewRegistry.set_bot_mxid`

Set the coordinator bot's MXID for human classification.

`set_bot_mxid(mxid: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mxid` | `str` |  | The coordinator bot's full MXID. |

### Method `MatrixCrewRegistry.set_human_patterns`

Set the bridge-puppet regex patterns used to *confirm* humans.

These patterns identify MXIDs known to be bridged human puppets
(e.g. Slack/Signal/Discord). They are informational — ``is_human``
already treats any MXID that isn't a registered agent or the bot
as human; matching one of these patterns simply confirms it.

`set_human_patterns(patterns: List[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `patterns` | `List[str]` |  | List of regex pattern strings. |

### Method `MatrixCrewRegistry.is_human`

Classify an MXID as human (not an agent, not the coordinator bot).

Any MXID matching a registered agent's ``mxid`` or the coordinator
bot's MXID is NOT human. Every other MXID — including bridged
puppets matching ``human_namespace_patterns`` and plain native
Matrix users — is human.

`is_human(mxid: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mxid` | `str` |  | Full ``@user:server`` Matrix ID to classify. |

Returns: `bool` — ``True`` if ``mxid`` is not a known agent or the bot.
