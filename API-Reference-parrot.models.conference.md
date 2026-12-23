# parrot.models.conference

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/models/conference.py)

Data models for multi-party conferencing (FEAT-223).

These Pydantic v2 models are the typed contract for the OrchestratorAgent's
deterministic conferencing mode:

- :class:`PeerVote` — a single agent's structured vote after seeing the
  anonymized answers of its peers.
- :class:`ConferenceRound` — the state of one cross-pollination + vote round.
- :class:`ConferenceResult` — the aggregated outcome of a conference.

The ``label_to_agent`` mapping on :class:`ConferenceRound` is an internal
bookkeeping structure: it correlates anonymous labels (``A``/``B``/``C``...)
back to the agent that produced each answer. It MUST NEVER be serialized into
a prompt shown to an LLM, to avoid reintroducing authority bias.

## Class `ConferenceResult`

Aggregated outcome of a multi-party conference.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `winner_agent` | `str` |  | Name of the agent whose answer won the final round. |
| `final_answer` | `str` |  | The winning agent's revised answer. |
| `confidence_score` | `float` |  | Aggregated confidence score of the winner. |
| `rounds` | `List[ConferenceRound]` |  | Full audit trail of every conference round. |
| `vote_breakdown` | `Dict[str, float]` |  | Label/agent -> accumulated confidence of the final round. |
| `converged` | `bool` |  | Whether the conference converged before max_rounds. |

## Class `ConferenceRound`

State of one cross-pollination + vote round.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `round_index` | `int` |  | 1-based index of this round within the conference. |
| `answers` | `Dict[str, str]` |  | Anonymous label -> answer text for this round. |
| `label_to_agent` | `Dict[str, str]` |  | Anonymous label -> agent name. Internal mapping; NEVER exposed to the LLM. |
| `votes` | `Dict[str, PeerVote]` |  | Agent name -> the vote that agent cast this round. |

## Class `PeerVote`

Structured vote of an agent after seeing the anonymous peer answers.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `chosen_label` | `str` |  | Anonymous label (A, B, C...) of the answer the agent keeps. May be the agent's own answer. |
| `revised_answer` | `str` |  | Agent's final answer (it may keep its own or adopt another's). |
| `confidence` | `float` |  | Agent's confidence in its choice, 0-100. |
| `rationale` | `str` |  | Brief justification of the choice. |
