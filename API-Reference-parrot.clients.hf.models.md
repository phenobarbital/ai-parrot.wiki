# parrot.clients.hf.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-client-hf/src/parrot/clients/hf/models.py)

HuggingFace transformers model catalogue (FEAT-523 folder convention,
TASK-2845).

``TransformersModel`` relocated byte-identical from ``clients/hf.py:27``.
Pure data — no I/O, no imports from ``client.py``.

## Class `TransformersModel`

Enum for supported transformer models.
