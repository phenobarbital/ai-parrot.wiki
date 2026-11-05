# parrot.eval.judge.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/eval/judge/models.py)

Rubric / verdict models and the deterministic judge cache key (FEAT-652, Module 4).

## Class `JudgeCriterion`

One yes/no question the judge answers about an answer.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `question` | `str` |  |  |

## Class `JudgeVerdict`

Per-criterion booleans plus a short rationale.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `criteria` | `dict[str, bool]` |  |  |
| `rationale` | `str` | `''` |  |

## Attribute `PROMPT_VERSION`

## Class `Rubric`

Versioned list of criteria; ``pass_threshold`` is the fraction that must be True.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `version` | `str` |  |  |
| `criteria` | `list[JudgeCriterion]` |  |  |
| `pass_threshold` | `float` | `1.0` |  |

## Function `judge_cache_key`

sha256 hex of the canonical JSON of everything that determines a verdict (never the verdict itself).

`judge_cache_key(*, judge_model: str, rubric: Rubric, question: str, expected: Any, answer: str, prompt_version: str = PROMPT_VERSION) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `judge_model` | `str` |  |  |
| `rubric` | `Rubric` |  |  |
| `question` | `str` |  |  |
| `expected` | `Any` |  |  |
| `answer` | `str` |  |  |
| `prompt_version` | `str` | `PROMPT_VERSION` |  |

Returns: `str`
