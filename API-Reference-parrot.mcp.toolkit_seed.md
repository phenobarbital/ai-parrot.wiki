# parrot.mcp.toolkit_seed

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/mcp/toolkit_seed.py)

Seed `.parrot/mcp-toolkits.yaml` from packaged toolkit templates (FEAT-556, spec §3 M1).

## Attribute `REPO_ROOT_PLACEHOLDER`

Type: `str`

## Class `SeedResult`

Outcome of one seeding run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `created_file` | `bool` | `False` |  |
| `added` | `list[str]` |  |  |
| `skipped` | `list[str]` |  |  |
| `unknown` | `list[str]` |  |  |
| `drift` | `dict[str, list[str]]` |  |  |

## Attribute `TEMPLATE_DIR`

Type: `str`

## Attribute `TEMPLATE_PACKAGE`

Type: `str`

## Class `ToolkitTemplate`

One packaged `.parrot/mcp-toolkits.yaml` section, ready to render.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `body` | `str` |  |  |
| `requires_llm` | `bool` | `False` |  |
| `summary` | `str` | `''` |  |
| `requires_dist` | `tuple[str, ...]` | `()` |  |
| `requires_pip` | `tuple[str, ...]` | `()` |  |
| `post_install` | `tuple[str, ...]` | `()` |  |
| `requires_env` | `tuple[str, ...]` | `()` |  |

## Function `available_templates`

Return the packaged template names (file stems), sorted.

`available_templates() -> tuple[str, ...]`

Returns: `tuple[str, ...]`

## Function `load_template`

Read one packaged template.

`load_template(name: str) -> ToolkitTemplate`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `ToolkitTemplate`

Raises:

- `KeyError` — no template named `name` ships with this wheel.

## Attribute `logger`

## Function `preflight_seed`

Validate a seeding request BEFORE anything is written.

`preflight_seed(root: Path, names: Sequence[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `names` | `Sequence[str]` |  |  |

Raises:

- `ValueError` — any name has no packaged template (all-or-nothing — the
pre-FEAT-570 behavior seeded the valid names anyway), or an existing
`.parrot/mcp-toolkits.yaml` cannot be parsed (the pre-FEAT-570
behavior swallowed this and appended to the malformed file).

## Function `remove_section`

Delete one section and its leading comment block; atomic replace.

`remove_section(root: Path, name: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `name` | `str` |  |  |

Returns: `bool` — False when the section is absent; True when the file was rewritten.

## Function `seed_agent_sections`

Create/extend `<root>/.parrot/mcp-toolkits.yaml` with one AgentToolkit section per item (FEAT-877).

`seed_agent_sections(root: Path, agents: Mapping[str, str]) -> SeedResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Project root. |
| `agents` | `Mapping[str, str]` |  | Section name (``agent-<slug>``) to registry agent name. |

Returns: `SeedResult` — SeedResult naming the added and skipped (already installed) sections.

Raises:

- `ValueError` — An existing section of that name serves another agent or class, the
existing file is malformed, or the written file fails to re-load.

## Function `seed_toolkit_sections`

Create/extend `<root>/.parrot/mcp-toolkits.yaml` with the named sections.

Creates the file with a `toolkits:` root when absent; appends only sections
whose key is not already present (an existing section is NEVER rewritten,
but template keys it lacks are reported in `SeedResult.drift`); renders
`REPO_ROOT_PLACEHOLDER` as `root`. The whole request is validated by
`preflight_seed` before anything is written, the new text is assembled in
memory, and the file is replaced with one atomic write — a failure anywhere
leaves the original file byte-identical. Re-loads the result with
`load_toolkits_config(root)` and raises if what it just wrote does not parse.

`seed_toolkit_sections(root: Path, names: Sequence[str]) -> SeedResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `names` | `Sequence[str]` |  |  |

Returns: `SeedResult` — SeedResult naming what was created, added and skipped (`unknown` is always empty now — an unknown name fails `preflight_seed` before this point).

Raises:

- `ValueError` — any name has no packaged template, the existing file is
malformed, or the rendered result fails to re-load.

## Function `set_section_enabled`

Flip (or insert) `enabled:` for one section, preserving comments and formatting.

Lexical edit + atomic replace — never `yaml.safe_dump` of a parsed model, which
would discard every operator comment (no round-trip parser is declared).

`set_section_enabled(root: Path, name: str, enabled: bool) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  |  |
| `name` | `str` |  |  |
| `enabled` | `bool` |  |  |

Returns: `bool` — False when the section is absent; True when the file was rewritten.

## Function `template_drift`

Report template keys an existing `.parrot/mcp-toolkits.yaml` section lacks.

Sections are seeded once and never rewritten, so keys a template gains in a
later release (e.g. `kwargs.complexity` for `sdd-coder`) never reach an
already-seeded file. This surfaces them so the operator can copy them in.

`template_drift(root: Path, name: str) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Project root containing `.parrot/mcp-toolkits.yaml`. |
| `name` | `str` |  | Template / section name. |

Returns: `list[str]` — Dotted template keys missing from the on-disk section; empty when the section, the file or the template cannot be parsed.
