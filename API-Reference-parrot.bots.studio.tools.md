# parrot.bots.studio.tools

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/bots/studio/tools/__init__.py)

AgentStudio meta-agent tools (FEAT-467 TASK-2521).

Every MUTATING tool is HITL-gated (``requires_confirmation=True`` — FEAT-235
``ConfirmationGuard``) and constrained by construction to write ONLY:

- ``AGENTS_DIR/_drafts/`` (via ``save_agent_draft``) — the TASK-2513 draft
  pipeline; a draft only ever becomes live code through its own explicit
  ``POST .../activate`` endpoint, never from this agent directly.
- ``AGENTS_DIR/<agent>/{identity,kb,skills}/`` (via ``write_identity_file``/
  ``write_kb_file``/``write_skill_file``) — the TASK-2514 sandboxed asset
  directories.
- The registry's own YAML factory path (via ``create_yaml_agent``, reusing
  ``parrot.bots.factory.tools.finalize.finalize_agent_registration`` —
  the SAME function ``AgentFactoryOrchestrator`` calls).
- The shared skills catalog (via ``publish_skill_to_catalog`` — TASK-2515).

No tool accepts a raw filesystem path; every write target is built
internally from a caller-supplied ``agent_name``/``filename`` and validated
through the same sandboxing (``resolve_safe_path``) and per-kind filename
rules the Studio HTTP handlers use. There is NO tool capable of writing a
``.py`` module directly into ``AGENTS_DIR`` itself.

Package-layering note: this package lives in the CORE ``ai-parrot``
distribution, but several validation/persistence helpers it reuses (to
avoid duplicating logic — see each tool's docstring) live in the
``ai-parrot-server`` satellite (``parrot.handlers.studio.*``). Those are
imported LAZILY, function-body-local, mirroring the existing
``parrot.knowledge.graphindex.factory`` precedent of a core module
lazily importing from a satellite distribution only when the specific
feature is actually invoked (AgentStudio is a server-side-only surface;
core never imports ``ai-parrot-server`` at module-import time).

Layout: ``_context`` (shared helpers), ``drafts``, ``agents``, ``assets``,
``catalog``, ``introspection``. ``AGENTS_DIR`` and ``current_context`` are
re-exported here and the submodules read them from THIS package at call time,
so patching ``parrot.bots.studio.tools.<name>`` keeps taking effect.

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Function `build_studio_tools`

Return every AgentStudio meta-agent tool (FEAT-467 TASK-2521).

``declarative_only`` (tenant partitions, FEAT-621 X11) drops ``save_agent_draft`` (Python source) and adds
``save_agent_bundle`` (declarative drafts).

`build_studio_tools(*, declarative_only: bool = False) -> list`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `declarative_only` | `bool` | `False` |  |

Returns: `list`

## Alias `create_yaml_agent`

Re-exported from [`parrot.bots.studio.tools.agents.create_yaml_agent`](API-Reference-parrot.bots.studio.tools.agents).

## Alias `current_context`

Re-exported from [`parrot.utils.helpers.current_context`](API-Reference-parrot.utils.helpers).

## Alias `list_agent_base_classes`

Re-exported from [`parrot.bots.studio.tools.introspection.list_agent_base_classes`](API-Reference-parrot.bots.studio.tools.introspection).

## Alias `list_available_tools`

Re-exported from [`parrot.bots.studio.tools.introspection.list_available_tools`](API-Reference-parrot.bots.studio.tools.introspection).

## Alias `list_existing_agents`

Re-exported from [`parrot.bots.studio.tools.introspection.list_existing_agents`](API-Reference-parrot.bots.studio.tools.introspection).

## Alias `publish_skill_to_catalog`

Re-exported from [`parrot.bots.studio.tools.catalog.publish_skill_to_catalog`](API-Reference-parrot.bots.studio.tools.catalog).

## Alias `save_agent_bundle`

Re-exported from [`parrot.bots.studio.tools.drafts.save_agent_bundle`](API-Reference-parrot.bots.studio.tools.drafts).

## Alias `save_agent_draft`

Re-exported from [`parrot.bots.studio.tools.drafts.save_agent_draft`](API-Reference-parrot.bots.studio.tools.drafts).

## Alias `write_identity_file`

Re-exported from [`parrot.bots.studio.tools.assets.write_identity_file`](API-Reference-parrot.bots.studio.tools.assets).

## Alias `write_kb_file`

Re-exported from [`parrot.bots.studio.tools.assets.write_kb_file`](API-Reference-parrot.bots.studio.tools.assets).

## Alias `write_skill_file`

Re-exported from [`parrot.bots.studio.tools.assets.write_skill_file`](API-Reference-parrot.bots.studio.tools.assets).
