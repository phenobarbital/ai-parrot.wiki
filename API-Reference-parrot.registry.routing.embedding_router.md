# parrot.registry.routing.embedding_router

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/registry/routing/embedding_router.py)

EmbeddingIntentRouter — deterministic, embedding-based output-mode router.

Pure engine (no agent coupling) for FEAT-224. Encodes a phrase bank keyed by
:class:`~parrot.models.outputs.OutputMode` once via a multilingual
SentenceTransformer (``intfloat/multilingual-e5-small`` by default) and scores a
query by **max cosine** similarity per mode. No cloud LLM, no tokens on the hot
path.

The engine is intentionally synchronous and CPU-bound: callers dispatch
:meth:`EmbeddingIntentRouter.route` via :func:`asyncio.to_thread` so the blocking
``encode()`` never runs on the event loop (see ``IntentRouterMixin``).

Usage::

    from parrot.models.outputs import OutputMode
    from parrot.registry.routing.embedding_router import EmbeddingIntentRouter

    router = EmbeddingIntentRouter(threshold=0.55, margin=0.05)
    router.add_route(OutputMode.STRUCTURED_CHART,
                     ["create a pie chart", "hazme una gráfica de pastel"])
    score = router.route("create a pie chart of Q1 sales")
    # -> RouteScore(mode=OutputMode.STRUCTURED_CHART, score=0.83, ...)

e5 convention: queries (and short reference utterances) are prefixed with
``"query: "``. Swapping the encoder invalidates the tuned ``threshold``/``margin``
because of embedding-space drift.

## Class `EmbeddingIntentRouter`

Deterministic, embedding-based output-mode router. No cloud LLM.

Encodes a phrase bank (``dict[str, list[str]]``) once and scores
queries by max-cosine similarity per mode. The encoder is lazy-loaded at
most once and reused across all routes/queries.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` | `'intfloat/multilingual-e5-small'` | SentenceTransformer model id (multilingual e5 by default). |
| `threshold` | `float` | `0.85` | Minimum max-cosine to accept a route; below -> abstain. Calibrated for ``multilingual-e5-small``, whose cosine scores cluster high (empirically: on-topic matches ~0.92–0.95, off-topic ~0.77–0.82). The default ``0.85`` separates those cleanly; **swapping the encoder invalidates this value** and requires a re-sweep (embedding-space drift). |
| `margin` | `float` | `0.05` | If ``(best - second) < margin`` the result is flagged ``ambiguous`` for an optional caller-side tie-breaker. |
| `encoder` | `Any \| None` | `None` | An optional shared SentenceTransformer-compatible encoder. |

### Method `EmbeddingIntentRouter.add_route`

Encode and store reference utterances under ``label``.

Encoding happens at configuration time (once per route); ``route()``
never re-encodes the bank.

`add_route(label: OutputMode | str, utterances: list[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `OutputMode \| str` |  | An :class:`OutputMode` or a composite route label. |
| `utterances` | `list[str]` |  | Reference phrases for the mode (ES/EN supported). |

### Method `EmbeddingIntentRouter.route_label_scores`

Return every label's max-cosine score, sorted descending.

CPU-bound and synchronous — dispatch via ``asyncio.to_thread`` from
async callers. Unlike :meth:`route`, no thresholding is applied.

`route_label_scores(query: str) -> list[tuple[str, float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The raw user query (the ``"query: "`` prefix is added here). |

Returns: `list[tuple[str, float]]` — A list of ``(label, score)`` pairs sorted by score desc; empty when no routes are configured.

### Method `EmbeddingIntentRouter.route_scores`

Return every parseable mode's max-cosine score, sorted descending.

CPU-bound and synchronous — dispatch via ``asyncio.to_thread`` from
async callers. Unlike :meth:`route`, no thresholding is applied; this is
used to assemble the close-candidate set for an LLM tie-breaker.

`route_scores(query: str) -> list[tuple[OutputMode, float]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The raw user query (the ``"query: "`` prefix is added here). |

Returns: `list[tuple[OutputMode, float]]` — A list of ``(OutputMode, score)`` pairs sorted by score desc; empty when no routes are configured.

### Method `EmbeddingIntentRouter.route`

Score ``query`` against the phrase bank and return a RouteScore.

CPU-bound and synchronous by design — dispatch via ``asyncio.to_thread``
from async callers.

`route(query: str) -> RouteScore`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | The raw user query (the ``"query: "`` prefix is added here). |

Returns: `RouteScore` — class:`RouteScore`. ``mode is None`` when the best score is below ``threshold`` (abstain) or when no routes are configured.

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `OutputShape`

Re-exported from [`parrot.registry.routing.route_labels.OutputShape`](API-Reference-parrot.registry.routing.route_labels).

## Class `RouteScore`

Result of :meth:`EmbeddingIntentRouter.route`.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `mode` | `Optional[OutputMode]` | Best-matching :class:`OutputMode`, or ``None`` when the best score is below the router's ``threshold`` (abstain). |
| `score` | `float` | Max-cosine similarity of the winning mode. |
| `runner_up` | `float` | Second-best mode's score (for margin/ambiguity checks); ``-1.0`` when there is no runner-up. |
| `ambiguous` | `bool` | ``True`` when ``score >= threshold`` and ``(score - runner_up) < margin`` — i.e. the winner is not clearly ahead and a caller may wish to consult an LLM tie-breaker. |
| `label` | `Optional[str]` | Raw winning route label, or ``None`` when the router abstains. |
| `component` | `Optional[str]` | A2UI component parsed from ``label``, or ``None``. |

## Alias `parse_route_label`

Re-exported from [`parrot.registry.routing.route_labels.parse_route_label`](API-Reference-parrot.registry.routing.route_labels).
