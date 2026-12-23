# parrot.outputs.a2ui.artifacts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/outputs/a2ui/artifacts.py)

Rendered-artifact and deep-link models (Module 6); structured artifacts[] helper (FEAT-473).

Research confirmed no reusable rendered-file model exists anywhere in the monorepo,
so :class:`RenderedArtifact` is created here. A ``RenderedArtifact`` is the
self-contained, fully-baked output of a static renderer (PDF, email HTML, baked
document): it carries either inline ``content`` bytes XOR a ``path`` to a temp file
for attachment delivery, never both.

Core-side, dependency-free (spec G8): pydantic v2 + stdlib only.

FEAT-473 (G5/G6) additionally appends :func:`attach_structured_artifact` — a
core helper that mints a ``response.artifacts[]`` entry for the deterministic
STRUCTURED_CHART/STRUCTURED_TABLE/STRUCTURED_MAP output modes. It supersedes
the FEAT-224 inline minting block in ``bots/data.py`` with a reusable
function so ``bots/database/agent.py`` can mint artifacts too.

## Class `DeepLink`

A single-use, TTL-bound deep link that resumes the originating channel.

Minted by the Module 8 :class:`DeepLinkService`; the model itself ships here.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `action_label` | `str` |  | Human-readable label for the action the link resumes. |
| `url` | `str` |  | Channel resume URL embedding the opaque token. |
| `token_id` | `str` |  | Token identifier for audit / consume tracking. |
| `expires_at` | `datetime` |  | Expiry timestamp (UTC). |

## Class `RenderedArtifact`

A baked, self-contained rendered output ready for delivery (spec §2, G5).

Exactly one of ``content`` (inline bytes) or ``path`` (temp file) is set.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `artifact_id` | `str` |  | Unique id for this rendered artifact. |
| `mime_type` | `str` |  | MIME type of the rendered content (e.g. ``application/pdf``). |
| `content` | `bytes \| None` | `None` | Inline bytes (XOR ``path``). |
| `path` | `Path \| None` | `None` | Temp-file path for attachment delivery (XOR ``content``). |
| `filename` | `str` |  | Suggested delivery filename. |
| `title` | `str` |  | Human-readable title. |
| `surface` | `str` |  | The renderer name that produced this artifact. |
| `source_envelope_ref` | `str \| None` | `None` | ``ArtifactStore`` id / S3 URI of the source envelope. |
| `deep_links` | `list[DeepLink]` |  | Deep links for actions degraded on this static surface. |
| `metadata` | `dict[str, Any]` |  | Free-form renderer metadata. |

## Function `attach_structured_artifact`

Mint a ``response.artifacts[]`` entry for a structured output mode (FEAT-473 G5/G6).

With ``response.a2ui_envelope`` present (FEAT-473 dual-emit,
``StructuredOutputBase._route_envelope``), mints a v2 entry: ``definition``
is the envelope's root component node (:func:`~parrot.outputs.a2ui.adapters.structured.root_component`),
``surfaceId == artifactId`` (the envelope's own surface id), and
``schemaVersion: 2``. Without an envelope, falls back to the FEAT-224 v1
shape: ``definition`` is ``response.output`` with ``data``/``datasets``
stripped, and a freshly minted ``f"{mode_str}-{uuid4().hex[:8]}"`` id — the
exact behaviour the inline ``bots/data.py`` block previously produced.

Never raises to the caller (mirrors the FEAT-224 block's defensive
style): any failure is logged at ``warning`` and the function returns
``None`` without mutating ``response``.

`attach_structured_artifact(response: Any, output_mode: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  | An ``AIMessage``-shaped response (``.output``, ``.artifacts`` (list), ``.artifact_id``, ``.a2ui_envelope``). |
| `output_mode` | `Any` |  | The response's ``OutputMode`` (or its ``str`` value). Non-structured modes are a no-op. |

Returns: `str | None` — The minted artifact id (``== surfaceId`` when an envelope was used), or ``None`` for a non-structured ``output_mode`` or when ``response.output`` is empty/malformed in the no-envelope fallback.
