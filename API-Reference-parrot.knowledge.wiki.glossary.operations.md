# parrot.knowledge.wiki.glossary.operations

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/operations.py)

Transport-neutral glossary operations (FEAT-917).

## Attribute `GLOSSARY_OPERATIONS`

Type: `dict[str, tuple[type[BaseModel], str]]`

## Class `GlossaryAddInput`

Arguments for adding or updating a glossary term.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Canonical name |
| `definition` | `str` |  | Short definition, one or two sentences |
| `aliases` | `list[str]` |  | Acronyms, variants, other languages |
| `body` | `str` | `''` | Long explanation (markdown) |
| `sense` | `str \| None` | `None` | Kebab-case sense key when the name has several senses |
| `language` | `str \| None` | `None` | BCP-47 language tag of the definition |
| `case_sensitive` | `bool` | `False` | Match exactly, keeping case (acronyms) |

## Class `GlossaryDefineInput`

Arguments for looking up one full glossary definition.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `term` | `str` |  | Term id, canonical name or alias |

## Class `GlossaryGapsInput`

Arguments for listing unmatched glossary candidates.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `50` | Maximum number of candidates |

## Class `GlossaryListInput`

Arguments for listing glossary terms.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `str \| None` | `None` | active\|deprecated |

## Alias `GlossaryMatcher`

Re-exported from [`parrot.knowledge.wiki.glossary.matcher.GlossaryMatcher`](API-Reference-parrot.knowledge.wiki.glossary.matcher).

## Class `GlossaryResolveInput`

Arguments for matching glossary terms in free text.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Free text to scan for glossary terms |
| `budget_tokens` | `int` | `600` | Token budget for the returned definitions |

## Alias `GlossaryService`

Re-exported from [`parrot.knowledge.wiki.glossary.service.GlossaryService`](API-Reference-parrot.knowledge.wiki.glossary.service).

## Alias `GlossaryTerm`

Re-exported from [`parrot.knowledge.wiki.glossary.models.GlossaryTerm`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `GlossaryView`

Re-exported from [`parrot.knowledge.wiki.glossary.view.GlossaryView`](API-Reference-parrot.knowledge.wiki.glossary.view).

## Alias `OperationResult`

Re-exported from [`parrot.knowledge.wiki.operations.OperationResult`](API-Reference-parrot.knowledge.wiki.operations).

## Attribute `PREAMBLE_MAX_TOKENS`

## Function `glossary_preamble`

Definitions block for ``text`` from the repository bank, or '' — never raises.

`glossary_preamble(plane_dir: Path | None, text: str, *, budget_tokens: int) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path \| None` |  |  |
| `text` | `str` |  |  |
| `budget_tokens` | `int` |  |  |

Returns: `str`

## Alias `load_bank`

Re-exported from [`parrot.knowledge.wiki.glossary.bank.load_bank`](API-Reference-parrot.knowledge.wiki.glossary.bank).

## Alias `load_term_file`

Re-exported from [`parrot.knowledge.wiki.glossary.markdown.load_term_file`](API-Reference-parrot.knowledge.wiki.glossary.markdown).

## Attribute `logger`

## Function `op_glossary_add`

Add or update a glossary term and write its tracked source when configured.

`op_glossary_add(service: GlossaryService, params: GlossaryAddInput) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `GlossaryService` |  |  |
| `params` | `GlossaryAddInput` |  |  |

Returns: `OperationResult`

## Function `op_glossary_define`

Return full glossary definitions for a term id, name, or alias.

`op_glossary_define(service: GlossaryService, params: GlossaryDefineInput) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `GlossaryService` |  |  |
| `params` | `GlossaryDefineInput` |  |  |

Returns: `OperationResult`

## Function `op_glossary_gaps`

List unmatched jargon candidates in descending frequency order.

`op_glossary_gaps(service: GlossaryService, params: GlossaryGapsInput) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `GlossaryService` |  |  |
| `params` | `GlossaryGapsInput` |  |  |

Returns: `OperationResult`

## Function `op_glossary_list`

List glossary terms, optionally filtered to one supported status.

`op_glossary_list(service: GlossaryService, params: GlossaryListInput) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `GlossaryService` |  |  |
| `params` | `GlossaryListInput` |  |  |

Returns: `OperationResult`

## Function `op_glossary_resolve`

Find terms in text and render their concise glossary block.

`op_glossary_resolve(service: GlossaryService, params: GlossaryResolveInput) -> OperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `GlossaryService` |  |  |
| `params` | `GlossaryResolveInput` |  |  |

Returns: `OperationResult`

## Alias `render_glossary_block`

Re-exported from [`parrot.knowledge.wiki.glossary.render.render_glossary_block`](API-Reference-parrot.knowledge.wiki.glossary.render).

## Alias `term_file_name`

Re-exported from [`parrot.knowledge.wiki.glossary.markdown.term_file_name`](API-Reference-parrot.knowledge.wiki.glossary.markdown).

## Alias `term_id_for`

Re-exported from [`parrot.knowledge.wiki.glossary.models.term_id_for`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `validation_message`

Re-exported from [`parrot.knowledge.wiki.glossary.models.validation_message`](API-Reference-parrot.knowledge.wiki.glossary.models).

## Alias `write_through`

Re-exported from [`parrot.knowledge.wiki.glossary.markdown.write_through`](API-Reference-parrot.knowledge.wiki.glossary.markdown).
