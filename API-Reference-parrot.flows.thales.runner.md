# parrot.flows.thales.runner

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/thales/runner.py)

ThalesRunner — public Python API for the "Thales" research flow (FEAT-425 Module 5).

Two-phase execution (spec §2): phase 1 runs the planner standalone (its
output — the angle count — determines phase 2's graph shape); phase 2
assembles the run's ``AgentsFlow`` (see ``definition.py`` for why this is
programmatic rather than ``FlowDefinition``-driven) and executes it with
``checkpoint=True`` (FEAT-399). Owns persistence: every artifact through
``ArtifactStore``, mirrored to ``output_dir``, indexed in ``manifest.json``,
and aggregated into ``ThalesResult``.

## Alias `Artifact`

Re-exported from [`parrot.storage.models.Artifact`](API-Reference-parrot.storage.models).

## Alias `ArtifactRef`

Re-exported from [`parrot.flows.thales.models.ArtifactRef`](API-Reference-parrot.flows.thales.models).

## Alias `ArtifactStore`

Re-exported from [`parrot.storage.artifacts.ArtifactStore`](API-Reference-parrot.storage.artifacts).

## Alias `ArtifactType`

Re-exported from [`parrot.storage.models.ArtifactType`](API-Reference-parrot.storage.models).

## Alias `Bibliography`

Re-exported from [`parrot.flows.thales.models.Bibliography`](API-Reference-parrot.flows.thales.models).

## Alias `DEFAULT_DEEP_RESEARCH_LLM`

Re-exported from [`parrot.flows.thales.factories.DEFAULT_DEEP_RESEARCH_LLM`](API-Reference-parrot.flows.thales.factories).

## Alias `DROPPED_DECK_SENTINEL`

Re-exported from [`parrot.flows.thales.nodes.deck_builder.DROPPED_DECK_SENTINEL`](API-Reference-parrot.flows.thales.nodes.deck_builder).

## Alias `FlowContext`

Re-exported from [`parrot.bots.flows.core.context.FlowContext`](API-Reference-parrot.bots.flows.core.context).

## Alias `InfographicToolkit`

Re-exported from [`parrot.tools.infographic_toolkit.InfographicToolkit`](API-Reference-parrot.tools.infographic_toolkit).

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Alias `PlannerNode`

Re-exported from [`parrot.flows.thales.nodes.PlannerNode`](API-Reference-parrot.flows.thales.nodes).

## Alias `ResearchAngle`

Re-exported from [`parrot.flows.thales.models.ResearchAngle`](API-Reference-parrot.flows.thales.models).

## Alias `ResearchDeck`

Re-exported from [`parrot.flows.thales.models.ResearchDeck`](API-Reference-parrot.flows.thales.models).

## Alias `ThalesConfig`

Re-exported from [`parrot.flows.thales.models.ThalesConfig`](API-Reference-parrot.flows.thales.models).

## Alias `ThalesNodeDeps`

Re-exported from [`parrot.flows.thales.definition.ThalesNodeDeps`](API-Reference-parrot.flows.thales.definition).

## Alias `ThalesResult`

Re-exported from [`parrot.flows.thales.models.ThalesResult`](API-Reference-parrot.flows.thales.models).

## Class `ThalesRunner`

Public Python API for one "Thales" research run.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `thesis` | `str` |  | The thesis statement to research. |
| `num_decks` | `int` | `10` | Minimum number of research angles/decks (``ThalesConfig`` enforces ``ge=10``, no upper cap). |
| `sources` | `Optional[List[str]]` | `None` | Research sources to enable. Defaults to ``["web", "deep_research", "arxiv"]``. |
| `output_dir` | `Optional[Path]` | `None` | Optional filesystem directory to mirror every artifact (deck JSON, slide HTML, final document, manifest.json) into. |
| `artifact_store` | `Optional[ArtifactStore]` | `None` | Optional ``ArtifactStore`` for persistence + public URLs. When ``None``, persistence is skipped (refs carry no ``artifact_id``/``url``) — only ``output_dir`` mirroring and the in-memory ``ThalesResult`` remain available. |
| `llm` | `Optional[str]` | `None` | ``"provider:model"`` string for the planner/slide-spec/deep- research client. Defaults to Google (spec §2). |
| `infographic_toolkit` | `Optional[InfographicToolkit]` | `None` | Optional pre-configured ``InfographicToolkit`` (with its templates already registered). When ``None``, the infographic step degrades to ``None`` (spec: infographic is ``Optional`` on ``ThalesResult``). |
| `infographic_template` | `str` | `'crew_report'` | Template name to pass to ``InfographicToolkit.render_template``. |
| `user_id` | `str` | `'thales'` | Owning user identifier for persistence. |
| `agent_id` | `str` | `'thales'` | Agent identifier for persistence. |
| `session_id` | `Optional[str]` | `None` | Session identifier for persistence (defaults to a fresh UUID). |
| `per_node_timeout` | `Optional[float]` | `None` | Optional per-research-node timeout, in seconds. |
| `max_paragraphs_per_finding` | `int` | `6` | Cap on extracted paragraphs per finding. |
| `**kwargs` | `Any` | `{}` |  |

### Method `ThalesRunner.add_progress_listener`

Register a callback forwarded every ``AgentsFlow`` node event.

`add_progress_listener(callback: Callable[[str, str, Dict[str, Any]], Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `Callable[[str, str, Dict[str, Any]], Any]` |  | Sync or async callable ``(event, node_id, info)``, same contract as ``AgentsFlow.add_node_event_listener``. |

### Method `ThalesRunner.run`

Run the full two-phase Thales pipeline.

`run() -> ThalesResult`

Returns: `ThalesResult` — The aggregated ``ThalesResult``.

Raises:

- `RuntimeError` — When every research angle's deck was dropped
(all sources failed for every angle).

## Alias `assemble_thales_flow`

Re-exported from [`parrot.flows.thales.definition.assemble_thales_flow`](API-Reference-parrot.flows.thales.definition).
