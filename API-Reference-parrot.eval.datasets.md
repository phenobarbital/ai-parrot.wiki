# parrot.eval.datasets

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/eval/datasets.py)

Dataset loaders for the Generic Agent Evaluation Harness.

FEAT-217 — Module 8.

A distinct ``DatasetLoader`` ABC is used instead of ``AbstractLoader``
(which produces ``List[Document]`` — wrong contract for eval tasks; see
spec §1 Non-Goals).

Provided implementations:
- ``JSONLDatasetLoader`` — one JSON object per line → ``EvalTask``.
- ``YAMLDatasetLoader`` — YAML doc with ``name`` + ``tasks: [...]``.
- ``HFDatasetLoader`` — stub; raises ``NotImplementedError`` (HF ingest
  is out of scope for this feature).

## Class `DatasetLoader`

Abstract loader that reads a benchmark file into an ``EvalDataset``.

The real ``AbstractLoader`` (``parrot.loaders``) is not reused because
it returns ``List[Document]`` — a contract that does not fit eval tasks
(spec §1 Non-Goals).

### Method `DatasetLoader.load`

Load *source* into an ``EvalDataset``.

`load(source: str) -> EvalDataset`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | File path or URL for the dataset. |

Returns: `EvalDataset` — Validated ``EvalDataset`` with all tasks.

Raises:

- `FileNotFoundError` — If *source* does not exist.
- `pydantic.ValidationError` — If a record cannot be validated as
``EvalTask``.

## Alias `EvalDataset`

Re-exported from [`parrot.eval.models.EvalDataset`](API-Reference-parrot.eval.models).

## Alias `EvalTask`

Re-exported from [`parrot.eval.models.EvalTask`](API-Reference-parrot.eval.models).

## Class `HFDatasetLoader`

Reserved stub for Hugging Face dataset ingest.

Full HF ingest (SWE-bench, τ-bench) is out of scope for this feature
(spec §1 Non-Goals, §7 deps table).  Install ``datasets`` from HF and
implement a subclass when needed.

### Method `HFDatasetLoader.load`

Not implemented — raises ``NotImplementedError``.

`load(source: str) -> EvalDataset`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | Ignored. |

Returns: `EvalDataset`

Raises:

- `NotImplementedError` — Always.

## Class `JSONLDatasetLoader`

Load an ``EvalDataset`` from a JSONL file.

Each non-empty line must be a JSON object that validates as an
``EvalTask``.  The dataset name defaults to the filename stem.

Malformed records raise ``pydantic.ValidationError`` immediately —
no silent skipping.

### Method `JSONLDatasetLoader.load`

Load *source* (a JSONL file path) into an ``EvalDataset``.

`load(source: str) -> EvalDataset`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | Path to the ``.jsonl`` file. |

Returns: `EvalDataset` — ``EvalDataset`` with all validated tasks.

Raises:

- `FileNotFoundError` — If the file does not exist.
- `pydantic.ValidationError` — On a malformed record.

## Class `YAMLDatasetLoader`

Load an ``EvalDataset`` from a YAML file.

Expected structure::

    name: my-dataset
    tasks:
      - task_id: t1
        inputs:
          query: "Do X"
        expected:
          goal_state: {}

The ``name`` field defaults to the filename stem if absent.
Each entry under ``tasks`` is validated as an ``EvalTask``.

### Method `YAMLDatasetLoader.load`

Load *source* (a YAML file path) into an ``EvalDataset``.

`load(source: str) -> EvalDataset`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str` |  | Path to the ``.yaml`` / ``.yml`` file. |

Returns: `EvalDataset` — ``EvalDataset`` with all validated tasks.

Raises:

- `FileNotFoundError` — If the file does not exist.
- `ValueError` — If the YAML does not have a ``tasks`` list.
- `pydantic.ValidationError` — On a malformed task record.

## Attribute `logger`
