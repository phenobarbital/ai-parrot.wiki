# parrot.knowledge.wiki.decisions.generation

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/generation.py)

Bounded candidate generation (FEAT-578 Module 5).

One invocation per request, temperature 0, tools off, structured output.
The model receives a numbered evidence packet and may cite it BY INDEX only:
it cannot invent a path, a status, an actor or a timestamp, because
``CandidateDraft`` has no such fields and forbids extras.

## Alias `ADR_EVIDENCE_CHANGED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_EVIDENCE_CHANGED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_GENERATION_LIMIT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_GENERATION_LIMIT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_INVALID_ARGUMENT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_INVALID_ARGUMENT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_MODEL_FAILED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_MODEL_FAILED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_MODEL_TIMEOUT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_MODEL_TIMEOUT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `ADR_MODEL_UNCONFIGURED`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_MODEL_UNCONFIGURED`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.AbstractClient`](API-Reference-parrot.clients).

## Alias `CandidateBatch`

Re-exported from [`parrot.knowledge.wiki.decisions.models.CandidateBatch`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `CandidateDraft`

Re-exported from [`parrot.knowledge.wiki.decisions.models.CandidateDraft`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionConfig`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionConfig`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionDiagnostic`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDiagnostic`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `EvidenceRef`

Re-exported from [`parrot.knowledge.wiki.decisions.models.EvidenceRef`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `FRESHNESS_CURRENT`

Re-exported from [`parrot.knowledge.wiki.decisions.evidence.FRESHNESS_CURRENT`](API-Reference-parrot.knowledge.wiki.decisions.evidence).

## Attribute `PROMPT_VERSION`

## Attribute `SYSTEM_PROMPT`

## Attribute `WIKI_ADR_LLM_ENV`

## Function `build_packet`

Assemble the bounded, numbered evidence packet.

`build_packet(target: str, evidence: list[EvidenceRef], config: DecisionConfig) -> tuple[list[EvidenceRef], str, list[DecisionDiagnostic]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `evidence` | `list[EvidenceRef]` |  |  |
| `config` | `DecisionConfig` |  |  |

Returns: `tuple[list[EvidenceRef], str, list[DecisionDiagnostic]]` — ``(packet, rendered_text, diagnostics)`` where ``packet[i]`` is what index ``i`` in the model's output refers to.

Raises:

- `DecisionError` — ``ADR_GENERATION_LIMIT`` when the TARGET's own
evidence alone exceeds a bound. Supplementary evidence is
trimmed first; target evidence is never silently dropped
(spec §2).

## Alias `estimate_tokens`

Re-exported from [`parrot.knowledge.wiki.store.estimate_tokens`](API-Reference-parrot.knowledge.wiki.store).

## Function `generate_candidates`

Invoke once with bounded structured output and validate the packet refs.

`generate_candidates(client: AbstractClient, target: str, evidence: list[EvidenceRef], config: DecisionConfig) -> tuple[CandidateBatch, list[EvidenceRef], list[DecisionDiagnostic]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `AbstractClient` |  |  |
| `target` | `str` |  |  |
| `evidence` | `list[EvidenceRef]` |  |  |
| `config` | `DecisionConfig` |  |  |

Returns: `tuple[CandidateBatch, list[EvidenceRef], list[DecisionDiagnostic]]` — ``(batch_of_valid_candidates, packet, diagnostics)``. The packet is returned so the caller can build ``EvidenceRef``s from the indexes the model cited, and re-check their hashes before persisting.

Raises:

- `DecisionError` — ``ADR_GENERATION_LIMIT`` from packet building,
``ADR_MODEL_TIMEOUT`` after ``config.timeout_seconds``,
``ADR_MODEL_FAILED`` for any provider error. The provider
exception payload is NOT propagated — it may carry credentials
(spec §2 "Never serialize credentials or provider exception
payloads containing secrets").

## Attribute `logger`

## Function `recheck_evidence`

Re-verify every packet hash against disk before anything is persisted.

A concurrent ordinary build can change the source mid-generation
(spec §7), so this runs AFTER the model returns and BEFORE any write.

`recheck_evidence(root: Path | None, packet: list[EvidenceRef]) -> list[DecisionDiagnostic]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path \| None` |  |  |
| `packet` | `list[EvidenceRef]` |  |  |

Returns: `list[DecisionDiagnostic]` — An empty list when every hash still matches; otherwise one ``ADR_EVIDENCE_CHANGED`` diagnostic per drifted span. A non-empty result means the caller writes NO candidate from this request.

## Function `resolve_client`

Return the injected client, or build one from ``WIKI_ADR_LLM``.

`resolve_client(config: DecisionConfig, client: AbstractClient | None) -> AbstractClient`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `DecisionConfig` |  |  |
| `client` | `AbstractClient \| None` |  |  |

Returns: `AbstractClient`

Raises:

- `DecisionError` — ``ADR_MODEL_UNCONFIGURED`` when generation is
disabled, or when neither a client nor the env var is present.

## Function `validate_candidates`

Keep only candidates whose citations check out.

A candidate is rejected when it cites an out-of-range index, cites
nothing at all, or has an empty ``decision``. Rejections are per
candidate: a valid sibling still survives (spec §2).

`validate_candidates(batch: CandidateBatch, packet: list[EvidenceRef], config: DecisionConfig) -> tuple[list[CandidateDraft], list[DecisionDiagnostic]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `batch` | `CandidateBatch` |  |  |
| `packet` | `list[EvidenceRef]` |  |  |
| `config` | `DecisionConfig` |  |  |

Returns: `tuple[list[CandidateDraft], list[DecisionDiagnostic]]`

## Alias `verify_freshness`

Re-exported from [`parrot.knowledge.wiki.decisions.evidence.verify_freshness`](API-Reference-parrot.knowledge.wiki.decisions.evidence).
