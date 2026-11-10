# parrot.bots.fireflies_insights

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/bots/fireflies_insights.py)

FirefliesInsightsAgent — Fireflies meetings to wiki inbox, insights, Telegram and Jira (FEAT-715).

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Class `ActionItem`

One actionable commitment extracted from a meeting.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  |  |
| `owner` | `str \| None` | `None` |  |
| `due_date` | `str \| None` | `None` |  |
| `evidence` | `str` |  |  |

## Alias `Agent`

Re-exported from [`parrot.bots.agent.Agent`](API-Reference-parrot.bots.agent).

## Attribute `ChatId`

## Alias `FIREFLIES_REGISTRY_DIR`

Re-exported from [`parrot.agents.conf.FIREFLIES_REGISTRY_DIR`](API-Reference-parrot.agents.conf).

## Alias `FIREFLIES_SYNC_OVERLAP_DAYS`

Re-exported from [`parrot.agents.conf.FIREFLIES_SYNC_OVERLAP_DAYS`](API-Reference-parrot.agents.conf).

## Class `FirefliesInsightsAgent`

Fireflies meetings → wiki inbox + insights → Telegram → Jira (FEAT-715).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'FirefliesInsights'` |  |
| `fireflies_token` | `str \| None` | `None` |  |
| `wiki_root` | `str \| Path \| None` | `None` |  |
| `public_channel_id` | `ChatId \| None` | `None` |  |
| `jira_templates_dir` | `str \| Path \| None` | `None` |  |
| `jira_project` | `str \| None` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `enable_skill_registry` | `bool` |  |
| `skill_paths` | `list[Path]` |  |
| `inbox_dir` | `Path \| None` |  |
| `working_memory` | `WorkingMemoryToolkit \| None` |  |
| `jira_toolkit` | `JiraToolkit \| None` |  |

### Method `FirefliesInsightsAgent.configure`

Resolve the inbox dir and load file-only skills (S6).

`configure(app=None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` |  | `None` |  |

### Method `FirefliesInsightsAgent.post_configure`

Wire WorkingMemoryToolkit and JiraToolkit once self.app exists.

Re-entrant: adopts the registered toolkits instead of constructing new ones, so
``self.working_memory`` is always the instance the manager serves (FEAT-721).

`post_configure() -> None`

### Method `FirefliesInsightsAgent.sync_meetings`

Fetch, gate on MeetingRegistry, and atomically drop meetings without raising.

`sync_meetings(limit: int = 10) -> InsightRunReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `10` |  |

Returns: `InsightRunReport`

### Method `FirefliesInsightsAgent.generate_insights`

Generate validated insights while isolating per-meeting working memory.

`generate_insights(transcript: str, summary: str, meta: dict[str, Any]) -> MeetingInsights`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `transcript` | `str` |  |  |
| `summary` | `str` |  |  |
| `meta` | `dict[str, Any]` |  |  |

Returns: `MeetingInsights`

### Method `FirefliesInsightsAgent.set_wrapper`

Attach the Telegram wrapper for proactive delivery.

`set_wrapper(wrapper: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `wrapper` | `Any` |  |  |

### Method `FirefliesInsightsAgent.notify_insights`

Send insights to the public channel without propagating send failures.

`notify_insights(insights: MeetingInsights) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `insights` | `MeetingInsights` |  |  |

Returns: `dict[str, Any]`

### Method `FirefliesInsightsAgent.cmd_create_ticket`

Create one Jira ticket only after an authorized human confirmation.

`cmd_create_ticket(text: str = '') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` | `''` |  |

Returns: `str`

### Method `FirefliesInsightsAgent.cmd_sync`

Run an on-demand sync; a numeric argument overrides the default limit.

`cmd_sync(text: str = '') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` | `''` |  |

Returns: `str`

## Class `FirefliesMeeting`

One meeting's raw inputs, carried by both the ingestion and the insight paths.

``sync_fireflies_transcripts`` returns a report dict rather than these fields,
so the agent owns its own fetch and builds this model from it.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fireflies_id` | `str` |  |  |
| `title` | `str` |  |  |
| `meeting_date` | `str` |  |  |
| `transcript` | `str` |  |  |
| `summary` | `str` | `''` |  |
| `participants` | `list[str]` |  |  |
| `duration_minutes` | `float` | `0.0` |  |
| `fingerprint` | `str` |  |  |
| `summary_fingerprint` | `str \| None` | `None` |  |
| `metadata` | `dict[str, Any]` |  |  |

## Alias `FirefliesObsidianAgent`

Re-exported from [`parrot.agents.obsidian.FirefliesObsidianAgent`](API-Reference-parrot.agents.obsidian).

## Class `InsightRunReport`

Outcome of one agent run; never raised into a scheduler.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fetched` | `int` | `0` |  |
| `skipped` | `int` | `0` |  |
| `dropped_to_inbox` | `int` | `0` |  |
| `insights_sent` | `int` | `0` |  |
| `errors` | `list[str]` |  |  |

## Alias `InvokeResult`

Re-exported from [`parrot.models.responses.InvokeResult`](API-Reference-parrot.models.responses).

## Class `MeetingInsights`

Structured insight set for one meeting; the LLM ``output_type``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `meeting_id` | `str` |  |  |
| `meeting_title` | `str` |  |  |
| `meeting_date` | `str` |  |  |
| `decisions` | `list[str]` |  |  |
| `risks` | `list[str]` |  |  |
| `action_items` | `list[ActionItem]` |  |  |

## Alias `MeetingRegistry`

Re-exported from [`parrot.agents.meeting_registry.MeetingRegistry`](API-Reference-parrot.agents.meeting_registry).

## Class `PendingApproval`

One outstanding Telegram confirmation for turning an action item into a ticket.

``telegram_command`` only attaches slash-command metadata and carries no
approval state, so this feature owns the protocol explicitly.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `insight_id` | `str` |  |  |
| `fireflies_id` | `str` |  |  |
| `action_index` | `int` |  |  |
| `chat_id` | `str` |  |  |
| `expires_at` | `str` |  |  |
| `created_ticket` | `str \| None` | `None` |  |

## Alias `SkillRegistryMixin`

Re-exported from [`parrot.skills.mixin.SkillRegistryMixin`](API-Reference-parrot.skills.mixin).

## Alias `SourceCollectionManager`

Re-exported from [`parrot.knowledge.wiki.sources.SourceCollectionManager`](API-Reference-parrot.knowledge.wiki.sources).

## Alias `WorkingMemoryToolkit`

Re-exported from [`parrot.tools.working_memory.WorkingMemoryToolkit`](API-Reference-parrot.tools.working_memory).

## Alias `find_project_root`

Re-exported from [`parrot.knowledge.wiki.project.find_project_root`](API-Reference-parrot.knowledge.wiki.project).

## Alias `fingerprint`

Re-exported from [`parrot.agents.meeting_registry.fingerprint`](API-Reference-parrot.agents.meeting_registry).

## Alias `get_current_telegram_chat_id`

Re-exported from [`parrot.integrations.telegram.context.get_current_telegram_chat_id`](API-Reference-parrot.integrations.telegram.context).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Alias `register_agent`

Re-exported from [`parrot.registry.register_agent`](API-Reference-parrot.registry).

## Alias `telegram_command`

Re-exported from [`parrot.integrations.telegram.telegram_command`](API-Reference-parrot.integrations.telegram).
