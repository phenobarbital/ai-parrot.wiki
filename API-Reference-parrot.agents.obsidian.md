# parrot.agents.obsidian

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/agents/obsidian.py)

Fireflies → Obsidian Sync Agent

Syncs meeting transcripts from Fireflies.ai into a local Obsidian vault
under the 'meetings' folder. Supports two operations:

1. sync_fireflies_transcripts() — Deterministic (no LLM): fetch + save
2. summarize_transcript() — LLM-powered: generate summary + follow-ups + insights

The sync operation is safe to schedule every 8 hours via /schedule.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](API-Reference-parrot.bots.agent).

## Alias `ConceptType`

Re-exported from [`parrot.knowledge.okf.ontology.ConceptType`](API-Reference-parrot.knowledge.okf.ontology).

## Alias `FIREFLIES_REGISTRY_DIR`

Re-exported from [`parrot.agents.conf.FIREFLIES_REGISTRY_DIR`](API-Reference-parrot.agents.conf).

## Alias `FIREFLIES_SYNC_OVERLAP_DAYS`

Re-exported from [`parrot.agents.conf.FIREFLIES_SYNC_OVERLAP_DAYS`](API-Reference-parrot.agents.conf).

## Class `FirefliesFilters`

Structured, validated filters over the ``fireflies_get_transcripts``
MCP tool.

Field names are snake_case; :func:`_filters_to_tool_args` maps them to
the tool's camelCase parameter names before the call. See
``sdd/specs/fireflies-mcp-improvements.spec.md`` §2 (Data Models).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `from_date` | `Optional[str]` | `None` | ISO-8601 date string (e.g. ``"2023-01-01"``) → tool's ``fromDate``. |
| `to_date` | `Optional[str]` | `None` | ISO-8601 date string → tool's ``toDate``. |
| `keyword` | `Optional[str]` | `None` | Keyword to search for in meeting content. |
| `scope` | `Literal['title', 'sentences', 'all']` | `'all'` | Keyword-search scope. |
| `organizers` | `List[EmailStr]` |  | Organizer email addresses to filter by. |
| `participants` | `List[EmailStr]` |  | Participant email addresses to filter by. |
| `mine` | `Optional[bool]` | `None` | Only include meetings owned by the authenticated user. |
| `channel_id` | `Optional[str]` | `None` | Raw Fireflies channel/folder ID → tool's ``channelId``. No name-to-ID resolution is performed (out of scope). |

## Class `FirefliesObsidianAgent`

Agent that syncs Fireflies.ai transcripts into Obsidian vault.

Features:
- Deterministic sync (no LLM required)
- Incremental updates (tracks synced transcripts)
- Optional LLM-powered summarization
- Scheduler-friendly (stateless, idempotent)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'FirefliesObsidianSync'` | Agent name |
| `vault_path` | `Optional[str \| Path]` | `None` | Path to Obsidian vault (e.g. ~/vaults/notes) |
| `fireflies_token` | `Optional[str]` | `None` | Fireflies.ai API token (if None, will prompt) |
| `meetings_folder` | `str` | `'meetings'` | Subfolder in vault to store meetings (default: 'meetings') |
| `default_filters` | `Optional[FirefliesFilters]` | `None` | Standing :class:`FirefliesFilters` scope applied to every :meth:`sync_fireflies_transcripts` call (e.g. for a scheduled daemon). Per-call ``filters`` override this field-by-field — see :func:`_merge_filters`. |
| `registry_dir` | `Optional[str \| Path]` | `None` | FEAT-472 directory whose ``wiki.db`` backs the id-keyed :class:`~parrot.agents.meeting_registry.MeetingRegistry`. Defaults to ``FIREFLIES_REGISTRY_DIR``. The registry is opened in :meth:`configure`, not here — construction may do file I/O and this constructor must stay synchronous and side-effect-light. |
| `**kwargs` |  | `{}` | Forwarded to Agent.__init__() |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `ANALYSIS_HEADING` | `str` |  |
| `FIREFLIES_SUMMARY_HEADING` | `str` |  |
| `registry` | `Optional[MeetingRegistry]` |  |

### Method `FirefliesObsidianAgent.configure`

Async setup: register Obsidian toolkit and Fireflies MCP tools.

The ObsidianToolkit is instantiated in ``__init__`` but must be
registered with the ``ToolManager`` so the LLM can discover and
invoke its tools.  Fireflies MCP is also initialized eagerly here
(instead of lazily in ``sync_fireflies_transcripts``) so the LLM
can answer free-text questions about meetings.

`configure(app=None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` |  | `None` |  |

### Method `FirefliesObsidianAgent.sync_fireflies_transcripts`

Fetch latest Fireflies transcripts and save to Obsidian.

**Deterministic**: No LLM involved, safe to schedule every 8 hours.

``limit`` is the **total** number of transcripts desired across all
pages, not a page size — the underlying ``fireflies_get_transcripts``
tool caps a single call at 50, so any ``limit > 50`` is satisfied by
multiple internal calls (``skip=0,50,100,…``) until either ``limit``
is reached or the API returns a short/exhausted page.

**No pagination ceiling is enforced.** A broad or unfiltered
``limit``/``filters`` combination against a large Fireflies account
can issue many sequential tool calls in one invocation — this is an
accepted, explicit design choice (see
``sdd/specs/fireflies-mcp-improvements.spec.md`` §7 Known Risks), not
a bug. Scope ``filters``/``limit`` accordingly for large accounts.

FEAT-472: when the :class:`~parrot.agents.meeting_registry.MeetingRegistry`
is available (``self.registry.available``), dedup is id-keyed —
see :meth:`_sync_via_registry` for the full decision table. When it
is unavailable, this falls back byte-identically to the original
title-based dedup (:meth:`_sync_via_titles`).

`sync_fireflies_transcripts(limit: int = 10, skip_existing: bool = True, filters: Optional[FirefliesFilters] = None, include_summary: bool = False, force_refetch: bool = False) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `10` | Max transcripts to fetch, total across all pages (default: 10) |
| `skip_existing` | `bool` | `True` | Skip transcripts already in vault (default: True). With the registry available and ``False``, a `classify()` "skip" result is no longer treated as final: the row is still touched via `record_synced` (refreshing its freshness window) even though nothing is rewritten on disk. |
| `filters` | `Optional[FirefliesFilters]` | `None` | Optional :class:`FirefliesFilters` to scope which meetings are fetched (date range, keyword/scope, organizer/participant emails, mine-only, channel). Merged with ``self.default_filters`` — per-call fields here win over the agent's default on the same field (see :func:`_merge_filters`). An explicit ``from_date`` here (or on ``default_filters``) always wins over the registry's own suggestion. |
| `include_summary` | `bool` | `False` | When ``True``, additionally fetch Fireflies' native per-meeting summary (``fireflies_get_summary``) and append it verbatim as a :attr:`FIREFLIES_SUMMARY_HEADING` section (no field-level parsing). Default ``False`` — zero extra API calls unless explicitly requested. A failed summary fetch soft-fails: the note is still created from the transcript alone and still counts under ``report["synced"]``; the failure is recorded in ``report["errors"]``. |
| `force_refetch` | `bool` | `False` | FEAT-472. When ``True``, bypasses `classify`'s cheap-skip path — every known id is re-fetched and re-fingerprinted regardless of how recently it was synced. Has no effect when the registry is unavailable. |

Returns: `Dict[str, Any]` — Dict with: - status: 'ok' | 'error' - synced: number of new transcripts saved - skipped: number of transcripts already in the vault - revised: FEAT-472 number of known ids updated in place - notes: list of note titles created/revised by this run (feed
these to :meth:`summarize_transcript`) - errors: list of error messages - repaired: FEAT-472 list of `RepairResult` dicts for renamed
notes moved back to their canonical path - duplicates: reserved (populated by the registry's own
`backfill_from_vault`/`merge_duplicates` in :meth:`configure`,
never by this method) - probable_duplicates: FEAT-472 list of
``{"id", "matches"}`` for transcripts whose fingerprint
matches a DIFFERENT known id - from_date: FEAT-472 the `fromDate` sent to the MCP when
derived from the registry (``None`` otherwise) - registry: FEAT-472 ``"ok"`` | ``"unavailable"`` - timestamp: ISO-8601 sync time

### Method `FirefliesObsidianAgent.summarize_transcript`

LLM-powered: Generate summary + follow-ups + insights for a meeting.

Reads the transcript from Obsidian and generates:
1. Executive summary (2-3 paragraphs)
2. Follow-up questions (max 5)
3. Key insights and action items

Appends results to the note's "Analysis" section.

`summarize_transcript(note_title: str, granularity: str = 'standard') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `note_title` | `str` |  | Title of meeting note (e.g. '2026-08-16-quarterly-planning') |
| `granularity` | `str` | `'standard'` | 'minimal' \| 'standard' \| 'detailed' (controls depth) |

Returns: `Dict[str, Any]` — Dict with: - status: 'ok' | 'error' - summary: The generated summary text - follow_ups: List of follow-up questions - insights: List of key insights - updated: Whether the note was updated

### Method `FirefliesObsidianAgent.summarize_pending_transcripts`

LLM-powered: summarize every meeting note that has no analysis yet.

Wraps :meth:`summarize_transcript` over a set of notes instead of a
single one, so a sync that brought in N meetings produces N summaries.

`summarize_pending_transcripts(note_titles: Optional[List[str]] = None, granularity: str = 'standard', limit: Optional[int] = None, force: bool = False) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `note_titles` | `Optional[List[str]]` | `None` | Explicit notes to consider (e.g. ``report['notes']`` from :meth:`sync_fireflies_transcripts`). When given, this bypasses the registry entirely (same ``_has_analysis``-gated behaviour as before FEAT-472), regardless of registry availability. When ``None`` and the registry is available, candidates come from :meth:`~parrot.agents.meeting_registry.MeetingRegistry.pending_analysis` (or, with ``force=True``, :meth:`~parrot.agents.meeting_registry.MeetingRegistry.all_records`) instead of a folder scan. |
| `granularity` | `str` | `'standard'` | 'minimal' \| 'standard' \| 'detailed'. |
| `limit` | `Optional[int]` | `None` | Max notes to analyze in this run (None = no limit). Useful to bound LLM cost when catching up on a backlog. |
| `force` | `bool` | `False` | Re-analyze notes that already carry an Analysis section. With the registry driving candidates (``note_titles=None`` and the registry available), ``force=True`` switches the candidate set from `pending_analysis()` to `all_records()` so every meeting is reachable, not just the ones already flagged as needing analysis. |

Returns: `Dict[str, Any]` — Dict with: - status: 'ok' | 'error' - analyzed: list of note titles that got a fresh analysis - skipped: list of note titles already analyzed - errors: list of ``{'note': title, 'error': msg}`` entries

## Alias `MeetingRegistry`

Re-exported from [`parrot.agents.meeting_registry.MeetingRegistry`](API-Reference-parrot.agents.meeting_registry).

## Alias `ObsidianToolkit`

Re-exported from [`parrot.tools.obsidian.ObsidianToolkit`](API-Reference-parrot.tools.obsidian).

## Alias `RelationType`

Re-exported from [`parrot.knowledge.okf.ontology.RelationType`](API-Reference-parrot.knowledge.okf.ontology).

## Attribute `logger`

## Alias `project_okf_block`

Re-exported from [`parrot.interfaces.obsidian.okf.project_okf_block`](API-Reference-parrot.interfaces.obsidian.okf).
