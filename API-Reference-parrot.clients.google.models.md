# parrot.clients.google.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-client-google/src/parrot/clients/google/models.py)

Google provider model catalogue (FEAT-523 folder convention).

``GoogleModel`` and ``VertexAIModel`` relocated byte-identical from
``parrot/models/google.py`` (TASK-2841). Pure data — no I/O, no imports
from ``client.py``.

## Class `Gemini4Model`

Active Gemini 4.x model catalogue (excludes deprecated gemini-4-argon).

## Class `GoogleModel`

Enum for Google AI models.

## Class `ManagedAgent`

Google-hosted managed agent identifiers for the Interactions API.

## Class `VertexAIModel`

Enum for Vertex AI models.

Note: Gemini 3.x/4.x models require location='global' on Vertex AI.
Preview models additionally require api_version='v1beta1'.
