# parrot.tools.working_memory.tests.conftest

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/tools/working_memory/tests/conftest.py)

Shared fixtures for WorkingMemoryToolkit tests.

## Alias `AnswerMemory`

Re-exported from [`parrot.memory.AnswerMemory`](API-Reference-parrot.memory).

## Alias `WorkingMemoryToolkit`

Re-exported from [`parrot.tools.working_memory.WorkingMemoryToolkit`](API-Reference-parrot.tools.working_memory).

## Function `answer_memory`

Create an in-memory AnswerMemory for testing.

`answer_memory() -> AnswerMemory`

Returns: `AnswerMemory`

## Function `census_df`

Generate a synthetic US Census-style DataFrame.

`census_df() -> pd.DataFrame`

Returns: `pd.DataFrame`

## Function `sales_df`

Generate a synthetic sales DataFrame.

`sales_df() -> pd.DataFrame`

Returns: `pd.DataFrame`

## Function `sample_dict`

A simple nested dict fixture.

`sample_dict() -> dict`

Returns: `dict`

## Function `sample_message`

AIMessage-like object with .content and .role attributes.

`sample_message()`

## Function `sample_text`

A plain-text research finding.

`sample_text() -> str`

Returns: `str`

## Function `toolkit`

Create a WorkingMemoryToolkit with pre-loaded census and sales DataFrames.

`toolkit(census_df: pd.DataFrame, sales_df: pd.DataFrame) -> WorkingMemoryToolkit`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `census_df` | `pd.DataFrame` |  |  |
| `sales_df` | `pd.DataFrame` |  |  |

Returns: `WorkingMemoryToolkit`

## Function `toolkit_with_memory`

Create a WorkingMemoryToolkit wired to an AnswerMemory instance.

`toolkit_with_memory(answer_memory: AnswerMemory) -> WorkingMemoryToolkit`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `answer_memory` | `AnswerMemory` |  |  |

Returns: `WorkingMemoryToolkit`
