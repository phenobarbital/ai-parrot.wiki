# parrot.clients.moonshot.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-client-moonshot/src/parrot/clients/moonshot/models.py)

Moonshot (Kimi) data models for AI-Parrot.

Provides model enums and capability constants for Moonshot's
OpenAI-compatible API (https://api.moonshot.ai/v1). No Pydantic wrappers
are needed — Moonshot's response shape matches the OpenAI Chat Completion
shape and is already covered by existing AIMessage / CompletionUsage models.

## Attribute `ALWAYS_THINKING_MODELS`

Type: `frozenset[str]`

## Attribute `K_SERIES_MODELS`

Type: `frozenset[str]`

## Class `MoonshotModel`

Moonshot (Kimi) model identifiers.

String-valued enum so members interchange with raw model strings
in OpenAI SDK calls (e.g. ``model=MoonshotModel.KIMI_K3.value``
or simply ``model=MoonshotModel.KIMI_K3`` since the class inherits
from ``str``).

All slugs have been verified against the Moonshot API model catalog.

## Attribute `REASONING_EFFORT_MODELS`

Type: `frozenset[str]`

## Attribute `THINKING_DICT_MODELS`

Type: `frozenset[str]`

## Attribute `VISION_MODELS`

Type: `frozenset[str]`
