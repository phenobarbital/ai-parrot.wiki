# parrot.interagent.provenance

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/interagent/provenance.py)

Provenance carried by every artifact handle.

## Class `HandleProvenance`

Describe who produced artifact bytes and under which contract and policy.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `serving_agent` | `str` |  |  |
| `cap_id` | `str` |  |  |
| `contract_hash` | `str` |  |  |
| `args_digest` | `str` |  |  |
| `policy_applied` | `tuple[str, ...]` | `()` |  |
| `data_classes` | `tuple[str, ...]` | `()` |  |
| `backing` | `Literal['deterministic', 'llm_backed']` |  |  |
| `produced_at` | `datetime` |  |  |
| `trace_id` | `str` |  |  |
| `derived_from` | `tuple[str, ...]` |  |  |
