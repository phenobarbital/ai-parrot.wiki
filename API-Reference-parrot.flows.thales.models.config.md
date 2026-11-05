# parrot.flows.thales.models.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/thales/models/config.py)

Run configuration contract for the "Thales" research flow (FEAT-425).

## Class `ThalesConfig`

Configuration for one Thales run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `thesis` | `str` |  | The user-supplied thesis statement to research. |
| `num_decks` | `int` | `10` | Number of research angles/decks to generate. Minimum 10 (resolved in brainstorm) — deliberately has **no upper cap**. |
| `sources` | `list[str]` |  | Research sources to enable per angle. |
| `output_dir` | `Optional[Path]` | `None` | Optional filesystem directory to mirror artifacts into. |
| `per_node_timeout` | `Optional[float]` | `None` | Optional per-research-node timeout, in seconds. |
| `max_paragraphs_per_finding` | `int` | `6` | Cap on extracted paragraphs per finding. |
