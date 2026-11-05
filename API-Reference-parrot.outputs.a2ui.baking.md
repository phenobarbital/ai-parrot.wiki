# parrot.outputs.a2ui.baking

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/outputs/a2ui/baking.py)

A2UI v1.0 baking pass (Module 4/6).

Static surfaces (email, PDF, Teams card, baked HTML) cannot hold live
data-model bindings or function calls. The bake pass resolves EVERY
``{"path": "/pointer"}`` (absolute or relative) and evaluates every
``{"call": ..., "args": {...}}`` against the envelope's data model — via
:class:`~parrot.outputs.a2ui.catalog.basic.functions.FunctionEvaluator` for
function calls — yielding a self-contained tree with zero live bindings.
``children: ChildTemplate`` is expanded into one clone per data-model list
item, with ``@index`` resolved and ids suffixed ``-<i>``.

**Core dependency hygiene (spec G8)**: this module imports ``jsonpointer``
*lazily* inside :func:`_load_jsonpointer` for resolving top-level
``{"path": ...}`` bindings (unchanged from FEAT-273) — importing
``parrot.outputs.a2ui.baking`` therefore still works on a core-only install.
:class:`FunctionEvaluator` (core, ``catalog/basic/functions.py``) has its
OWN self-contained pointer resolver for arguments nested inside a
``{"call": ...}`` — it does not need ``jsonpointer`` at all.

## Class `BakeError`

Raised when an envelope cannot be fully baked (e.g. unresolvable pointer).

## Function `bake_envelope`

Bake an envelope: resolve all bindings/calls, expand every template.

`bake_envelope(envelope: CreateSurface) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `CreateSurface` |  | The ``createSurface`` envelope to bake. |

Returns: `list[dict[str, Any]]` — A flat list of resolved v1.0 component dicts (top-level props; every ``children: ChildTemplate`` replaced by concrete cloned-child ids) with zero live ``path``/``call`` expressions.

Raises:

- `BakeError` — If any binding/call is unresolvable, a template's source
component/path is invalid, or a live expression survives baking
(post-condition guard).
- `ImportError` — If ``jsonpointer`` is unavailable (names the extra).

## Function `persist_envelope`

Persist the source envelope via ``ArtifactStore`` and return its reference.

The >200 KB S3 overflow is handled transparently by ``ArtifactStore`` (the
``definition_ref`` convention) — this function does not reimplement thresholds.

`persist_envelope(envelope: CreateSurface, store: Any, *, user_id: str, agent_id: str, session_id: str, artifact_id: str | None = None, title: str = 'A2UI envelope') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `envelope` | `CreateSurface` |  | The source envelope to persist. |
| `store` | `Any` |  | An ``ArtifactStore`` instance (``save_artifact`` coroutine). |
| `user_id` | `str` |  | Owning user id. |
| `agent_id` | `str` |  | Owning agent id. |
| `session_id` | `str` |  | Owning session id. |
| `artifact_id` | `str \| None` | `None` | Optional explicit id; a UUID4 is generated when omitted. |
| `title` | `str` | `'A2UI envelope'` | Artifact title. |

Returns: `str` — The artifact id used as ``RenderedArtifact.source_envelope_ref``.
