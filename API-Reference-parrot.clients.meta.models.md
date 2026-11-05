# parrot.clients.meta.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-client-meta/src/parrot/clients/meta/models.py)

Meta Model API data models for AI-Parrot.

Model enums and capability constants for Meta Model API
(https://api.meta.ai/v1). No Pydantic wrappers are needed — Meta's
Chat Completions response shape matches OpenAI's and is already covered
by the existing AIMessage / CompletionUsage models.

.. warning::
    Contributor-tier models (see ``CONTRIBUTOR_MODELS``) grant Meta
    permission to train on prompts and completions. They MUST NEVER be
    used as a library default — reserve them for synthetic end-to-end
    test prompts only.

## Attribute `CONTEXT_WINDOW`

Type: `int`

## Attribute `CONTRIBUTOR_MODELS`

Type: `frozenset[str]`

## Attribute `IMAGE_MODELS`

Type: `frozenset[str]`

## Class `MetaModel`

Meta Model API model identifiers.

String-valued enum so members interchange with raw model strings
in OpenAI SDK calls (e.g. ``model=MetaModel.MUSE_SPARK_1_3.value``
or simply ``model=MetaModel.MUSE_SPARK_1_3`` since the class
inherits from ``str``).

Verified live against ``GET /v1/models`` on 2026-09-04 (finding
F013 of the FEAT-526 research audit). Do not add, rename, or
"correct" any of these ids without a fresh live verification.

## Attribute `SPARK_MODELS`

Type: `frozenset[str]`

## Attribute `TRANSCRIBE_MODELS`

Type: `frozenset[str]`
