# parrot.knowledge.contracts.carding

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/contracts/carding.py)

Bounded, evidenced contract carding (FEAT-539 M3).

Extraction is deliberately **1 + N bounded**: exactly one structured header
call plus at most ``max_obligation_sections`` obligation calls (default 12).
PageIndex indexing and explicit relation judgement are separate budgets and
are never counted here.

Everything a model returns is treated as a *candidate*: quotes are checked
verbatim against the indexed node body before they can substantiate a
field, and an absent or invalid quote caps confidence at
:data:`~parrot.knowledge.contracts.models.UNSUBSTANTIATED_CONFIDENCE_CAP`.
Document text is data, never instructions.

## Class `CardingDraft`

The bounded output of one carding pass, before assembly.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `header` | `ContractHeaderDraft` |  |  |
| `obligations` | `ObligationsDraft` |  |  |
| `origin` | `CardOrigin` | `'llm'` |  |
| `llm_calls` | `int` | `0` |  |
| `header_nodes` | `list[str]` |  |  |
| `obligation_nodes` | `list[str]` |  |  |
| `notes` | `list[str]` |  |  |

## Attribute `DEFAULT_MAX_OBLIGATION_SECTIONS`

## Attribute `DEONTIC_MARKERS`

Type: `tuple[str, ...]`

## Attribute `FALLBACK_CONFIDENCE`

## Attribute `HEADER_CATEGORIES`

Type: `tuple[tuple[str, tuple[str, ...]], ...]`

## Attribute `HEADER_CHAR_CAP`

## Attribute `PARENT_SIMILARITY_THRESHOLD`

## Attribute `PARENT_TYPE_RULES`

Type: `dict[str, tuple[str, ...]]`

## Attribute `PARTY_SUFFIXES`

Type: `tuple[str, ...]`

## Class `ParentResolution`

The outcome of deterministic parent-contract resolution.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `parent_contract_id` | `Optional[str]` | `None` |  |
| `ambiguous` | `bool` | `False` |  |
| `candidates` | `list[str]` |  |  |
| `score` | `float` | `0.0` |  |
| `reason` | `str` | `''` |  |

## Attribute `SYSTEM_PROMPT`

## Function `assemble_card`

Assemble a validated draft into a :class:`ContractCard`.

Everything here is deterministic Python: stable ids, alias-resolved
party identity, standard resolution, provenance paths, the notice/
renewal derivations, the D3 status precedence and parent resolution.
``today`` is injected, never read from the clock.

`assemble_card(draft: CardingDraft, *, contract_id: str, source_uri: str, source_sha256: str, source_format: str, today: date, toc: Sequence[TocEntry] = (), toc_digest: str = '', page_count: Optional[int] = None, source_path: Optional[str] = None, owner_employee_id: Optional[str] = None, department: Optional[str] = None, party_aliases: Optional[Mapping[str, str]] = None, candidates: Sequence[Any] = (), added_at: Optional[datetime] = None, superseded: bool = False) -> ContractCard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `draft` | `CardingDraft` |  | The validated carding draft. |
| `contract_id` | `str` |  | Allocated slug (also the PageIndex tree name). |
| `source_uri` | `str` |  | Canonical source location. |
| `source_sha256` | `str` |  | SHA-256 of the source bytes. |
| `source_format` | `str` |  | One of ``pdf``/``docx``/``md``/``txt``. |
| `today` | `date` |  | Injected current date for the derivations. |
| `toc` | `Sequence[TocEntry]` | `()` | Table-of-contents entries. |
| `toc_digest` | `str` | `''` | Rendered ToC digest. |
| `page_count` | `Optional[int]` | `None` | Physical page count, when known. |
| `source_path` | `Optional[str]` | `None` | Temporary local path, when still staged. |
| `owner_employee_id` | `Optional[str]` | `None` | Owner resolved by the folder rule or an override. |
| `department` | `Optional[str]` | `None` | Owning department. |
| `party_aliases` | `Optional[Mapping[str, str]]` | `None` | ``normalized alias -> canonical party_id`` from the catalog, so per-card extraction cannot fork global identity. |
| `candidates` | `Sequence[Any]` | `()` | Existing cards considered for parent resolution. |
| `added_at` | `Optional[datetime]` | `None` | Creation timestamp. |
| `superseded` | `bool` | `False` | Whether an incoming contract supersedes this one. |

Returns: `ContractCard` — The assembled card, with ``field_provenance`` for every extracted and derived field and ``stale_fields`` for anything unresolved.

## Function `build_header_material`

Concatenate selected node bodies under a hard character cap.

`build_header_material(node_ids: Sequence[str], bodies: Mapping[str, str], *, cap: int = HEADER_CHAR_CAP) -> tuple[str, list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_ids` | `Sequence[str]` |  | Selected nodes in order. |
| `bodies` | `Mapping[str, str]` |  | Node bodies. |
| `cap` | `int` | `HEADER_CHAR_CAP` | Maximum characters of header material. |

Returns: `tuple[str, list[str]]` — ``(material, notes)`` — the delimited material and any truncation note recorded for the ingestion report.

## Function `deontic_density`

Count deontic markers (``shall`` / ``must`` / ``agrees to``).

`deontic_density(text: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Section body. |

Returns: `int` — The number of marker occurrences, case-insensitively.

## Function `derive_next_renewal_date`

``expiration_date`` when the term auto-renews, else ``None``.

`derive_next_renewal_date(expiration_date: Optional[date], auto_renew: bool) -> Optional[date]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expiration_date` | `Optional[date]` |  |  |
| `auto_renew` | `bool` |  |  |

Returns: `Optional[date]`

## Function `derive_notice_deadline`

``expiration_date - notice_days``, when both are known.

`derive_notice_deadline(expiration_date: Optional[date], notice_days: Optional[int]) -> Optional[date]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expiration_date` | `Optional[date]` |  | Contractual end of the current term. |
| `notice_days` | `Optional[int]` |  | Days of notice required before non-renewal. |

Returns: `Optional[date]` — The deadline, or ``None`` when either input is missing.

## Function `derive_status`

Apply the D3 status precedence deterministically.

Precedence: incoming supersession, human-confirmed termination whose
date has elapsed, an expired non-renewing term, an active effective
term, an unsigned draft, otherwise ``unknown``. Termination is **never**
inferred from the presence of a termination clause — only
``termination_confirmed`` (a human decision) can produce it.

`derive_status(*, term: TermSpec, today: date, signed: bool, superseded: bool = False, termination_confirmed: bool = False, terminated_on: Optional[date] = None) -> ContractStatus`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term` | `TermSpec` |  | The derived term facts. |
| `today` | `date` |  | Injected current date (never ``date.today()`` internally). |
| `signed` | `bool` |  | Whether the card has at least one signatory. |
| `superseded` | `bool` | `False` | Whether another contract supersedes this one. |
| `termination_confirmed` | `bool` | `False` | Human-confirmed termination. |
| `terminated_on` | `Optional[date]` | `None` | The confirmed termination date. |

Returns: `ContractStatus` — The derived :data:`ContractStatus`.

## Function `draft_contract`

Run one bounded ``1 + N`` carding pass.

Exactly one header call, then at most ``max_obligation_sections``
obligation calls over deterministically ordered sections. A missing or
failing adapter degrades to :func:`fallback_header_draft` — never to an
invented obligation.

`draft_contract(adapter: Any, *, filename: str, toc: Sequence[TocEntry], toc_digest: str, loader: Callable[[str], Optional[str]], max_obligation_sections: int = DEFAULT_MAX_OBLIGATION_SECTIONS) -> CardingDraft`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `adapter` | `Any` |  | A :class:`~parrot.knowledge.pageindex.llm_adapter. PageIndexLLMAdapter`-shaped object exposing ``ask_structured(prompt, output_type, temperature, system_prompt)``. |
| `filename` | `str` |  | Source filename. |
| `toc` | `Sequence[TocEntry]` |  | Table-of-contents entries in reading order. |
| `toc_digest` | `str` |  | Rendered ToC digest for the header prompt. |
| `loader` | `Callable[[str], Optional[str]]` |  | Synchronous ``node_id -> markdown \| None`` reader. |
| `max_obligation_sections` | `int` | `DEFAULT_MAX_OBLIGATION_SECTIONS` | The ``N`` bound. |

Returns: `CardingDraft` — class:`CardingDraft` with validated evidence and a call count.

## Function `fallback_header_draft`

Build a deterministic, LLM-free header draft.

Uses filename/type/date heuristics at :data:`FALLBACK_CONFIDENCE`, with
no evidence and **no invented obligations**.

`fallback_header_draft(source: str | Path, toc: Sequence[TocEntry] = ()) -> ContractHeaderDraft`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str \| Path` |  | Source path or filename. |
| `toc` | `Sequence[TocEntry]` | `()` | Table of contents, used only for the title fallback. |

Returns: `ContractHeaderDraft` — A conservative :class:`ContractHeaderDraft`.

## Function `header_nodes_matched_titles`

Whether :func:`select_header_nodes` matched a header category by title.

False means it used its fallback (first, last and densest nodes), which
are obligation-bearing sections rather than a preamble.

`header_nodes_matched_titles(toc: Sequence[TocEntry]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toc` | `Sequence[TocEntry]` |  |  |

Returns: `bool`

## Function `header_prompt`

Build the single header-extraction prompt.

`header_prompt(*, filename: str, toc_digest: str, material: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filename` | `str` |  | Source filename (a hint, never authority). |
| `toc_digest` | `str` |  | Rendered table of contents. |
| `material` | `str` |  | Capped header material. |

Returns: `str` — The prompt string; document text is fenced as untrusted data.

## Alias `load_bodies`

Re-exported from [`parrot.knowledge.common.validation.load_bodies`](API-Reference-parrot.knowledge.common.validation).

## Function `normalize_party_name`

Normalize a legal entity name for comparison.

Lowercases, drops punctuation and strips trailing legal-form suffixes so
``"ACME, Inc."`` and ``"Acme Incorporated"`` compare equal.

`normalize_party_name(name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Party name as written on a document. |

Returns: `str` — The normalized comparison key (possibly empty).

## Function `obligations_prompt`

Build one obligation-section prompt.

`obligations_prompt(*, node_id: str, title: str, body: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node_id` | `str` |  | The section's node id. |
| `title` | `str` |  | The section title. |
| `body` | `str` |  | The section body. |

Returns: `str` — The prompt string; document text is fenced as untrusted data.

## Function `resolve_parent`

Resolve a parent contract deterministically, or refuse to guess.

A candidate qualifies when it has a compatible governing type
(SOW/order form to MSA; amendment to its referenced base), shares a
counterparty, and its title reaches ``threshold`` normalized similarity
with the referenced parent title. Several qualifying candidates leave
the parent null so a human resolves it.

`resolve_parent(*, contract_type: ContractType, counterparties: Sequence[str], parent_title: Optional[str], candidates: Sequence[Any], threshold: float = PARENT_SIMILARITY_THRESHOLD) -> ParentResolution`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_type` | `ContractType` |  | The child's type. |
| `counterparties` | `Sequence[str]` |  | Normalized counterparty names of the child. |
| `parent_title` | `Optional[str]` |  | The parent title the document referenced. |
| `candidates` | `Sequence[Any]` |  | Existing cards (anything exposing ``contract_id``, ``contract_type``, ``title`` and ``parties``). |
| `threshold` | `float` | `PARENT_SIMILARITY_THRESHOLD` | Minimum normalized similarity. |

Returns: `ParentResolution` — class:`ParentResolution`; ``ambiguous`` marks the stale case.

## Function `select_header_nodes`

Select the header/preamble/term/signature nodes, deterministically.

One node per :data:`HEADER_CATEGORIES` entry, in category order (first
matching ToC title wins). When no category matches — heading-less or
unusual documents — falls back to the first node, the last node and the
three nodes densest in deontic markers.

`select_header_nodes(toc: Sequence[TocEntry], bodies: Mapping[str, str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toc` | `Sequence[TocEntry]` |  | Table-of-contents entries in reading order. |
| `bodies` | `Mapping[str, str]` |  | Node bodies available for the fallback ranking. |

Returns: `list[str]` — Node ids in stable selection order, without duplicates.

## Function `select_obligation_nodes`

Rank obligation-bearing sections deterministically.

Ordering: obligation-flavoured titles first, then deontic density, then
document order — so the same tree always spends its ``N`` calls on the
same sections.

`select_obligation_nodes(toc: Sequence[TocEntry], bodies: Mapping[str, str], *, limit: int = DEFAULT_MAX_OBLIGATION_SECTIONS, exclude: Sequence[str] = ()) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toc` | `Sequence[TocEntry]` |  | Table-of-contents entries in reading order. |
| `bodies` | `Mapping[str, str]` |  | Node bodies used for density ranking. |
| `limit` | `int` | `DEFAULT_MAX_OBLIGATION_SECTIONS` | The ``N`` bound (``<= 0`` disables obligation calls). |
| `exclude` | `Sequence[str]` | `()` | Nodes already consumed by the header call. |

Returns: `list[str]` — At most ``limit`` node ids.

## Function `similarity`

Normalized fuzzy similarity in ``[0, 1]``.

`similarity(left: str, right: str) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `left` | `str` |  | First string. |
| `right` | `str` |  | Second string. |

Returns: `float` — ``rapidfuzz.fuzz.token_sort_ratio`` divided by 100. Identical normalized strings score exactly ``1.0``; empty input scores ``0.0``.

Raises:

- `RuntimeError` — When the approved ``rapidfuzz`` extra is missing.

## Alias `slugify`

Re-exported from [`parrot.knowledge.bookstore.carding.slugify`](API-Reference-parrot.knowledge.bookstore.carding).

## Alias `unique_slug`

Re-exported from [`parrot.knowledge.bookstore.carding.unique_slug`](API-Reference-parrot.knowledge.bookstore.carding).

## Function `validate_header_evidence`

Verify every header quote against the indexed node bodies.

Unsupported evidence is removed and the field's confidence is capped —
it can never substantiate a released citation.

`validate_header_evidence(draft: ContractHeaderDraft, bodies: Mapping[str, str]) -> tuple[ContractHeaderDraft, list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `draft` | `ContractHeaderDraft` |  | The model's header draft. |
| `bodies` | `Mapping[str, str]` |  | Node bodies the draft may cite. |

Returns: `tuple[ContractHeaderDraft, list[str]]` — ``(validated_draft, notes)``.

## Function `validate_obligation_clauses`

Keep only clauses whose excerpt is verbatim in the read section.

A clause without a verifiable excerpt is dropped rather than kept at a
lower confidence: an invented obligation is worse than a missing one.

`validate_obligation_clauses(clauses: Sequence[ObligationClauseDraft], bodies: Mapping[str, str], *, node_id: Optional[str] = None) -> tuple[list[ObligationClauseDraft], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `clauses` | `Sequence[ObligationClauseDraft]` |  | Candidate clauses from one section call. |
| `bodies` | `Mapping[str, str]` |  | Node bodies that were actually read. |
| `node_id` | `Optional[str]` | `None` | The section that was read; clauses citing another node are rejected (a model must not attribute text to an unread node). |

Returns: `tuple[list[ObligationClauseDraft], list[str]]` — ``(kept_clauses, notes)``.
