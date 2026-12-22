# parrot.bots.abstract

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/abstract.py)

Abstract Bot interface.

## Alias `AIMessage`

Re-exported from [`parrot.models.AIMessage`](API-Reference-parrot.models).

## Class `AbstractBot`

AbstractBot.

This class is an abstract representation a base abstraction for all Chatbots.
Inherits from ToolInterface for tool management and VectorInterface for vector store operations.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'Nav'` | Name of the bot. |
| `system_prompt` | `str` | `None` | Custom system prompt for the bot. |
| `llm` | `Union[str, Type[AbstractClient], AbstractClient, Callable, str]` | `None` | LLM configuration. |
| `instructions` | `str` | `None` | Additional instructions to append to the system prompt. |
| `tools` | `List[Union[str, AbstractTool, ToolDefinition]]` | `None` | List of tools to initialize. |
| `tool_threshold` | `float` | `0.7` | Confidence threshold for tool usage. |
| `use_kb` | `bool` | `False` | Whether to use knowledge bases. |
| `userdata` | `'UserdataConfig \| dict \| bool \| None'` | `None` |  |
| `local_kb` | `bool` | `False` |  |
| `debug` | `bool` | `False` | Enable debug mode. |
| `strict_mode` | `bool` | `True` | Enable strict security mode. |
| `block_on_threat` | `bool` | `False` | Block responses on detected threats. |
| `injection_detection` | `bool` | `True` | Run the prompt-injection detector on user input. Default True. Set False on bots whose inputs are short imperative commands the detector tends to misclassify. |
| `injection_probability_threshold` | `float` | `0.98` | Minimum pytector probability (0.0-1.0) required to treat input as an injection. Default 0.98. Raise to reduce false positives. |
| `output_mode` | `OutputMode` | `OutputMode.DEFAULT` | Default output mode for the bot. |
| `include_search_tool` | `bool` | `False` | Whether to include the 'search_tools' meta-tool. Set to False for agents that rely on RAG context. Default is True. |
| `warmup_on_configure` | `bool` | `False` |  |
| `prompt_builder` | `PromptBuilder` | `None` | Explicit composable prompt builder. Takes precedence over prompt_preset when provided. |
| `prompt_preset` | `str` | `None` | Name of a prompt preset to use for composable prompt layers. When set, uses PromptBuilder instead of legacy system_prompt_template. Default is None (legacy behavior). |
| `event_bus` | `Optional[Any]` | `None` | Optional ``EventBus`` instance for dual-emit lifecycle subscribers.  When ``None`` (default), the per-bot registry forwards to the global registry only. |
| `guardrails` | `Optional[List[Union[str, Dict[str, Any], Guardrail]]]` | `None` | Unified guardrails infrastructure (FEAT-396) — names, ``{"name": ..., **policy}`` dicts, or ``Guardrail`` instances to register in addition to whatever the legacy security flags above map to (``injection_detection``/``strict_mode``/``block_on_threat``/ ``injection_probability_threshold`` -> ``"prompt_injection"``; ``enable_redaction`` -> ``"secrets"``). Default ``None``. |
| `**kwargs` |  | `{}` | Additional keyword arguments for configuration. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `scoped_instances` | `bool` | False keeps this agent a single shared instance on AgentTalk (requests are serialized). |
| `expose_caller_identity` | `bool` | True puts the host-authenticated caller (id, login, tenant, roles) in ``<user_session>`` on every turn. |
| `finish_turn_on_disconnect` | `bool` | True keeps reading the agent's stream after the AgentTalk client disconnects, writing nothing more (FEAT-973). |
| `collect_turn_performance` | `bool` | True emits one sanitized performance summary per turn: log, ``on_turn_performance`` and TurnPerformanceEvent (FEAT-1037). |
| `policy_rules` | `list` |  |
| `llm_client` | `str` |  |
| `default_model` | `str` |  |
| `temperature` | `float` |  |
| `resilience` | `Optional[ResiliencePolicy]` | Timeout, retry and fallback of the bot's LLM calls (FEAT-968). None = today's behaviour. |
| `chatbot_id` | `uuid.UUID` |  |
| `name` | `str` |  |
| `agent_id` | `str` |  |
| `enable_redaction` | `bool` |  |
| `tool_manager` | `ToolManager` |  |
| `enable_tools` | `bool` |  |
| `tool_efficiency` | `bool` |  |
| `tool_efficiency_mode` | `str` |  |
| `max_tool_rounds` | `Optional[int]` |  |
| `prefer_specialized_tools` | `bool` |  |
| `app` | `Optional[web.Application]` |  |
| `return_sources` | `bool` |  |
| `description` | `str` |  |
| `language` | `Optional[str]` |  |
| `pre_instructions` | `list` |  |
| `allow_custom_llm` | `bool` |  |
| `operation_mode` | `str` |  |
| `suggest_followups` | `bool` |  |
| `enable_suggestions` | `bool` |  |
| `suggestion_timeout_s` | `float` |  |
| `max_suggestions` | `int` |  |
| `suggestion_model` | `Optional[str]` |  |
| `kb_store` | `Any` |  |
| `knowledge_bases` | `List[AbstractKnowledgeBase]` |  |
| `use_kb` | `bool` |  |
| `userdata_config` | `UserdataConfig` |  |
| `kb_selector` | `Optional[KBSelector]` |  |
| `use_kb_selector` | `bool` |  |
| `warmup_on_configure` | `bool` |  |
| `chunk_size` | `int` |  |
| `dimension` | `int` |  |
| `store` | `Callable` |  |
| `stores` | `List[AbstractStore]` |  |
| `conversation_memory` | `Optional[ConversationMemory]` |  |
| `memory_type` | `str` |  |
| `memory_config` | `dict` |  |
| `turn_publisher` | `Optional[TurnPublisher]` |  |
| `hydration_source` | `Optional[HydrationSource]` |  |
| `sequence_allocator` | `Optional[SequenceAllocator]` | All three default to None and are also accepted as constructor kwargs (FEAT-886). |
| `durable_floor_timeout_s` | `float` | Seconds a save waits for the durable sequence floor before using the local allocator (0 = unbounded). |
| `max_context_turns` | `Optional[int]` |  |
| `context_search_limit` | `int` |  |
| `context_score_threshold` | `float` |  |
| `reranker` | `Optional[AbstractReranker]` |  |
| `rerank_oversample_factor` | `int` |  |
| `expand_to_parent` | `bool` |  |
| `debug_retrieval` | `bool` |  |
| `memory` | `Callable` |  |
| `enable_groundedness` | `bool` |  |
| `groundedness_policy` | `Optional[Any]` |  |
| `prompt_pipeline` | `Optional['PromptPipeline']` |  |
| `status` | `AgentStatus` | Get the current status of the agent. |
| `system_prompt` | `str` | Get Current System Prompt Template. |
| `agents_dir` | `Path` | Root directory holding all agent folders (``self._agents_dir`` or ``parrot.conf.AGENTS_DIR``). |
| `assets_dir` | `Path` | Per-agent directory encapsulating identity, skills, kb, ontology, and other assets.  Returns an explicit ``_assets_dir`` / ``assets_dir`` override when configured, otherwise ``self.agents_dir / <agent_id>``. |
| `skills_dir` | `Path` | Per-agent skills directory (explicit override or ``self.assets_dir / "skills"``). |
| `llm` |  |  |
| `prompt_builder` | `Optional[PromptBuilder]` | Get the composable prompt builder, if set. |
| `is_configured` | `bool` | Return whether the bot has completed its configuration. |
| `configure_count` | `int` | How many times :meth:`configure` has been entered on this instance. |
| `configure_skipped` | `bool` | Whether the most recent :meth:`configure` entry was an idempotent no-op.  ``False`` before the first ``configure()`` and after any entry that ran the pipeline — including a genuine reconfiguration (an app arriving where none was bound) and :meth:`reconfigure`.  Overrides that do their own work AFTER ``await super().configure(app)`` read this and return early when it is ``True``. Do NOT use ``configure_count > 1`` for that: it is ``2`` on the CLI-then-server path, where the pipeline genuinely DID run. |
| `context_budget` | `Optional[ContextBudget]` | The bot's per-turn compaction budget, or ``None`` when compaction is disabled.  Resolution (FEAT-525, spec G3/C3):  - ``context_budget=False`` (constructor kwarg) or the   ``PARROT_COMPACTION_DISABLED=1`` environment kill switch ⇒   ``None`` — every render/save goes through FEAT-524's plain path,   byte for byte. - An explicit :class:`ContextBudget` instance ⇒ used as given,   except its ``max_turns`` is overridden by ``self.max_context_turns``   when that is set. - ``None``/``True`` (the default) ⇒ auto-built from   :func:`~parrot.memory.compaction.budget.build_default_budget`   using ``self._llm_model``, with ``max_turns=self.max_context_turns``.   When the model is unknown (falls back to the 32k window), this   is logged once per bot at INFO — not once per call. |
| `memory_key_id` | `str` | Stable per-agent segment of the conversation storage key (FEAT-524).  Every conversation history is keyed by ``(chatbot, user, session)``, and the same value is stamped onto ``ConversationTurn.chatbot_id`` so attribution and storage location always agree.  The value is the explicit ``chatbot_id`` when one was supplied (as a constructor kwarg, or loaded from the database by ``Chatbot``), and ``self.name`` otherwise. It is deliberately **not** the auto-generated ``self.chatbot_id``: that default is a fresh ``uuid4().hex`` per process, so keying by it would silently start a new history on every restart for any bot that never declared an id — scripts, tools, tests and most ad-hoc ``BaseBot`` instances.  Consequence accepted for v1 (spec §7): two *different* bots created without a ``chatbot_id`` but with the same ``name`` share a history. That is strictly better than today, where they share the completely un-segmented key. |
| `TASK_RECALL_FRAMING` | `str` |  |
| `task_memory` | `Optional[Any]` |  |

### Method `AbstractBot.add_event_listener`

Add a listener for an event.

.. deprecated::
    ``add_event_listener`` is deprecated.  Use
    ``self.events.subscribe(EventClass, callback)`` from
    ``parrot.core.events.lifecycle`` instead.

`add_event_listener(event_name: str, callback: Callable) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event_name` | `str` |  |  |
| `callback` | `Callable` |  |  |

### Method `AbstractBot.set_program`

Set the program slug for the bot.

`set_program(program_slug: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `program_slug` | `str` |  |  |

### Method `AbstractBot.get_vector_store`

`get_vector_store()`

### Method `AbstractBot.define_store_config`

Override this method to declaratively configure the vector store.

Similar to agent_tools(), this is called during configure() lifecycle.

`define_store_config() -> Optional[StoreConfig]`

Returns: `Optional[StoreConfig]` — StoreConfig or None if no store needed.

### Method `AbstractBot.register_kb`

Register a new knowledge base.

`register_kb(kb: AbstractKnowledgeBase)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kb` | `AbstractKnowledgeBase` |  |  |

### Method `AbstractBot.get_policy_rules`

Return policy rules for this bot.

Override in subclasses to provide dynamic rules computed at
instantiation time. The default implementation returns the class
attribute ``policy_rules``.

Example::

    class FinanceBot(AbstractBot):
        def get_policy_rules(self) -> list:
            return [
                {"action": "agent:chat", "effect": "allow",
                 "groups": [self.allowed_group]},
            ]

`get_policy_rules() -> list`

Returns: `list` — A list of dicts matching the ``PolicyRuleConfig`` schema.
Each dict should have at minimum an ``"action"`` key.
Returns the class-level ``policy_rules`` list by default.

### Method `AbstractBot.get_supported_models`

`get_supported_models() -> List[str]`

Returns: `List[str]`

### Method `AbstractBot.get_client`

Return the LLM client to use for the next call.

Default: the configured primary client (``self._llm``). This is the
cooperative-MRO terminal for client-selection mixins (e.g.
``ModelSwitchingMixin``), which may override it to pick between
multiple configured clients.

`get_client() -> AbstractClient`

Returns: `AbstractClient` — class:`AbstractClient` the caller should enter and invoke.

### Method `AbstractBot.execute_llm_call`

Execute a single LLM call through an overridable hook.

Without a ``resilience`` policy this delegates straight to the client — behavior is
identical to the previous inline ``await client.ask(**llm_kwargs)``.
With one (FEAT-968) the call runs under ``resilience.timeout`` and, when a secondary
client is configured, fails over to it once (``ask`` only). ``BudgetError`` and
``asyncio.CancelledError`` never switch; a deadline raises ``TimeoutError``.
Mixins (e.g. ``ModelSwitchingMixin``) override this to add contrastive
dual-model calls, chaining ``super().execute_llm_call(...)`` for the primary call.

`execute_llm_call(client: AbstractClient, method: str = 'ask', **llm_kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `AbstractClient` |  | The already-entered LLM client (inside ``async with``). |
| `method` | `str` | `'ask'` | Client coroutine to invoke (currently always ``"ask"``). |
| `**llm_kwargs` | `Any` | `{}` | Keyword arguments forwarded to the client method. |

Returns: `Any` — class:`~parrot.models.responses.AIMessage` from the client.

### Method `AbstractBot.execute_llm_stream`

Yield the chunks of ``client.ask_stream(**llm_kwargs)``.

No policy: plain passthrough. With a policy: the first chunk is awaited under ``policy.timeout``
(when set). If that raises before anything was yielded, ``_fallback_client()`` is not None and
``should_switch_on(error)``: the primary stream is closed and the secondary's stream is yielded instead
(first chunk under the deadline again; its failure raises the PRIMARY error). After the first chunk:
passthrough, no deadline, no retry.

`execute_llm_stream(client: AbstractClient, **llm_kwargs: Any) -> AsyncIterator[Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `AbstractClient` |  |  |
| `**llm_kwargs` | `Any` | `{}` |  |

Returns: `AsyncIterator[Any]`

### Method `AbstractBot.tool_clients`

``super().tool_clients()`` plus the bot-level secondary client once configured.

`tool_clients() -> List[AbstractClient]`

Returns: `List[AbstractClient]`

### Method `AbstractBot.should_switch_on`

True for any exception except ``asyncio.CancelledError`` and ``BudgetError``; ``TimeoutError`` switches.

A ``PublicAgentError`` (direct or wrapped) never switches (FEAT-973).

`should_switch_on(error: Exception) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `error` | `Exception` |  |  |

Returns: `bool`

### Method `AbstractBot.on_turn_performance`

Receive one sanitized terminal value. Log locally by default. Contain callback failures without replay.

`on_turn_performance(performance: TurnPerformanceMetrics) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `performance` | `TurnPerformanceMetrics` |  |  |

### Method `AbstractBot.configure_conversation_memory`

Configure the unified conversation memory system.

`configure_conversation_memory() -> None`

### Method `AbstractBot.tool_result_covers_request`

Return ``False`` unless trusted, local validation confirms every requested deliverable.

Synchronous and side-effect free; receives every ``(tool, result)`` of the round. Fail closed on ambiguity.

`tool_result_covers_request(question: str, round_results: Sequence[Tuple[AbstractTool, ToolResult]]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `round_results` | `Sequence[Tuple[AbstractTool, ToolResult]]` |  |  |

Returns: `bool`

### Method `AbstractBot.configure_kb`

Configure Knowledge Base.

`configure_kb()`

### Method `AbstractBot.configure`

Basic Configuration of Bot.

Idempotent per instance. The counter is incremented on entry; a
second or later entry returns immediately (INFO log) when the
resolved app is the SAME object as the one already bound —
including both being ``None``. An app arriving where none was bound
before (CLI first, server later) is a genuine reconfiguration and
runs the pipeline; Module 1 makes the toolkit re-registration in
that path safe.

Subclass overrides that do their own work AFTER
``await super().configure(app)`` guard it with
``if self.configure_skipped: return``. Overrides that work BEFORE the
``super()`` call guard it with ``if self.configure_is_noop(app): ...``
(see ``wiki/bots/agent-configure-lifecycle.md`` §6 and §8).

Do NOT use ``configure_count > 1`` for either guard: it is ``2`` on the
CLI-then-server path, where this method genuinely DOES run its
pipeline, so a counter-based guard skips setup that was needed.

Wrapped in ``try/except/finally`` so ``self._configured`` is always
flipped to ``True`` at the end, even when an inner step raises.
Without this guarantee an uncaught error during configure() leaves
``_configured = False``; callers that gate on ``is_configured``
(e.g. ``BotManager.get_bot()``) then re-enter configure() on the
next request, which re-registers already-registered toolkits and
raises ``ToolNameCollisionError`` on top of the original failure —
masking the real cause.

`configure(app=None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` |  | `None` |  |

### Method `AbstractBot.post_configure`

Hook called at the end of :meth:`configure`.

Runs after the base configuration is complete and ``self.app`` has
been set, giving subclasses a safe place to wire up resources that
depend on the aiohttp application (e.g. fetching
``app['jira_oauth_manager']`` and constructing an OAuth-aware
toolkit, opening a DB pool, registering a scheduler).

The default implementation is a no-op. Subclasses that override
this should ``await super().post_configure()`` first to stay
forward-compatible with future base-class setup added here.

Called once per configure() that actually runs its pipeline, and again by
reconfigure(). An override MUST be safe to run more than once per instance:
adopt an already-registered toolkit via
``self.tool_manager.find_registered_toolkit(...)`` instead of building a
second one. See ``wiki/bots/agent-configure-lifecycle.md``.

FEAT-968: builds the cross-provider secondary client from ``resilience.secondary_llm``
(once — a second run builds nothing).

`post_configure() -> None`

### Method `AbstractBot.warmup_embeddings`

Warm up embedding/KB/vector-store models to avoid first-ask latency.

Embedding model loading is delegated to ``EmbeddingRegistry.preload()``
so multiple bots sharing the same model incur only one load.  Non-
embedding warmup (vector-store connection pool, KB document loading)
is preserved unchanged.

`warmup_embeddings() -> None`

### Method `AbstractBot.configure_is_noop`

Whether a :meth:`configure` call with ``app`` would be an idempotent no-op.

Deliberately synchronous: overrides that do their own work BEFORE
``await super().configure(app)`` must consult it first, and an
``async`` predicate would force them to await before deciding.

The question is **prospective** — "would a call made right now be a
no-op?" — so it tests ``configure_count >= 1`` (at least one entry has
already happened), not ``> 1``. :meth:`configure` therefore calls it
BEFORE incrementing its counter; a pre-super override calls it before
entering ``configure()`` at all, and both get the same answer.

`configure_is_noop(app=None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` |  | `None` | The app that would be passed to ``configure()``. |

Returns: `bool` — True when ``configure(app)`` would log and return without running the pipeline.

### Method `AbstractBot.reconfigure`

Reset the idempotency counter and run :meth:`configure` again.

The ONLY supported way to re-run the configure pipeline on a live
instance. ``post_configure()`` runs again, so overrides must adopt
already-registered toolkits (see ``wiki/bots/agent-configure-lifecycle.md``).

`reconfigure(app=None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` |  | `None` | The aiohttp app to bind; defaults to the currently bound one. |

### Method `AbstractBot.get_conversation_memory`

Factory function to create conversation memory instances.

``'memory'`` | ``'file'`` | ``'redis'`` behave as before. ``'auto'`` selects
:class:`RedisConversation` when ``kwargs`` carries a host-injected ``redis_url`` or
``REDIS_HISTORY_EXPLICIT`` is true, otherwise :class:`InMemoryConversation`. The factory
performs no I/O and never probes a connection.

`get_conversation_memory(storage_type: str = 'auto', **kwargs) -> ConversationMemory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `storage_type` | `str` | `'auto'` |  |
| `**kwargs` |  | `{}` |  |

Returns: `ConversationMemory`

Raises:

- `ValueError` — For an unknown storage type.

### Method `AbstractBot.render_context_history`

Render a history for this round, budgeted when a `context_budget` is active.

With no active budget (disabled, or no history/memory), this is
byte-identical to FEAT-524's plain ``render_history(history,
max_turns=..., current_chatbot_id=...)``. Otherwise, runs the pure
:func:`~parrot.memory.compaction.compact.compact_history` pre-pass,
flushes its omissions, and renders the resulting views. A flush
failure degrades to the plain path for this call only — the
boundary is never advanced on a failed flush.

`render_context_history(history: Optional[ConversationHistory]) -> Tuple[List[HistoryMessage], Optional[CompactionResult]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `history` | `Optional[ConversationHistory]` |  | The history to render. ``None`` renders to ``[]``. |

Returns: `Tuple[List[HistoryMessage], Optional[CompactionResult]]` — A tuple of ``(rendered_messages, compaction_result)``. ``compaction_result`` is ``None`` whenever the plain path was used (budget disabled, no history, no memory, or a flush failure) — callers use this to decide whether to build a class:`CompactionCommit` for ``save_conversation_turn``.

### Method `AbstractBot.estimate_prompt_tokens`

Estimate the prompt's token cost for calibration pairing.

`estimate_prompt_tokens(rendered: Sequence[HistoryMessage], system_prompt: 'Optional[Union[str, List]]', prompt: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rendered` | `Sequence[HistoryMessage]` |  | The messages about to be sent to the client. |
| `system_prompt` | `'Optional[Union[str, List]]'` |  | The effective system prompt for this round. |
| `prompt` | `str` |  | The user's prompt for this round. |

Returns: `int` — The sum of the memory's token counter over every rendered message's content, the system prompt, and the prompt.

### Method `AbstractBot.build_compaction_commit`

Build the commit `save_conversation_turn` folds into the persisted state.

`build_compaction_commit(result: Optional[CompactionResult], prompt_estimate: int) -> Optional[CompactionCommit]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Optional[CompactionResult]` |  | The :class:`CompactionResult` from :meth:`render_context_history`, or ``None`` when the plain path was used this round. |
| `prompt_estimate` | `int` |  | This round's estimated prompt token cost (see :meth:`estimate_prompt_tokens`). |

Returns: `Optional[CompactionCommit]` — ``None`` when ``result`` is ``None``; otherwise a class:`CompactionCommit` carrying the new boundary, ``stage2_needed``, and telemetry for the Stage-2 event.

### Method `AbstractBot.observed_tool_invocations`

Return this turn's captured invocations, if it was observed.

The observer is the single source for
``ConversationTurn.tool_invocations`` on an enabled turn: what it
returns *replaces* the ``AIMessage.tool_calls`` conversion instead
of adding to it, so no call is ever listed twice.

`observed_tool_invocations() -> Optional[List[ToolInvocation]]`

Returns: `Optional[List[ToolInvocation]]` — The captured invocations in dispatch order, or ``None`` when the turn was not observed — in which case the caller keeps the legacy derivation.

### Method `AbstractBot.get_conversation_history`

Get conversation history using unified memory system.

`get_conversation_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> Optional[ConversationHistory]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `Optional[ConversationHistory]`

### Method `AbstractBot.create_conversation_history`

Create new conversation history using unified memory system.

`create_conversation_history(user_id: str, session_id: str, metadata: Optional[Dict[str, Any]] = None, chatbot_id: Optional[str] = None) -> ConversationHistory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `metadata` | `Optional[Dict[str, Any]]` | `None` |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `ConversationHistory`

### Method `AbstractBot.save_conversation_turn`

Persist one conversation turn — the single writer (FEAT-524, FEAT-525).

Every bot entry point routes its turn through here. The turn is always
stored under ``self.memory_key_id``; the ``chatbot_id`` parameter this
method used to accept was removed on purpose, so no caller can write
into a different agent's history by accident.

Order and serialization (FEAT-895): the outbox append comes BEFORE the
working-memory write, and saves of one ``(memory_key_id, user_id,
session_id)`` run one at a time in this process (shared by every bot
instance with that ``memory_key_id``). ``MessageAddedEvent`` and
``Stage2CompactionNeededEvent`` are emitted after the lock is released.

`save_conversation_turn(user_id: str, session_id: str, turn: ConversationTurn, *, compaction: Optional[CompactionCommit] = None, presentation: Optional[TurnPresentation] = None, publish: bool = True) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Owner of the conversation. |
| `session_id` | `str` |  | Conversation session. |
| `turn` | `ConversationTurn` |  | The turn to persist. Its ``chatbot_id`` MUST equal ``self.memory_key_id`` — attribution and storage key are two views of the same fact and must not disagree. |
| `compaction` | `Optional[CompactionCommit]` | `None` | This round's :class:`CompactionCommit` (FEAT-525), built via :meth:`build_compaction_commit`. When given, the memory folds it into ``metadata["compaction"]`` (calibration EWMA, boundary, ``stage2_needed``) in the same write as the turn. ``None`` for writers that do not participate in the budget round-trip (e.g. an ``ask_stream`` partial save on error). |
| `presentation` | `Optional[TurnPresentation]` | `None` | Presentation/usage fields built by the entry point from its AIMessage; only used when a turn_publisher is set (FEAT-886). |
| `publish` | `bool` | `True` | Append the raw turn to the outbox (when a ``turn_publisher`` is set). |

Returns: `Optional[Dict[str, Any]]`

Raises:

- `ValueError` — If ``turn.chatbot_id`` does not match
``self.memory_key_id``.
- `Exception` — Whatever the outbox append raises — working memory is
then untouched. Whatever the working-memory write raises after
a successful append — the session's working memory is then
dropped when a ``hydration_source`` can restore it.

### Method `AbstractBot.clear_conversation_history`

Clear conversation history using unified memory system.

`clear_conversation_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `bool`

### Method `AbstractBot.delete_conversation_history`

Delete conversation history entirely using unified memory system.

`delete_conversation_history(user_id: str, session_id: str, chatbot_id: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `bool`

### Method `AbstractBot.list_user_conversations`

List all conversation sessions for a user.

`list_user_conversations(user_id: str, chatbot_id: Optional[str] = None) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `chatbot_id` | `Optional[str]` | `None` |  |

Returns: `List[str]`

### Method `AbstractBot.configure_store_router`

Configure the store-level router for this bot.

Once configured, :meth:`_build_vector_context` will route each
query through ``StoreRouter`` instead of dispatching directly to
``self.store``.

Calling this method twice replaces the prior router and cache.

`configure_store_router(config: Any, ontology_resolver: Optional[Any] = None, multi_store_tool: Optional[MultiSearch] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Any` |  | A :class:`~parrot.registry.routing.StoreRouterConfig` instance. |
| `ontology_resolver` | `Optional[Any]` | `None` | Optional ontology resolver forwarded to :class:`~parrot.registry.routing.OntologyPreAnnotator`. |
| `multi_store_tool` | `Optional[MultiSearch]` | `None` | Optional :class:`~parrot.models.MultiSearch`-satisfying instance used when ``fallback_policy=FAN_OUT``. |

### Method `AbstractBot.get_vector_context`

Get relevant context from vector store.
Args:
    question (str): The user's question to search context for.
    search_type (str): Type of search to perform ('similarity', 'mmr', 'ensemble').
    search_kwargs (dict): Additional parameters for the search.
    expand_to_parent (Optional[bool]): Per-call override for parent expansion
        (FEAT-128).  None → use bot-level default (``self.expand_to_parent``).
        True → always expand.  False → always return children.
    metric_type (str): Metric type for vector search (e.g., 'COSINE', 'EUCLIDEAN').
    limit (int): Maximum number of context items to retrieve.
    score_threshold (float): Minimum score for context relevance.
    ensemble_config (dict): Configuration for ensemble search.
    return_sources (bool): Whether to extract enhanced source information
Returns:
    tuple: (context_string, metadata_dict)

`get_vector_context(question: str, search_type: str = 'similarity', search_kwargs: dict = None, metric_type: str = 'COSINE', limit: int = 10, score_threshold: float = None, ensemble_config: dict = None, return_sources: bool = False, expand_to_parent: Optional[bool] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `search_type` | `str` | `'similarity'` |  |
| `search_kwargs` | `dict` | `None` |  |
| `metric_type` | `str` | `'COSINE'` |  |
| `limit` | `int` | `10` |  |
| `score_threshold` | `float` | `None` |  |
| `ensemble_config` | `dict` | `None` |  |
| `return_sources` | `bool` | `False` |  |
| `expand_to_parent` | `Optional[bool]` | `None` |  |

Returns: `str`

### Method `AbstractBot.is_agent_mode`

Check if the bot is configured to operate in agent mode.

`is_agent_mode() -> bool`

Returns: `bool`

### Method `AbstractBot.is_conversational_mode`

Check if the bot is configured for pure conversational mode.

`is_conversational_mode() -> bool`

Returns: `bool`

### Method `AbstractBot.get_operation_mode`

Get the current operation mode of the bot.

`get_operation_mode() -> str`

Returns: `str`

### Method `AbstractBot.get_tool`

Get a specific tool by name.

`get_tool(tool_name: str) -> Optional[Union[ToolDefinition, AbstractTool]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_name` | `str` |  |  |

Returns: `Optional[Union[ToolDefinition, AbstractTool]]`

### Method `AbstractBot.list_tool_categories`

List available tool categories.

`list_tool_categories() -> List[str]`

Returns: `List[str]`

### Method `AbstractBot.get_tools_by_category`

Get tools by category.

`get_tools_by_category(category: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `category` | `str` |  |  |

Returns: `List[str]`

### Method `AbstractBot.create_system_prompt`

Create the complete system prompt for the LLM with user context support.

`create_system_prompt(user_context: str = '', vector_context: str = '', kb_context: str = '', pageindex_context: str = '', metadata: Optional[Dict[str, Any]] = None, memory_context: Optional[str] = None, **kwargs) -> 'Union[str, List]'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_context` | `str` | `''` | User-specific context for the database interaction |
| `vector_context` | `str` | `''` | Vector store context |
| `kb_context` | `str` | `''` | Knowledge base context (KB Facts) |
| `pageindex_context` | `str` | `''` | PageIndex tree structure context for tree-based RAG |
| `metadata` | `Optional[Dict[str, Any]]` | `None` | Additional metadata |
| `memory_context` | `Optional[str]` | `None` | Optional long-term memory context from LongTermMemoryMixin |
| `**kwargs` |  | `{}` | Additional template variables |

Returns: `'Union[str, List]'`

### Method `AbstractBot.get_user_context`

Retrieve user-specific context for the database interaction.

`get_user_context(user_id: str, session_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | User identifier |
| `session_id` | `str` |  | Session identifier |

Returns: `str` — User-specific context. Empty unless ``expose_caller_identity`` is set, in which case it is the ``<caller_identity>`` block built from the host-bound permission context (see ``_describe_caller``).

### Method `AbstractBot.conversation`

Conversation method with vector store and history integration.

`conversation(question: str, session_id: Optional[str] = None, user_id: Optional[str] = None, search_type: str = 'similarity', search_kwargs: dict = None, metric_type: str = 'COSINE', use_vector_context: bool = True, use_conversation_history: bool = True, return_sources: bool = True, return_context: bool = False, memory: Optional[Callable] = None, ensemble_config: dict = None, mode: str = 'adaptive', ctx: Optional[RequestContext] = None, output_mode: OutputMode = OutputMode.DEFAULT, format_kwargs: dict = None, use_tools: Optional[bool] = None, trace_context: Optional[TraceContext] = None, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | The user's question |
| `session_id` | `Optional[str]` | `None` | Session identifier for conversation history |
| `user_id` | `Optional[str]` | `None` | User identifier |
| `search_type` | `str` | `'similarity'` | Type of search to perform ('similarity', 'mmr', 'ensemble') |
| `search_kwargs` | `dict` | `None` | Additional search parameters |
| `metric_type` | `str` | `'COSINE'` | Metric type for vector search (e.g., 'COSINE', 'EUCLIDEAN') |
| `use_vector_context` | `bool` | `True` | Whether to retrieve context from vector store |
| `use_conversation_history` | `bool` | `True` | Whether to use conversation history |
| `return_sources` | `bool` | `True` |  |
| `return_context` | `bool` | `False` |  |
| `memory` | `Optional[Callable]` | `None` |  |
| `ensemble_config` | `dict` | `None` |  |
| `mode` | `str` | `'adaptive'` |  |
| `ctx` | `Optional[RequestContext]` | `None` |  |
| `output_mode` | `OutputMode` | `OutputMode.DEFAULT` |  |
| `format_kwargs` | `dict` | `None` |  |
| `use_tools` | `Optional[bool]` | `None` | Explicit tool switch; ``None`` lets ``mode`` decide |
| `trace_context` | `Optional[TraceContext]` | `None` |  |
| `**kwargs` |  | `{}` | Additional arguments for LLM |

Returns: `AIMessage` — The response from the LLM

### Method `AbstractBot.register_suggestion_provider`

Register a follow-up chip provider (FEAT-756 plugs here). Builds the engine on first use.

`register_suggestion_provider(provider: 'SuggestionProvider', *, prepend: bool = False) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `'SuggestionProvider'` |  |  |
| `prepend` | `bool` | `False` |  |

### Method `AbstractBot.as_markdown`

Enhanced markdown formatting with context information.

`as_markdown(response: AIMessage, return_sources: bool = False, return_context: bool = False, return_tools: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `AIMessage` |  |  |
| `return_sources` | `bool` | `False` |  |
| `return_context` | `bool` | `False` |  |
| `return_tools` | `bool` | `False` |  |

Returns: `str`

### Method `AbstractBot.get_response`

Response processing with error handling.

.. versionchanged:: FEAT-396 (TASK-2029)
    Now ``async`` — runs the OUTPUT `GuardrailPipeline` (e.g.
    `SecretsGuardrail` redaction) on the finalized response before
    returning. Both call sites (`bots/base.py`) already awaited
    from an async context; this is not a new async boundary for
    callers, only for this method's own signature.

`get_response(response: AIMessage, return_sources: bool = True, return_context: bool = False, return_tools: bool = False) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `AIMessage` |  |  |
| `return_sources` | `bool` | `True` |  |
| `return_context` | `bool` | `False` |  |
| `return_tools` | `bool` | `False` |  |

Returns: `AIMessage`

### Method `AbstractBot.session`

Bind a RequestContext to the current asyncio task for the block's lifetime.

Replaces the removed ``retrieval()`` method. Absorbs PBAC enforcement
and concurrency limiting. Anything awaited beneath this block can call
``current_context()`` and get the same RequestContext object without
explicit parameter threading.

Delegates access control entirely to the PDP evaluator (PBAC). When no
PDP is configured (e.g. during development or when policies/ dir is
absent), this method is fail-open and allows all requests.

Tenant scoping: the HTTP-session branch forwards the tenant pair the
EvalContext resolved (explicit kwargs, trusted headers, then userinfo —
navigator-auth owns that precedence, including zero IDs) to
``check_access``; the explicit-identity branch forwards the pair
returned by ``identity_eval_context``.

Fresh decisions: navigator-auth's cache key has no roles, so both
branches evaluate through ``check_access_fresh``, which drops the
user's cached decisions right before and right after the check (an
empty user component clears the whole cache). The explicit branch
still rejects a non-str/blank username first.

Assurance conditions: navigator-auth's engine ignores
``conditions.context``; an allow whose winning policy has an unmet
``mfa``/``amr``/``auth_method`` condition
(``unmet_assurance_conditions``) is a 401. Explicit identities carry
no assurance and never satisfy one.

Superuser bypass is handled by ``policies/defaults.yaml:allow_superuser_all``
at ``priority=100`` — no hardcoded superuser check here.

`session(ctx: Optional[RequestContext] = None, *, request: 'web.Request' = None, app: Optional[Any] = None, llm: Optional[Any] = None, user_id: Union[str, int, None] = None, session_id: Optional[str] = None, authorized_identity: Optional[PermissionContext] = None, **ctx_kwargs) -> AsyncIterator['AbstractBot']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Optional[RequestContext]` | `None` | Pre-built RequestContext. If provided, all other keyword args  are ignored (ctx takes precedence). |
| `request` | `'web.Request'` | `None` | The aiohttp Request object. Required for session extraction. |
| `app` | `Optional[Any]` | `None` | Optional aiohttp Application. Falls back to ``request.app``. |
| `llm` | `Optional[Any]` | `None` | Optional LLM override for this request. |
| `user_id` | `Union[str, int, None]` | `None` | User identifier stored on the RequestContext. |
| `session_id` | `Optional[str]` | `None` | Session identifier stored on the RequestContext. |
| `authorized_identity` | `Optional[PermissionContext]` | `None` | Keyword-only. A host-authorized identity (FEAT-975). When given and a PDP evaluator is installed, ``agent:chat`` is evaluated for this identity (groups, roles, tenant pair) instead of the HTTP session, which is then not read; evaluator errors and malformed identities fail closed (401). ``None`` keeps the HTTP-session check. Build it on the host from your own authorization, never from a request body, query or header. |
| `**ctx_kwargs` |  | `{}` | Additional context passed to RequestContext. |

Returns: `AsyncIterator['AbstractBot']`

Raises:

- `web.HTTPUnauthorized` — When the PDP evaluator explicitly denies access
for this agent and action ``"agent:chat"``.
- `TypeError` — ``authorized_identity`` is not a ``PermissionContext``.

### Method `AbstractBot.shutdown`

Shutdown.

Optional shutdown method to clean up resources.
This method can be overridden in subclasses to perform any necessary cleanup tasks,
such as closing database connections, releasing resources, etc.
Args:
    **kwargs: Additional keyword arguments.

`shutdown(**kwargs) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

### Method `AbstractBot.invoke`

Run one turn through ``ask()`` without vector context or sources.

The ``ask()`` pipeline applies, including intent routing and subclass
overrides. A call made inside
:func:`parrot.bots.internal_call.internal_llm_call` is instead a bare
LLM call with no tools.

`invoke(question: str, session_id: Optional[str] = None, user_id: Optional[str] = None, use_conversation_history: bool = True, memory: Optional[Callable] = None, ctx: Optional[RequestContext] = None, response_model: Optional[Type[BaseModel]] = None, permission_context: Optional[Any] = None, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | The user's question |
| `session_id` | `Optional[str]` | `None` | Session identifier for conversation history |
| `user_id` | `Optional[str]` | `None` | User identifier |
| `use_conversation_history` | `bool` | `True` | Whether to use conversation history |
| `memory` | `Optional[Callable]` | `None` | Optional memory callable override |
| `ctx` | `Optional[RequestContext]` | `None` | Request context |
| `response_model` | `Optional[Type[BaseModel]]` | `None` | Pydantic model for structured output |
| `permission_context` | `Optional[Any]` | `None` | Caller identity bound for the call (and restored after it) by the implementation. |
| `**kwargs` |  | `{}` | Additional arguments for LLM |

Returns: `AIMessage`

### Method `AbstractBot.resume`

Resume a suspended conversation turn using the underlying client.

`resume(session_id: str, user_input: str, state: Dict[str, Any], permission_context: Optional[Any] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  | Session identifier |
| `user_input` | `str` |  | The user input text |
| `state` | `Dict[str, Any]` |  | The suspended state dictionary |
| `permission_context` | `Optional[Any]` | `None` | Caller identity for tool calls in the resumed turn; pass the one given to ``ask()``. It is never read from ``state``. |

Returns: `AIMessage` — The response from the LLM

### Method `AbstractBot.get_conversation_summary`

Get a summary of the conversation history.

`get_conversation_summary(user_id: str, session_id: str) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `AbstractBot.get_tools_count`

Get the total number of available tools from LLM client.

`get_tools_count() -> int`

Returns: `int`

### Method `AbstractBot.has_tools`

Check if any tools are available via LLM client.

`has_tools() -> bool`

Returns: `bool`

### Method `AbstractBot.get_available_tools`

Get list of available tool names from LLM client.

`get_available_tools() -> List[str]`

Returns: `List[str]`

### Method `AbstractBot.register_tools`

Register multiple tools via LLM client's tool_manager.

`register_tools(tools: List[Union[ToolDefinition, AbstractTool]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `List[Union[ToolDefinition, AbstractTool]]` |  |  |

### Method `AbstractBot.post_login`

Per-user initialization hook run after authentication.

Called by integration wrappers (Telegram, MS Teams, Slack, HTTP)
once per user — typically right after primary authentication
succeeds, or on the first authenticated message. At the time of
invocation the agent's ``tool_manager`` has already been swapped
to the per-user clone (in ``singleton_agent`` mode) or the whole
agent is already the per-user instance (in full-clone mode), so
any toolkit wiring, credential resolver binding, or cache
priming done here is safely scoped to this user.

Default implementation is a no-op. Subclasses override to seed
state that depends on who the caller is (e.g., bind a Jira
client to the user's tokens, register user-specific toolkits).

`post_login(user_context: 'UserContext') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_context` | `'UserContext'` |  | Channel-agnostic identity snapshot produced by the integration wrapper. See ``parrot.auth.UserContext``. |

### Method `AbstractBot.clone_for_user`

Return an independent agent instance scoped to a single user.

Used by integration wrappers when ``singleton_agent`` is disabled
so each user gets a fully isolated agent (no shared mutable
state, no swap-and-restore dance around the shared ToolManager).
This is heavier than cloning only the ToolManager but removes
the need for a cross-user lock and supports tools that keep
state on ``self``.

The default implementation raises ``NotImplementedError`` because
reconstructing an agent faithfully requires knowledge its base
class does not have (LLM config, vector store, memory backend,
system prompt, toolkits). Subclasses that want per-user agent
isolation must implement this method — typically by calling
``self.__class__(**self._init_kwargs)`` if they captured their
construction kwargs, or by delegating to a factory registered
with the BotManager.

`clone_for_user(user_context: 'UserContext') -> 'AbstractBot'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_context` | `'UserContext'` |  | Channel-agnostic identity snapshot. |

Returns: `'AbstractBot'` — A brand-new agent instance. The caller is responsible for invoking ``await new_agent.post_login(user_context)`` once the instance is ready.

Raises:

- `NotImplementedError` — Default behavior. Opt into
``singleton_agent`` mode or override this on the
concrete agent class.

### Method `AbstractBot.ask`

Ask method with tools always enabled and output formatting support.

`ask(question: str, session_id: Optional[str] = None, user_id: Optional[str] = None, search_type: str = 'similarity', search_kwargs: dict = None, metric_type: str = 'COSINE', use_vector_context: bool = True, use_conversation_history: bool = True, return_sources: bool = True, memory: Optional[Callable] = None, ensemble_config: dict = None, ctx: Optional[RequestContext] = None, structured_output: Optional[Union[Type[BaseModel], StructuredOutputConfig]] = None, output_mode: OutputMode = OutputMode.DEFAULT, format_kwargs: dict = None, use_tools: bool = True, trace_context: Optional[TraceContext] = None, *, persist_turn: bool = True, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | The user's question |
| `session_id` | `Optional[str]` | `None` | Session identifier for conversation history |
| `user_id` | `Optional[str]` | `None` | User identifier |
| `search_type` | `str` | `'similarity'` | Type of search to perform ('similarity', 'mmr', 'ensemble') |
| `search_kwargs` | `dict` | `None` | Additional search parameters |
| `metric_type` | `str` | `'COSINE'` | Metric type for vector search |
| `use_vector_context` | `bool` | `True` | Whether to retrieve context from vector store |
| `use_conversation_history` | `bool` | `True` | Whether to use conversation history |
| `return_sources` | `bool` | `True` | Whether to return sources in response |
| `memory` | `Optional[Callable]` | `None` | Optional memory handler |
| `ensemble_config` | `dict` | `None` | Configuration for ensemble search |
| `ctx` | `Optional[RequestContext]` | `None` | Request context |
| `structured_output` | `Optional[Union[Type[BaseModel], StructuredOutputConfig]]` | `None` | Structured output configuration or model |
| `output_mode` | `OutputMode` | `OutputMode.DEFAULT` | Output formatting mode ('default', 'terminal', 'html', 'json') |
| `format_kwargs` | `dict` | `None` | Additional kwargs for formatter (show_metadata, show_sources, etc.) |
| `use_tools` | `bool` | `True` |  |
| `trace_context` | `Optional[TraceContext]` | `None` |  |
| `persist_turn` | `bool` | `True` | When False the turn is not saved to conversation memory nor published to the turn bus (honoured by BaseBot.ask). Never set it from a client request. |
| `**kwargs` |  | `{}` | Additional arguments for LLM |

Returns: `AIMessage` — AIMessage or formatted output based on output_mode

### Method `AbstractBot.ask_stream`

Stream responses using the same preparation logic as :meth:`ask`.

Yields successive string chunks of the response. The final yielded
element is an :class:`~parrot.models.responses.AIMessage` containing
the full response text together with response metadata (token usage,
model information, etc.).
``persist_turn=False`` (keyword-only) neither saves nor publishes the turn (honoured by
BaseBot.ask_stream); never set it from a client request.

`ask_stream(question: str, session_id: Optional[str] = None, user_id: Optional[str] = None, search_type: str = 'similarity', search_kwargs: dict = None, metric_type: str = 'COSINE', use_vector_context: bool = True, use_conversation_history: bool = True, return_sources: bool = True, memory: Optional[Callable] = None, ensemble_config: dict = None, ctx: Optional[RequestContext] = None, structured_output: Optional[Union[Type[BaseModel], StructuredOutputConfig]] = None, output_mode: OutputMode = OutputMode.DEFAULT, use_tools: bool = True, trace_context: Optional[TraceContext] = None, *, persist_turn: bool = True, **kwargs) -> AsyncIterator[Union[str, AIMessage]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `session_id` | `Optional[str]` | `None` |  |
| `user_id` | `Optional[str]` | `None` |  |
| `search_type` | `str` | `'similarity'` |  |
| `search_kwargs` | `dict` | `None` |  |
| `metric_type` | `str` | `'COSINE'` |  |
| `use_vector_context` | `bool` | `True` |  |
| `use_conversation_history` | `bool` | `True` |  |
| `return_sources` | `bool` | `True` |  |
| `memory` | `Optional[Callable]` | `None` |  |
| `ensemble_config` | `dict` | `None` |  |
| `ctx` | `Optional[RequestContext]` | `None` |  |
| `structured_output` | `Optional[Union[Type[BaseModel], StructuredOutputConfig]]` | `None` |  |
| `output_mode` | `OutputMode` | `OutputMode.DEFAULT` |  |
| `use_tools` | `bool` | `True` |  |
| `trace_context` | `Optional[TraceContext]` | `None` |  |
| `persist_turn` | `bool` | `True` |  |
| `**kwargs` |  | `{}` |  |

Returns: `AsyncIterator[Union[str, AIMessage]]`

### Method `AbstractBot.get_infographic`

Generate a structured infographic response.

Uses a template to instruct the LLM to return an InfographicResponse
with typed blocks (title, hero_card, chart, summary, etc.).

Content negotiation is controlled by the ``accept`` parameter:
- ``"text/html"`` (default): renders a self-contained HTML document
  with inline CSS and ECharts JS — backward compatible.
- ``"application/json"``: returns the raw InfographicResponse JSON.

`get_infographic(question: str, template: Optional[str] = None, session_id: Optional[str] = None, user_id: Optional[str] = None, use_vector_context: bool = True, use_conversation_history: bool = False, theme: Optional[str] = None, accept: str = 'text/html', ctx: Optional[RequestContext] = None, **kwargs) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | The topic, query, or data description for the infographic. |
| `template` | `Optional[str]` | `None` | Template name from the registry (e.g., 'basic', 'executive', 'dashboard', 'comparison', 'timeline', 'minimal'). Pass None to let the LLM decide the block structure freely. |
| `session_id` | `Optional[str]` | `None` | Session identifier for conversation history. |
| `user_id` | `Optional[str]` | `None` | User identifier. |
| `use_vector_context` | `bool` | `True` | Whether to retrieve context from vector store. |
| `use_conversation_history` | `bool` | `False` | Whether to use conversation history. |
| `theme` | `Optional[str]` | `None` | Color theme hint ('light', 'dark', 'corporate', 'vibrant'). |
| `accept` | `str` | `'text/html'` | Content type for the response. Defaults to ``"text/html"`` for backward compatibility. |
| `ctx` | `Optional[RequestContext]` | `None` | Request context. |
| `**kwargs` |  | `{}` | Additional arguments passed to ask(). |

Returns: `AIMessage` — AIMessage with structured_output containing InfographicResponse. When ``accept`` is ``"text/html"``, ``response.content`` contains the rendered HTML and ``response.output_mode`` is ``OutputMode.HTML``.

Raises:

- `KeyError` — If the template name is not found in the registry.

### Method `AbstractBot.enhance_infographic`

Enhance a deterministic infographic skeleton with LLM-generated JS.

The LLM is instructed to add interactivity using only the bundles in
``js_bundles_available``.  The returned HTML is validated by the
toolkit's ``validate_enhanced_html`` helper before being persisted.

`enhance_infographic(*, skeleton: str, brief: str, data_context: 'Dict[str, Any]', js_bundles_available: 'List[Any]') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skeleton` | `str` |  | Complete HTML document from the deterministic render pass. |
| `brief` | `str` |  | Short description of the desired interactive enhancement. |
| `data_context` | `'Dict[str, Any]'` |  | JSON-serialisable dict of DataFrames (as records). |
| `js_bundles_available` | `'List[Any]'` |  | List of ``JSBundle`` instances the LLM may reference. |

Returns: `str` — Enhanced HTML string.  The caller is responsible for validation.

Raises:

- `Exception` — Any LLM completion error is propagated to the caller.

### Method `AbstractBot.enhance_interactive`

Author a self-contained interactive HTML page from a scaffold skeleton.

The free-form counterpart to :meth:`enhance_infographic`: the LLM fills
the skeleton's ``<!-- SLOT:* -->`` markers and adds interactive JS using
only the whitelisted ``js_bundles_available``. The returned HTML is
validated by the caller (``InteractiveToolkit``) before persistence.

`enhance_interactive(*, skeleton: str, brief: str, data_context: 'Dict[str, Any]', js_bundles_available: 'List[Any]', library_guide: str = '') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `skeleton` | `str` |  | Complete HTML skeleton with ``<head>`` already populated and ``<!-- SLOT:* -->`` markers awaiting content. |
| `brief` | `str` |  | Description of the page to build (slot contents, interactivity). |
| `data_context` | `'Dict[str, Any]'` |  | JSON-serialisable source-of-truth data for figures. |
| `js_bundles_available` | `'List[Any]'` |  | ``JSBundle`` instances the LLM may reference. |
| `library_guide` | `str` | `''` | Usage snippets + reference types for the chosen libraries (built by the toolkit). |

Returns: `str` — Enhanced HTML string. The caller is responsible for validation and for falling back to the deterministic skeleton on rejection.

### Method `AbstractBot.get_interactive`

Generate a self-contained interactive HTML page (direct, no persistence).

Convenience wrapper that drives the same catalog + enhance pipeline as
:class:`~parrot.tools.interactive_toolkit.InteractiveToolkit` but returns
the rendered HTML inline in an :class:`AIMessage` instead of persisting an
artifact (persistence is the toolkit/handler's responsibility).

`get_interactive(question: str, template: str = 'report', libraries: Optional[List[str]] = None, theme: Optional[str] = None, mode: str = 'enhance', data_context: Optional['Dict[str, Any]'] = None, title: Optional[str] = None) -> AIMessage`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  | Description of the page to build (becomes the enhance brief). |
| `template` | `str` | `'report'` | Scaffold template name (``dashboard``/``wizard``/``diagram``/ ``grid``/``report``). |
| `libraries` | `Optional[List[str]]` | `None` | Library names to use; defaults to the template's allow-list. |
| `theme` | `Optional[str]` | `None` | Theme name (``"light"``/``"dark"``); defaults to the template's. |
| `mode` | `str` | `'enhance'` | ``"enhance"`` (LLM authors content) or ``"deterministic"``. |
| `data_context` | `Optional['Dict[str, Any]']` | `None` | Optional JSON-serialisable data source for figures. |
| `title` | `Optional[str]` | `None` | Optional document title. |

Returns: `AIMessage` — ``AIMessage`` whose ``content``/``output`` carries the rendered HTML and whose ``output_mode`` is :attr:`OutputMode.HTML`.

Raises:

- `KeyError` — If the template name is not in the catalog.

### Method `AbstractBot.cleanup`

Clean up agent resources including KB connections.

`cleanup() -> None`

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `AbstractKnowledgeBase`

Re-exported from [`parrot.stores.kb.AbstractKnowledgeBase`](API-Reference-parrot.stores.kb).

## Alias `AbstractReranker`

Re-exported from [`parrot.rerankers.abstract.AbstractReranker`](API-Reference-parrot.rerankers.abstract).

## Alias `AbstractStore`

Re-exported from [`parrot.stores.AbstractStore`](API-Reference-parrot.stores).

## Alias `AbstractTool`

Re-exported from [`parrot.tools.AbstractTool`](API-Reference-parrot.tools).

## Alias `AgentConfiguredEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AgentConfiguredEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AgentInitializedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AgentInitializedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `AgentStatus`

Re-exported from [`parrot.models.status.AgentStatus`](API-Reference-parrot.models.status).

## Alias `AgentStatusChangedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.AgentStatusChangedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `BASIC_SYSTEM_PROMPT`

Re-exported from [`parrot.bots.prompts.BASIC_SYSTEM_PROMPT`](API-Reference-parrot.bots.prompts).

## Alias `BudgetError`

Re-exported from [`parrot.core.exceptions.BudgetError`](API-Reference-parrot.core.exceptions).

## Alias `BudgetExhausted`

Re-exported from [`parrot.core.exceptions.BudgetExhausted`](API-Reference-parrot.core.exceptions).

## Alias `CompactionCommit`

Re-exported from [`parrot.memory.compaction.models.CompactionCommit`](API-Reference-parrot.memory.compaction.models).

## Alias `CompactionResult`

Re-exported from [`parrot.memory.compaction.models.CompactionResult`](API-Reference-parrot.memory.compaction.models).

## Alias `ConfigError`

Re-exported from [`parrot.exceptions.ConfigError`](API-Reference-parrot.exceptions).

## Alias `ContextBoundAttribute`

Re-exported from [`parrot.tools.context_bound.ContextBoundAttribute`](API-Reference-parrot.tools.context_bound).

## Alias `ContextBudget`

Re-exported from [`parrot.memory.compaction.models.ContextBudget`](API-Reference-parrot.memory.compaction.models).

## Alias `ConversationHistory`

Re-exported from [`parrot.memory.ConversationHistory`](API-Reference-parrot.memory).

## Alias `ConversationMemory`

Re-exported from [`parrot.memory.ConversationMemory`](API-Reference-parrot.memory).

## Alias `ConversationTurn`

Re-exported from [`parrot.memory.ConversationTurn`](API-Reference-parrot.memory).

## Alias `DBInterface`

Re-exported from [`parrot.interfaces.database.DBInterface`](API-Reference-parrot.interfaces.database).

## Alias `DEFAULT_BACKHISTORY`

Re-exported from [`parrot.bots.prompts.DEFAULT_BACKHISTORY`](API-Reference-parrot.bots.prompts).

## Alias `DEFAULT_CAPABILITIES`

Re-exported from [`parrot.bots.prompts.DEFAULT_CAPABILITIES`](API-Reference-parrot.bots.prompts).

## Alias `DEFAULT_GOAL`

Re-exported from [`parrot.bots.prompts.DEFAULT_GOAL`](API-Reference-parrot.bots.prompts).

## Alias `DEFAULT_RATIONALE`

Re-exported from [`parrot.bots.prompts.DEFAULT_RATIONALE`](API-Reference-parrot.bots.prompts).

## Alias `DEFAULT_ROLE`

Re-exported from [`parrot.bots.prompts.DEFAULT_ROLE`](API-Reference-parrot.bots.prompts).

## Alias `EMBEDDING_DEFAULT_MODEL`

Re-exported from [`parrot.conf.EMBEDDING_DEFAULT_MODEL`](API-Reference-parrot.conf).

## Alias `EventEmitterMixin`

Re-exported from [`parrot.core.events.lifecycle.EventEmitterMixin`](API-Reference-parrot.core.events.lifecycle).

## Alias `FALLBACK_WINDOW`

Re-exported from [`parrot.memory.compaction.models.FALLBACK_WINDOW`](API-Reference-parrot.memory.compaction.models).

## Alias `FileConversationMemory`

Re-exported from [`parrot.memory.FileConversationMemory`](API-Reference-parrot.memory).

## Alias `Guardrail`

Re-exported from [`parrot.bots.guardrails.base.Guardrail`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailActionEvent`

Re-exported from [`parrot.bots.guardrails.events.GuardrailActionEvent`](API-Reference-parrot.bots.guardrails.events).

## Alias `GuardrailContext`

Re-exported from [`parrot.bots.guardrails.base.GuardrailContext`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailPipeline`

Re-exported from [`parrot.bots.guardrails.pipeline.GuardrailPipeline`](API-Reference-parrot.bots.guardrails.pipeline).

## Alias `GuardrailStage`

Re-exported from [`parrot.bots.guardrails.base.GuardrailStage`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailTelemetryEntry`

Re-exported from [`parrot.bots.guardrails.pipeline.GuardrailTelemetryEntry`](API-Reference-parrot.bots.guardrails.pipeline).

## Alias `HistoryMessage`

Re-exported from [`parrot.memory.HistoryMessage`](API-Reference-parrot.memory).

## Alias `HumanInteractionInterrupt`

Re-exported from [`parrot.core.exceptions.HumanInteractionInterrupt`](API-Reference-parrot.core.exceptions).

## Alias `HydrationError`

Re-exported from [`parrot.memory.hydration.HydrationError`](API-Reference-parrot.memory.hydration).

## Alias `HydrationInvalidError`

Re-exported from [`parrot.memory.hydration.HydrationInvalidError`](API-Reference-parrot.memory.hydration).

## Alias `HydrationNotReadyError`

Re-exported from [`parrot.memory.hydration.HydrationNotReadyError`](API-Reference-parrot.memory.hydration).

## Alias `HydrationSource`

Re-exported from [`parrot.memory.hydration.HydrationSource`](API-Reference-parrot.memory.hydration).

## Alias `HydrationUnavailableError`

Re-exported from [`parrot.memory.hydration.HydrationUnavailableError`](API-Reference-parrot.memory.hydration).

## Alias `InMemoryConversation`

Re-exported from [`parrot.memory.InMemoryConversation`](API-Reference-parrot.memory).

## Alias `KBSelector`

Re-exported from [`parrot.bots.kb.KBSelector`](API-Reference-parrot.bots.kb).

## Alias `KB_DEFAULT_MODEL`

Re-exported from [`parrot.conf.KB_DEFAULT_MODEL`](API-Reference-parrot.conf).

## Alias `LLMConfig`

Re-exported from [`parrot.clients.models.LLMConfig`](API-Reference-parrot.clients.models).

## Alias `LLM_PRESETS`

Re-exported from [`parrot.clients.base.LLM_PRESETS`](API-Reference-parrot.clients.base).

## Alias `LayerPriority`

Re-exported from [`parrot.bots.prompts.layers.LayerPriority`](API-Reference-parrot.bots.prompts.layers).

## Alias `LegacyPipelineGuardrail`

Re-exported from [`parrot.bots.guardrails.builtin.legacy_pipeline.LegacyPipelineGuardrail`](API-Reference-parrot.bots.guardrails.builtin.legacy_pipeline).

## Alias `LocalKBMixin`

Re-exported from [`parrot.bots.stores.LocalKBMixin`](API-Reference-parrot.bots.stores).

## Alias `LocalSequenceAllocator`

Re-exported from [`parrot.memory.hydration.LocalSequenceAllocator`](API-Reference-parrot.memory.hydration).

## Alias `MCPEnabledMixin`

Re-exported from [`parrot.mcp.MCPEnabledMixin`](API-Reference-parrot.mcp).

## Alias `MessageAddedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.MessageAddedEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `MultiSearch`

Re-exported from [`parrot.models.MultiSearch`](API-Reference-parrot.models).

## Alias `OutputFormatter`

Re-exported from [`parrot.outputs.OutputFormatter`](API-Reference-parrot.outputs).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `PROMPT_CACHING_ENABLED`

Re-exported from [`parrot.conf.PROMPT_CACHING_ENABLED`](API-Reference-parrot.conf).

## Alias `PermissionContext`

Re-exported from [`parrot.auth.permission.PermissionContext`](API-Reference-parrot.auth.permission).

## Alias `PipelineOutcome`

Re-exported from [`parrot.bots.guardrails.pipeline.PipelineOutcome`](API-Reference-parrot.bots.guardrails.pipeline).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.prompts.builder.PromptBuilder`](API-Reference-parrot.bots.prompts.builder).

## Alias `PromptInjectionException`

Re-exported from [`parrot.security.PromptInjectionException`](API-Reference-parrot.security).

## Alias `PromptLayer`

Re-exported from [`parrot.bots.prompts.layers.PromptLayer`](API-Reference-parrot.bots.prompts.layers).

## Alias `PromptPipeline`

Re-exported from [`parrot.bots.middleware.PromptPipeline`](API-Reference-parrot.bots.middleware).

## Alias `READ_OMITTED_CONTENT_DESCRIPTION`

Re-exported from [`parrot.memory.compaction.recover.READ_OMITTED_CONTENT_DESCRIPTION`](API-Reference-parrot.memory.compaction.recover).

## Alias `READ_OMITTED_CONTENT_NAME`

Re-exported from [`parrot.memory.compaction.recover.READ_OMITTED_CONTENT_NAME`](API-Reference-parrot.memory.compaction.recover).

## Alias `READ_OMITTED_CONTENT_SCHEMA`

Re-exported from [`parrot.memory.compaction.recover.READ_OMITTED_CONTENT_SCHEMA`](API-Reference-parrot.memory.compaction.recover).

## Alias `REDIS_HISTORY_EXPLICIT`

Re-exported from [`parrot.conf.REDIS_HISTORY_EXPLICIT`](API-Reference-parrot.conf).

## Alias `RedisConversation`

Re-exported from [`parrot.memory.RedisConversation`](API-Reference-parrot.memory).

## Alias `RenderPhase`

Re-exported from [`parrot.bots.prompts.layers.RenderPhase`](API-Reference-parrot.bots.prompts.layers).

## Alias `RequestContext`

Re-exported from [`parrot.utils.helpers.RequestContext`](API-Reference-parrot.utils.helpers).

## Alias `ResiliencePolicy`

Re-exported from [`parrot.clients.models.ResiliencePolicy`](API-Reference-parrot.clients.models).

## Alias `RoutedContext`

Re-exported from [`parrot.registry.capabilities.models.RoutedContext`](API-Reference-parrot.registry.capabilities.models).

## Alias `SecurityEventLogger`

Re-exported from [`parrot.security.SecurityEventLogger`](API-Reference-parrot.security).

## Alias `SequenceAllocator`

Re-exported from [`parrot.memory.hydration.SequenceAllocator`](API-Reference-parrot.memory.hydration).

## Alias `SessionDeletedError`

Re-exported from [`parrot.memory.hydration.SessionDeletedError`](API-Reference-parrot.memory.hydration).

## Alias `SessionProfileResolver`

Re-exported from [`parrot.auth.session_profile.SessionProfileResolver`](API-Reference-parrot.auth.session_profile).

## Alias `SourceDocument`

Re-exported from [`parrot.models.SourceDocument`](API-Reference-parrot.models).

## Alias `Stage2CompactionNeededEvent`

Re-exported from [`parrot.core.events.lifecycle.events.Stage2CompactionNeededEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `StoreConfig`

Re-exported from [`parrot.models.stores.StoreConfig`](API-Reference-parrot.models.stores).

## Alias `StoreRouter`

Re-exported from [`parrot.registry.routing.StoreRouter`](API-Reference-parrot.registry.routing).

## Alias `StoreRouterConfig`

Re-exported from [`parrot.registry.routing.StoreRouterConfig`](API-Reference-parrot.registry.routing).

## Alias `StreamingGuardrail`

Re-exported from [`parrot.bots.guardrails.streaming.StreamingGuardrail`](API-Reference-parrot.bots.guardrails.streaming).

## Alias `StructuredOutputConfig`

Re-exported from [`parrot.models.StructuredOutputConfig`](API-Reference-parrot.models).

## Alias `SuggestionEngine`

Re-exported from [`parrot.bots.suggestions.SuggestionEngine`](API-Reference-parrot.bots.suggestions).

## Alias `SuggestionProvider`

Re-exported from [`parrot.bots.suggestions.SuggestionProvider`](API-Reference-parrot.bots.suggestions).

## Alias `ToolDefinition`

Re-exported from [`parrot.tools.manager.ToolDefinition`](API-Reference-parrot.tools.manager).

## Alias `ToolEfficiencyPolicy`

Re-exported from [`parrot.clients.tool_loop_guard.ToolEfficiencyPolicy`](API-Reference-parrot.clients.tool_loop_guard).

## Alias `ToolInterface`

Re-exported from [`parrot.interfaces.ToolInterface`](API-Reference-parrot.interfaces).

## Alias `ToolInvocation`

Re-exported from [`parrot.memory.compaction.models.ToolInvocation`](API-Reference-parrot.memory.compaction.models).

## Alias `ToolLoopGuard`

Re-exported from [`parrot.clients.tool_loop_guard.ToolLoopGuard`](API-Reference-parrot.clients.tool_loop_guard).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Alias `ToolManagerReadyEvent`

Re-exported from [`parrot.core.events.lifecycle.events.ToolManagerReadyEvent`](API-Reference-parrot.core.events.lifecycle.events).

## Alias `ToolResult`

Re-exported from [`parrot.tools.abstract.ToolResult`](API-Reference-parrot.tools.abstract).

## Alias `TraceContext`

Re-exported from [`parrot.core.events.lifecycle.TraceContext`](API-Reference-parrot.core.events.lifecycle).

## Alias `TurnCompletedEvent`

Re-exported from [`parrot.core.events.lifecycle.events.memory.TurnCompletedEvent`](API-Reference-parrot.core.events.lifecycle.events.memory).

## Alias `TurnPerformanceMetrics`

Re-exported from [`parrot.observability.turn.TurnPerformanceMetrics`](API-Reference-parrot.observability.turn).

## Alias `TurnPerformanceRecorder`

Re-exported from [`parrot.observability.turn.TurnPerformanceRecorder`](API-Reference-parrot.observability.turn).

## Alias `TurnPresentation`

Re-exported from [`parrot.memory.persistence.TurnPresentation`](API-Reference-parrot.memory.persistence).

## Alias `TurnPublisher`

Re-exported from [`parrot.memory.persistence.TurnPublisher`](API-Reference-parrot.memory.persistence).

## Alias `USERDATA_LAYER`

Re-exported from [`parrot.bots.prompts.layers.USERDATA_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `UserContext`

Re-exported from [`parrot.auth.context.UserContext`](API-Reference-parrot.auth.context).

## Alias `UserdataConfig`

Re-exported from [`parrot.auth.session_profile.UserdataConfig`](API-Reference-parrot.auth.session_profile).

## Alias `VectorInterface`

Re-exported from [`parrot.interfaces.VectorInterface`](API-Reference-parrot.interfaces).

## Alias `ambient_permission_context`

Re-exported from [`parrot.tools.ambient_context.ambient_permission_context`](API-Reference-parrot.tools.ambient_context).

## Alias `bind_ambient_permission_context`

Re-exported from [`parrot.tools.ambient_context.bind_ambient_permission_context`](API-Reference-parrot.tools.ambient_context).

## Alias `bind_read_omitted_content`

Re-exported from [`parrot.memory.compaction.recover.bind_read_omitted_content`](API-Reference-parrot.memory.compaction.recover).

## Alias `bind_turn_recorder`

Re-exported from [`parrot.observability.turn.bind_turn_recorder`](API-Reference-parrot.observability.turn).

## Alias `build_default_budget`

Re-exported from [`parrot.memory.compaction.budget.build_default_budget`](API-Reference-parrot.memory.compaction.budget).

## Alias `build_pipelines_from_config`

Re-exported from [`parrot.bots.guardrails.config.build_pipelines_from_config`](API-Reference-parrot.bots.guardrails.config).

## Alias `capture_turn_performance`

Re-exported from [`parrot.observability.turn.capture_turn_performance`](API-Reference-parrot.observability.turn).

## Alias `check_access_fresh`

Re-exported from [`parrot.auth.session_pdp.check_access_fresh`](API-Reference-parrot.auth.session_pdp).

## Alias `compact_history`

Re-exported from [`parrot.memory.compaction.compact.compact_history`](API-Reference-parrot.memory.compaction.compact).

## Alias `compaction_disabled_by_env`

Re-exported from [`parrot.memory.compaction.budget.compaction_disabled_by_env`](API-Reference-parrot.memory.compaction.budget).

## Alias `count_turn`

Re-exported from [`parrot.memory.compaction.tokens.count_turn`](API-Reference-parrot.memory.compaction.tokens).

## Alias `current_context`

Re-exported from [`parrot.utils.helpers.current_context`](API-Reference-parrot.utils.helpers).

## Alias `current_tenant`

Re-exported from [`parrot.observability.context.current_tenant`](API-Reference-parrot.observability.context).

## Alias `current_turn_recorder`

Re-exported from [`parrot.observability.turn.current_turn_recorder`](API-Reference-parrot.observability.turn).

## Alias `dynamic_values`

Re-exported from [`parrot.bots.dynamic_values.dynamic_values`](API-Reference-parrot.bots.dynamic_values).

## Alias `find_public_error`

Re-exported from [`parrot.exceptions.find_public_error`](API-Reference-parrot.exceptions).

## Alias `get_default_counter`

Re-exported from [`parrot.memory.compaction.tokens.get_default_counter`](API-Reference-parrot.memory.compaction.tokens).

## Alias `get_model_recommendations`

Re-exported from [`parrot.embeddings.get_model_recommendations`](API-Reference-parrot.embeddings).

## Alias `identity_eval_context`

Re-exported from [`parrot.auth.permission.identity_eval_context`](API-Reference-parrot.auth.permission).

## Alias `internal_llm_call`

Re-exported from [`parrot.bots.internal_call.internal_llm_call`](API-Reference-parrot.bots.internal_call).

## Function `measured_turn`

Bind one per-turn recorder around a bot entry point when ``collect_turn_performance`` is on (FEAT-1037).

Disabled bots and nested calls (an active recorder already bound) pass straight through with no
recorder, so exactly one summary is emitted per logical turn (AC1). The async-generator form
creates the recorder lazily at the first ``__anext__`` and binds/resets the ContextVar around
EACH step — never across a ``yield`` — so a stream closed from another task never leaks context.
Only the OWNER of the recorder emits; a nested ``ask`` borrows and emits nothing.

`measured_turn(*, streaming: bool)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `streaming` | `bool` |  |  |

## Alias `render_history`

Re-exported from [`parrot.memory.render_history`](API-Reference-parrot.memory).

## Alias `render_userdata`

Re-exported from [`parrot.auth.session_profile.render_userdata`](API-Reference-parrot.auth.session_profile).

## Alias `resolve_window`

Re-exported from [`parrot.memory.compaction.budget.resolve_window`](API-Reference-parrot.memory.compaction.budget).

## Alias `scoped_permission_context`

Re-exported from [`parrot.tools.ambient_context.scoped_permission_context`](API-Reference-parrot.tools.ambient_context).

## Alias `source_documents_from_results`

Re-exported from [`parrot.tools.sources.source_documents_from_results`](API-Reference-parrot.tools.sources).

## Function `tool_efficiency_layer`

Build the request-phase ``tool_efficiency`` layer from validated settings only.

The layer is rendered only for requests that use tools (its condition reads the request-only
``tool_efficiency_active`` flag). It describes desired behaviour and never claims a limit is enforced.

`tool_efficiency_layer(policy: ToolEfficiencyPolicy) -> PromptLayer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `ToolEfficiencyPolicy` |  | Validated tool-efficiency settings. |

Returns: `PromptLayer` — A literal, request-phase ``PromptLayer`` named ``tool_efficiency``.

## Alias `unmet_assurance_conditions`

Re-exported from [`parrot.auth.session_pdp.unmet_assurance_conditions`](API-Reference-parrot.auth.session_pdp).
