# parrot.bots.flows.plan.delegate.needle

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/flows/plan/delegate/needle.py)

``NeedleDelegate`` — Needle 3 tool proposals via an executor + instance pool (FEAT-590).

The engine is blocking and non-reentrant. It runs through an executor with an instance pool
keyed by tool subset (``Needle(tools=...)`` binds the toolset at construction).

The executor defaults to ``"thread"`` (per decision.md, ProcessPoolExecutor hangs in this
sandboxed environment). Thread mode bounds concurrent blocking calls to ``pool_size`` OS
threads with an ``asyncio.Semaphore`` (there is no work-item queue to manage: each call is
independent, so a semaphore-gated ``asyncio.to_thread`` is the whole pool). Because the
engine is non-reentrant, a per-cache-key ``threading.Lock`` (module-level, alongside
``_WORKER_CACHE``) additionally serializes ``reset()``/``complete()`` for calls that land on
the *same* cached engine instance, across whichever OS threads happen to run them
concurrently — different toolsets (different cache keys) still run in parallel.

Facts map onto Needle's fixed ``system`` keys (``date``, ``locale``, ``device``,
``battery``, ``network``, ``location``, ``user``, ``assistant``). Other facts are folded
into the instruction text as ``key: value`` lines.

Only ``complete()`` is used, never ``agent.run()``. ``needle`` is imported lazily.
A missing package raises ``ImportError("NeedleDelegate requires the 'ai-parrot[needle]' extra (pip install ai-parrot[needle])")``.

## Class `NeedleDelegate`

Needle 3 behind an executor; one engine per tool subset.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `weights` | `Optional[str]` | `None` |  |
| `pool_size` | `int` | `4` |  |
| `executor` | `Literal['process', 'thread']` | `'thread'` |  |
| `max_input_chars` | `int` | `1000` |  |

### Method `NeedleDelegate.propose_call`

Propose one call from the engine's ``function_calls`` (first entry), or decline.

`propose_call(instruction: str, tools: Sequence[ToolSpec], facts: Optional[Mapping[str, str]] = None) -> ToolCallProposal`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `instruction` | `str` |  |  |
| `tools` | `Sequence[ToolSpec]` |  |  |
| `facts` | `Optional[Mapping[str, str]]` | `None` |  |

Returns: `ToolCallProposal`

### Method `NeedleDelegate.extract`

Not implemented for this backend; always declines with ``None``.

The spec's ``extract`` hook expects a ``needle.extract``-style call, but
``sdd/state/FEAT-590/spike/decision.md`` (TASK-3624) verified only
``Needle.complete()`` -- the extraction API was never exercised by the spike
and is not safe to guess at here (this backend's whole design principle is
"never invent a tool name or argument key"; guessing a schema-extraction
call shape is the same mistake). Declining is the deliberate, documented
behavior until a follow-up task verifies the real API against a live
engine, not a placeholder awaiting implementation.

`extract(text: str, schema: Union[Type[BaseModel], Dict[str, Any]]) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `schema` | `Union[Type[BaseModel], Dict[str, Any]]` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `NeedleDelegate.aclose`

Shut the executor down and drop pools. Idempotent; owned by the toolkit.

`aclose() -> None`
