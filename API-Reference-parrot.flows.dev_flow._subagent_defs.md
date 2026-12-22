# parrot.flows.dev_flow._subagent_defs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_flow/_subagent_defs.py)

Loader for SDD subagent definitions used by the dev-flow dispatcher.

The dev-flow owns its own prompt set — it deliberately does NOT extend
``dev_loop._subagent_defs``'s name set (spec §3 Module 3), so the ops flow
and the development flow can evolve their prompts independently:

* ``sdd-ideation`` — turns a natural-language request into a committed SDD
  document (FEAT-412). **Dual-mode**: the dispatch payload's ``mode`` field
  selects a full ``.brainstorm.md`` (intent ``new_feature``) or a light
  ``.proposal.md`` (intent ``enhancement``). Resolves Open Questions with
  the human across bounded rounds and emits one ``IdeationOutput`` JSON.

Everything downstream of ideation (``sdd-planner``, ``sdd-worker``,
``sdd-qa``, ``sdd-codereview``, ``sdd-feedback``, …) is dispatched by the
reused ``dev_loop`` nodes and therefore loaded by ``dev_loop``'s own
loader — not this one.

:func:`load_subagent_definition` reads the packaged SDD asset at
``parrot/sdd/_assets/claude/agents/<name>.md`` (FEAT-633 C2), generated
from ``.claude/agents/sdd-ideation.md`` by
``scripts/sdd/check_asset_sync.py --write``. It is the only copy of the
prompt and keeps working when ``ai-parrot`` is installed as a wheel
outside the repo.

## Function `load_subagent_definition`

Return the system-prompt body of a dev-flow SDD subagent.

`load_subagent_definition(name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Currently only ``"sdd-ideation"``. |

Returns: `str` — The Markdown body of the subagent definition with the YAML frontmatter stripped, suitable for use as a plain ``system_prompt`` when constructing a programmatic ``AgentDefinition``.

Raises:

- `ValueError` — If ``name`` is not a known dev-flow subagent.
- `FileNotFoundError` — If the package-bundled data file is missing
(indicates a packaging error).
