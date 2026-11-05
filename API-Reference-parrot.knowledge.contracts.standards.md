# parrot.knowledge.contracts.standards

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/contracts/standards.py)

Compliance standards seeded for the contracts pilot.

Eight hand-written :class:`ComplianceStandard` entries with deterministic
aliases. The framework ids (``soc2``, ``hipaa``, ``pci_dss``) match the
existing security report mappings under
``parrot_tools/security/reports/mappings/`` so a contract clause and a
scanner finding name the same standard.

Alias resolution is deterministic and LLM-free: it is used both at carding
time (mapping a clause's ``standard_name`` onto a stable id) and at
retrieval time (finding "SOC 2" inside a full question without erasing the
rest of the entity).

## Class `ComplianceStandard`

One compliance standard a contract can require.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `standard_id` | `str` |  |  |
| `name` | `str` |  |  |
| `aliases` | `tuple[str, ...]` | `()` |  |
| `category` | `str` | `'compliance'` |  |

## Attribute `STANDARDS`

Type: `dict[str, ComplianceStandard]`

## Attribute `STANDARD_IDS`

Type: `tuple[str, ...]`

## Function `find_standards`

Find every standard mentioned anywhere in ``text``.

Scans normalized text for whole-token alias occurrences, longest alias
first, so a trigger phrase containing "SOC 2" resolves the entity
without consuming the rest of the question.

`find_standards(text: Optional[str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `Optional[str]` |  | Free-form text (a question, a clause, a filename). |

Returns: `list[str]` — Standard ids in seeded order, without duplicates.

## Function `get_standard`

Return the seeded standard for ``standard_id``, if any.

`get_standard(standard_id: str) -> Optional[ComplianceStandard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `standard_id` | `str` |  | A stable standard id. |

Returns: `Optional[ComplianceStandard]` — class:`ComplianceStandard`, or ``None`` when unknown.

## Function `normalize_standard_text`

Normalize free text for alias matching.

NFKD-normalizes, strips diacritics, lowercases and collapses every
non-alphanumeric run into a single space.

`normalize_standard_text(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Free-form text (a clause excerpt, a question, an alias). |

Returns: `str` — The normalized, space-separated form.

## Function `resolve_standard`

Resolve a whole value (a name or alias) to a standard id.

`resolve_standard(value: Optional[str]) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Optional[str]` |  | A standard name as written on a clause, e.g. ``"SOC 2"``. |

Returns: `Optional[str]` — The stable standard id, or ``None`` when nothing matches exactly.
