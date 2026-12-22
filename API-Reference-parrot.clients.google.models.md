# parrot.clients.google.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-client-google/src/parrot/clients/google/models.py)

Google provider model catalogue (FEAT-523 folder convention).

``GoogleModel`` and ``VertexAIModel`` relocated byte-identical from
``parrot/models/google.py`` (TASK-2841). Pure data — no I/O, no imports
from ``client.py``.

## Attribute `DEPRECATED_MODEL_WARNINGS`

Type: `Dict[str, str]`

## Class `Gemini4Model`

Active Gemini 4.x model catalogue (excludes deprecated gemini-4-argon).

## Class `GoogleModel`

Enum for Google AI models.

## Class `ManagedAgent`

Google-hosted managed agent identifiers for the Interactions API.

## Attribute `OBSOLETE_MODEL_ALIASES`

Type: `Dict[str, str]`

## Class `VertexAIModel`

Enum for Vertex AI models.

Note: Gemini 3.x/4.x models require location='global' on Vertex AI.
Preview models additionally require api_version='v1beta1'.

## Function `resolve_model_alias`

Resolve an obsolete Gemini model ID to its active GA replacement.

`resolve_model_alias(model: Any) -> Tuple[str, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Any` |  | Model identifier string, ``GoogleModel`` enum member, or ``None``. |

Returns: `Tuple[str, Optional[str]]` — Tuple of ``(resolved_model, original_if_remapped)``. When ``model`` is not in :data:`OBSOLETE_MODEL_ALIASES`, ``original_if_remapped`` is ``None``.
