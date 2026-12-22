# parrot.embeddings.matryoshka

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/embeddings/matryoshka.py)

Matryoshka Representation Learning (MRL) truncation configuration.

This module provides the operator-facing Pydantic model for the ``matryoshka``
sub-dict inside ``vector_store_config['embedding_model']``, plus a
configure-time validator that rejects unsupported truncation dimensions before
any embedding work is performed.

Usage example::

    from parrot.embeddings.matryoshka import MatryoshkaConfig, validate_against_catalog

    cfg = MatryoshkaConfig(enabled=True, dimension=512)
    validate_against_catalog(cfg, "nomic-ai/nomic-embed-text-v1.5")  # passes silently

Shape inside ``vector_store_config``::

    {
        "embedding_model": {
            "model_name": "nomic-ai/nomic-embed-text-v1.5",
            "model_type": "huggingface",
            "matryoshka": {
                "enabled": true,
                "dimension": 512
            }
        }
    }

## Alias `ConfigError`

Re-exported from [`parrot.exceptions.ConfigError`](API-Reference-parrot.exceptions).

## Alias `EMBEDDING_MODELS`

Re-exported from [`parrot.embeddings.catalog.EMBEDDING_MODELS`](API-Reference-parrot.embeddings.catalog).

## Class `MatryoshkaConfig`

Operator-supplied Matryoshka truncation configuration.

Shape::

    {"enabled": True, "dimension": 512}

Validation lives in :func:`validate_against_catalog`, which checks that
the chosen ``dimension`` is in the model's ``matryoshka_dimensions`` list.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `False` | When ``True``, truncation is active and ``dimension`` is required.  Defaults to ``False`` (no truncation). |
| `dimension` | `Optional[int]` | `None` | Target truncation dimension.  Must be a positive integer and must appear in the catalog's ``matryoshka_dimensions`` list for the requested model.  Required when ``enabled`` is ``True``. |

## Function `validate_against_catalog`

Raise ``ConfigError`` if ``cfg`` is not satisfiable for ``model_name``.

Reads ``EMBEDDING_MODELS`` to find the model entry, then checks:

1. The entry exists in the catalog.
2. The entry declares a non-empty ``matryoshka_dimensions`` list.
3. ``cfg.dimension`` is in that list.

When ``cfg.enabled`` is ``False``, the function returns ``None``
immediately — no catalog lookup is performed. This preserves backward
compatibility for bots that do not opt in to truncation.

`validate_against_catalog(cfg: MatryoshkaConfig, model_name: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `MatryoshkaConfig` |  | Parsed ``MatryoshkaConfig`` instance. |
| `model_name` | `str` |  | Canonical model identifier (e.g. ``"nomic-ai/nomic-embed-text-v1.5"``). |

Returns: `None` — ``None`` on success.

Raises:

- `ConfigError` — When Matryoshka is enabled but the model is not in the
catalog, the model entry has no ``matryoshka_dimensions``, or
``cfg.dimension`` is not in the allowed list.
