# parrot.knowledge.retrieval.lexicon

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/retrieval/lexicon.py)

`MarkerLexicon` — locale-aware (ES/EN) markers for the query classifier.

Spec §4.2. Markers live in a frozen, versioned, declarative lexicon so the
`QueryClassifier` (TASK-2278) stays declarative and testable rather than a
pile of inline regexes. Precompiled once, at lexicon construction, so
lookups stay sub-millisecond (spec §4: "the classifier must never be the
thing that costs latency").

## Class `CompiledMarkerLexicon`

Precompiled view of a `MarkerLexicon` — built once, reused per call.

Regex compilation happens here, at construction, never inside
`extract_features` — that is the whole point of precompiling (spec §4:
the classifier must never cost latency).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `lexicon` | `MarkerLexicon` |  | The `MarkerLexicon` to compile. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `interrogative_patterns` | `tuple[tuple[Interrogative, re.Pattern[str]], ...]` |  |

## Attribute `DEFAULT_COMPILED_LEXICON`

## Attribute `DEFAULT_LEXICON`

## Class `Interrogative`

Which interrogative word (if any) a query opens with (spec §4.2).

## Class `MarkerLexicon`

Frozen, versioned marker groups the classifier's features key off.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `str` | `'v1'` | Bumped whenever markers change, so a replayed trace can tell which lexicon version produced a given `QueryFeatures`. |
| `relational_verbs` | `tuple[str, ...]` |  | Verbs/phrases signalling a `RELATIONAL` query (spec §4.1) — "who calls X", "what does X use", etc. |
| `causal_markers` | `tuple[str, ...]` |  | Markers signalling a `RATIONALE` query — "why", "por qué", "razón", etc. |
| `aggregation_markers` | `tuple[str, ...]` |  | Markers signalling a `GLOBAL_SUMMARY` query — "overview", "cómo funciona", etc. |
| `interrogative_groups` | `tuple[tuple[Interrogative, tuple[str, ...]], ...]` |  | Ordered ``(Interrogative, markers)`` pairs. Order is priority: checked first-match-wins, so ``"por qué"`` (WHY) is checked before bare ``"qué"`` (WHAT) — a query containing "por qué" must resolve to WHY, never WHAT. |

## Attribute `logger`

## Function `normalize_text`

Lowercase and strip accents so ``por qué``/``por que`` match alike.

`normalize_text(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Raw input text. |

Returns: `str` — Lowercased text with combining diacritical marks removed (NFKD normalization, then combining marks dropped).
