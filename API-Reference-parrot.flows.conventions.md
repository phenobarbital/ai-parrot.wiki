# parrot.flows.conventions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/conventions.py)

Project conventions injected into every external ``sdd-coder`` seat (FEAT-553).

Stdlib-only LEAF module: it must never import ``parrot.flows.dev_loop`` (that
package's ``__init__`` eagerly imports every dispatcher, ~2.2 s) so that
``parrot.knowledge.wiki.coding_agents`` and the parity tests stay cheap.

## Attribute `CODER_RULE_NAMES`

Type: `tuple[str, ...]`

## Attribute `CONVENTIONS_PREAMBLE`

Type: `str`

## Attribute `RULES_DIRNAME`

Type: `str`

## Function `load_project_conventions`

Return the coder rule set as ONE Markdown block for prompt injection.

Lookup order per name: ``<cwd>/.agent/rules/<name>.md`` when it exists. When ``cwd`` is given
and the file is missing, the neutral ``_NEUTRAL_RULE`` text (never the package copy, which holds
ai-parrot's own conventions) and one WARNING log. With ``cwd=None``, the package copy.
Frontmatter is stripped; each rule becomes ``## Project rule: <name>\n\n<body>``; blocks
are joined by ``\n\n---\n\n``.

`load_project_conventions(cwd: str | os.PathLike[str] | None = None, *, names: Sequence[str] = CODER_RULE_NAMES) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `str \| os.PathLike[str] \| None` | `None` |  |
| `names` | `Sequence[str]` | `CODER_RULE_NAMES` |  |

Returns: `str`

Raises:

- `ValueError` — ``name`` not in ``CODER_RULE_NAMES``.
- `FileNotFoundError` — the package copy is missing (packaging error; only reachable with ``cwd=None``).
