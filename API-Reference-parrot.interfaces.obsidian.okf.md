# parrot.interfaces.obsidian.okf

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/interfaces/obsidian/okf.py)

OKF (Open Knowledge Format) metadata inside Obsidian note frontmatter.

Design (Phase D of the Obsidian integration): Obsidian owns the top-level
frontmatter namespace (``tags``, ``aliases``, ``cssclasses``, user keys) —
those keys round-trip untouched. OKF owns exactly ONE top-level key,
``okf``, whose subtree mirrors :class:`ConceptFrontmatter` field order and
is always regenerated wholesale by the single sanctioned writer
(:func:`apply_okf`), reusing the serialization discipline of
``parrot.knowledge.okf.frontmatter`` (fixed field order, sorted tags,
``sort_keys=False``, optional ``source`` omitted when None).

Determinism scope: byte-determinism is guaranteed for the ``okf:`` subtree
given the same node dict — whole-file determinism is impossible because
the user owns the native keys around it. Hand-edits to the ``okf`` block
are invalid and are overwritten on the next projection;
:func:`validate_okf` surfaces such drift first.

``relates_to`` targets may be written Obsidian-style (``[[note]]``) —
they are resolved through the shared :class:`VaultIndex` and normalized
to stable note ids (vault-relative path without ``.md``, matching the
FEAT-392 node-ID convention).

## Attribute `OKF_KEY`

## Function `apply_okf`

Return the full new note text with the ``okf`` block (re)projected.

Native frontmatter keys are preserved (values re-serialized, original
key order kept); the ``okf`` mapping is regenerated wholesale and
always emitted last; the markdown body is untouched.

`apply_okf(raw_text: str, node: dict, tree_name: str, mirror_tags: bool = False) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_text` | `str` |  | Current full note text (frontmatter included). |
| `node` | `dict` |  | OKF node dict (``concept_id``, ``title``, ``type``, ``summary``, ``tags``/``categories``, ``relates_to``, ...). |
| `tree_name` | `str` |  | Tree/vault name for the default resource URI. |
| `mirror_tags` | `bool` | `False` | When True, OKF tags are additionally merged into the native ``tags:`` list as ``okf/<tag>`` so Obsidian tag search sees them. |

Returns: `str` — The complete new file text.

## Function `normalize_relates_target`

Normalize a relates_to target, resolving ``[[wikilink]]`` syntax.

`normalize_relates_target(target: str, index: Optional[VaultIndex] = None) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  | A concept id, note path, or ``[[wikilink]]`` string. |
| `index` | `Optional[VaultIndex]` | `None` | Optional vault index for wikilink/path resolution. |

Returns: `Optional[str]` — The stable note id (vault-relative path, no ``.md``) when the target resolves; the verbatim target when no index is given; or ``None`` when an index is given and the target does not resolve.

## Function `project_okf_block`

Deterministic YAML for the ``okf:`` subtree.

`project_okf_block(node: dict, tree_name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict` |  | Node dict with at least ``concept_id`` and ``title`` (same shape ``project_frontmatter`` accepts). |
| `tree_name` | `str` |  | Tree/vault name used for the default resource URI. |

Returns: `str` — A YAML string of the form ``okf:\n  type: ...`` — byte-identical for identical inputs (single-writer determinism guarantee, scoped to this subtree).

## Function `read_okf`

Extract and validate a note's ``okf`` frontmatter block.

`read_okf(note: ObsidianNote) -> Optional[ConceptFrontmatter]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `note` | `ObsidianNote` |  | A parsed Obsidian note. |

Returns: `Optional[ConceptFrontmatter]` — The validated :class:`ConceptFrontmatter`, or ``None`` when the note carries no ``okf`` key.

Raises:

- `ValueError` — If the ``okf`` block exists but is malformed.

## Function `validate_okf`

Lint a note's ``okf`` frontmatter block.

`validate_okf(note: ObsidianNote, index: Optional[VaultIndex] = None) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `note` | `ObsidianNote` |  | Parsed Obsidian note. |
| `index` | `Optional[VaultIndex]` | `None` | Optional vault index — when given, ``relates_to`` targets are checked for resolvability. |

Returns: `list[str]` — Human-readable findings; empty when the block is absent or valid.
