# parrot_tools.legal.librarian.verifier

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/legal/librarian/verifier.py)

Deterministic span existence gate (FEAT-449 §3 M4, R2/R4).

The governing invariant, verbatim:

    The system cannot assert anything about the corpus without a
    verifiable span reference; without a citation, the answer is
    "no encontré".

``SpanVerifier`` is pure code — no LLM, no network — fully unit-testable.
It is the ONLY place that turns a stochastic ``DraftAnswer`` into a sealed
``LegalAnswer``: every ``DraftSpan`` is checked against the retrieval set
that actually fed the prompt, and any span that cannot be proven to exist
(wrong id, tampered/drifted payload, or a quote that isn't verbatim) is
pruned before it can reach the caller. Fabrication cannot survive this
gate by construction.

## Alias `ConflictNote`

Re-exported from [`parrot_tools.legal.librarian.models.ConflictNote`](API-Reference-parrot_tools.legal.librarian.models).

## Alias `DraftAnswer`

Re-exported from [`parrot_tools.legal.librarian.models.DraftAnswer`](API-Reference-parrot_tools.legal.librarian.models).

## Alias `DraftSpan`

Re-exported from [`parrot_tools.legal.librarian.models.DraftSpan`](API-Reference-parrot_tools.legal.librarian.models).

## Alias `HASH_NORM_VERSION`

Re-exported from [`parrot_tools.legal.boe.hashing.HASH_NORM_VERSION`](API-Reference-parrot_tools.legal.boe.hashing).

## Alias `LegalAnswer`

Re-exported from [`parrot_tools.legal.librarian.models.LegalAnswer`](API-Reference-parrot_tools.legal.librarian.models).

## Alias `PayloadEntry`

Re-exported from [`parrot_tools.legal.librarian.models.PayloadEntry`](API-Reference-parrot_tools.legal.librarian.models).

## Alias `ReadingNote`

Re-exported from [`parrot_tools.legal.librarian.models.ReadingNote`](API-Reference-parrot_tools.legal.librarian.models).

## Alias `SpanRef`

Re-exported from [`parrot_tools.legal.librarian.models.SpanRef`](API-Reference-parrot_tools.legal.librarian.models).

## Class `SpanVerifier`

Existence gate (skeleton §5.1/§5.3; FEAT-449 spec §3 M4).

Verification order per ``DraftSpan`` — first failure wins, reason is
exact:

1. ``payload_key not in retrieval_set`` -> prune ``"span_not_found"``
2. ``seal_hash(entry.payload) != entry.content_hash`` -> prune
   ``"hash_mismatch"`` (defence in depth: store tampered/drifted
   since ingest)
3. ``idx = entry.payload.find(span.quote); idx == -1`` -> prune
   ``"quote_mismatch"``; else ``start, end = idx, idx + len(quote)``
   — the FIRST occurrence is used when a quote appears more than
   once in a payload (documented here, not solved: the citation is
   correct either way, only the offset choice is arbitrary).

A ``DraftReadingNote`` that loses every one of its spans is
suppressed as a whole (``suppressed_count += 1``, one
``SuppressionRecord`` appended with ``claimed_anchors`` = every
originally-claimed ``payload_key``): its ``reason`` is the single
span-level failure reason when the note cited exactly one span (or
every failing span shares the same reason), and ``"anchor_lost"``
otherwise. A ``DraftConflictNote`` with either side pruned is
dropped and recorded with reason ``"anchor_lost"`` (spec §3 M4,
verbatim). ``reading_order`` is filtered to surviving payload keys
silently — pointers, not claims. Surviving spans become sealed
``SpanRef``s; the ``dossier`` is the deduplicated (by span key) list
of surviving ``SpanRef``s in first-seen order. An empty dossier is a
first-class "no encontré": ``not_found`` is guaranteed non-empty,
``reading_guide``/``conflicts`` are empty, and no exception is
raised.

### Method `SpanVerifier.verify`

Verify a draft answer against the retrieval set and seal it.

`verify(draft: DraftAnswer, retrieval_set: dict[str, PayloadEntry], *, as_of: date, materias: list[str], execution_id: str, user_id: str | None = None) -> tuple[LegalAnswer, list[SuppressionRecord]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `draft` | `DraftAnswer` |  | The LLM-facing structured output to verify. |
| `retrieval_set` | `dict[str, PayloadEntry]` |  | Every payload the prompt enumerated, keyed by ``payload_key`` — the ONLY payloads a citation may reference. |
| `as_of` | `date` |  | The date used to resolve retrieval (stated back on the returned ``LegalAnswer``). |
| `materias` | `list[str]` |  | Materias searched (stated back). |
| `execution_id` | `str` |  | Identifier for this librarian flow execution, threaded into every ``SuppressionRecord``. |
| `user_id` | `str \| None` | `None` | User attributed to the execution, when known. |

Returns: `tuple[LegalAnswer, list[SuppressionRecord]]` — A tuple of the sealed ``LegalAnswer`` and every ``SuppressionRecord`` produced while verifying it (for the caller to persist via ``SuppressionLog``).

## Alias `SuppressionRecord`

Re-exported from [`parrot_tools.legal.librarian.models.SuppressionRecord`](API-Reference-parrot_tools.legal.librarian.models).

## Alias `seal_hash`

Re-exported from [`parrot_tools.legal.boe.hashing.seal_hash`](API-Reference-parrot_tools.legal.boe.hashing).

## Alias `span_key`

Re-exported from [`parrot_tools.legal.librarian.models.span_key`](API-Reference-parrot_tools.legal.librarian.models).
