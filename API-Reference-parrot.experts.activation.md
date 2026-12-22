# parrot.experts.activation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/experts/activation.py)

Attribution scope for an expert activation (FEAT-778 M3, G8).

## Alias `ExpertAgent`

Re-exported from [`parrot.experts.agent.ExpertAgent`](API-Reference-parrot.experts.agent).

## Function `activate_expert`

Bind agent identity and usage attribution to an expert; restored on exit (AC12).

`activate_expert(expert: 'ExpertAgent', *, run_id: str | None, stage: str | None, mode: str | None = None) -> AsyncIterator['ExpertAgent']`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expert` | `'ExpertAgent'` |  | The expert being activated. |
| `run_id` | `str \| None` |  | Run identifier for usage attribution. |
| `stage` | `str \| None` |  | Stage name; the seat becomes ``<stage>.<expert>`` (or just the expert name). |
| `mode` | `str \| None` | `None` | Expert dispatch mode for trace attribution. |

Returns: `AsyncIterator['ExpertAgent']`

## Alias `agent_identity`

Re-exported from [`parrot.observability.context.agent_identity`](API-Reference-parrot.observability.context).

## Alias `usage_attribution`

Re-exported from [`parrot.observability.context.usage_attribution`](API-Reference-parrot.observability.context).
