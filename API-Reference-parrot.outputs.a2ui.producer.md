# parrot.outputs.a2ui.producer

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/producer.py)

LLM envelope producer with a catalog-validate-retry loop (Module 9, D1b).

The LLM produces A2UI envelopes only for freeform DISPLAY UI. This module wraps the
existing ``client.ask(..., structured_output=StructuredOutputConfig(output_type=CreateSurface))``
machinery — which silently degrades to raw text on a Pydantic ``ValidationError`` — with
a bounded catalog-validate-retry loop: validate against the catalog allowlist (LLM
origin, so ``requires_actions`` components are rejected — D10b), re-prompt with the
validation-error context on failure, and after the budget is exhausted **degrade to plain
text — never raw passthrough** (G1 survives the failure path).

The ``CreateSurface`` fed to ``structured_output`` and validated against the catalog is
the A2UI **v1.0** wire model (:mod:`parrot.outputs.a2ui.models`, spec FEAT-470 §2); the
system prompt's :func:`~parrot.outputs.a2ui.catalog.catalog_instructions` covers BOTH the
official Basic Catalog (18 primitives) and the Parrot catalog (which ``$ref``-includes it)
— this module imports both catalog packages for their registration side effect (see
``generate_envelope``) so the instructions are complete regardless of import order
elsewhere in the process.

Retry budget: SPK-3 (TASK-1727) recommended **3 attempts** (1 initial + 2 retries),
grounded in the ``OutputFormatter`` ``max_retries=2`` precedent; live validity numbers
were not obtainable in the spike environment, so this is the documented default.

One-way import rule (G8): no module-level import of LLM clients/agents/DatasetManager —
the ``client`` arrives as a call argument (typed loosely / via ``TYPE_CHECKING``).

## Attribute `DEFAULT_MAX_ATTEMPTS`

## Class `ProducerResult`

Outcome of :func:`generate_envelope`.

On success ``envelope`` is set and ``degraded`` is ``False``. On failure the invalid
envelope is discarded (G1) and ``text`` carries the plain-text degradation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `CreateSurface \| None` | `None` | The validated ``CreateSurface`` (``None`` when degraded). |
| `text` | `str \| None` | `None` | Plain-text degradation (``None`` on success). |
| `degraded` | `bool` | `False` | Whether the producer fell back to text. |
| `failure_reason` | `str \| None` | `None` | Machine-readable reason when degraded. |
| `attempts` | `int` | `0` | Number of ``ask()`` attempts made. |
| `warnings` | `list[dict[str, Any]]` |  | Cosmetic findings stripped from the accepted envelope (FEAT-950 D18), each ``{code, component, path, prop, action}``; empty when nothing was stripped. |

## Function `generate_envelope`

Produce a catalog-valid display ``CreateSurface`` via a bounded retry loop.

`generate_envelope(client: AbstractClient, prompt: str, *, catalog: str | None = None, max_attempts: int = DEFAULT_MAX_ATTEMPTS, model: str = '', system_prompt: str | None = None) -> ProducerResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `AbstractClient` |  | An ``AbstractClient`` exposing ``async ask(...)`` (passed in — not imported). |
| `prompt` | `str` |  | The display-UI request. |
| `catalog` | `str \| None` | `None` | Optional surface ``catalogId`` override, forwarded to :func:`~parrot.outputs.a2ui.catalog.validate_envelope` as ``surface_catalog_id`` (v1.0 catalog resolution, spec §2 G2). When omitted, resolution falls back to each component's own ``catalogId`` (the structured-output ``CreateSurface`` the LLM returns normally carries its own ``catalogId`` already). ALSO scopes the system prompt's catalog instructions (FEAT-529 Module 0): when given, only that catalog's components/header are listed; when omitted, every registered catalog is (today's behavior, unchanged). |
| `max_attempts` | `int` | `DEFAULT_MAX_ATTEMPTS` | Total ``ask()`` attempts (default from SPK-3: 3). |
| `model` | `str` | `''` | Model id forwarded to ``client.ask``. |
| `system_prompt` | `str \| None` | `None` | Optional base system prompt; the catalog instructions are appended. |

Returns: `ProducerResult` — class:`ProducerResult` — either a validated envelope or a plain-text degradation.
