# parrot.bots.guardrails.builtin.moderation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/guardrails/builtin/moderation.py)

ModerationGuardrail — reference interface + stub backend.

Proves the unified guardrails infrastructure supports content moderation
as a first-class, pluggable stage (INPUT + OUTPUT) — but ships NO real
classification logic. ``StubModerationBackend`` always allows everything
(``classify()`` returns ``{}``); it exists only to prove the
``ModerationGuardrail``/``ModerationBackend`` interface works end-to-end.

**Concrete backends (OpenAI moderation API, local classifiers, keyword
lists) are explicit follow-up features, out of scope for this task and
this feature (FEAT-396) entirely.** Implement `ModerationBackend` and pass
an instance via ``ModerationGuardrail(backend=...)`` (or register a new
named factory) to add one.

See ``sdd/specs/guardrails-infrastructure.spec.md`` §3 Module 4.

## Alias `Guardrail`

Re-exported from [`parrot.bots.guardrails.base.Guardrail`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailAction`

Re-exported from [`parrot.bots.guardrails.base.GuardrailAction`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailContext`

Re-exported from [`parrot.bots.guardrails.base.GuardrailContext`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailResult`

Re-exported from [`parrot.bots.guardrails.base.GuardrailResult`](API-Reference-parrot.bots.guardrails.base).

## Alias `GuardrailStage`

Re-exported from [`parrot.bots.guardrails.base.GuardrailStage`](API-Reference-parrot.bots.guardrails.base).

## Class `ModerationBackend`

Protocol a concrete moderation backend must implement.

Follow-up features (not part of FEAT-396) implement this against a
real classifier/API; `ModerationGuardrail` is backend-agnostic.

### Method `ModerationBackend.classify`

Return a ``{category: score}`` mapping for ``text``.

`classify(text: str) -> dict[str, float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The content to classify. |

Returns: `dict[str, float]` — Scores (0.0-1.0) per category. An empty dict means "nothing flagged" (the `StubModerationBackend` always returns this).

## Class `ModerationGuardrail`

INPUT + OUTPUT guardrail applying a `ModerationPolicy` via a pluggable backend.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `ModerationPolicy \| None` | `None` | Moderation policy. Defaults to `ModerationPolicy()` (empty categories, ``action="flag"`` — effectively a no-op until categories are configured). |
| `backend` | `ModerationBackend \| None` | `None` | The classifier backend. Defaults to `StubModerationBackend` (allow-all). |
| `**kwargs` | `Any` | `{}` | Accepted and ignored, for forward-compat with extra policy keys passed via `guardrails=[{"name": ..., ...}]`. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `stages` | `set` |  |
| `policy` |  | The `ModerationPolicy` in effect. |
| `backend` |  | The `ModerationBackend` used to classify content. |

### Method `ModerationGuardrail.check`

Classify ``content`` and apply the policy's threshold/action.

`check(content: str, ctx: GuardrailContext) -> GuardrailResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  | The text to moderate. |
| `ctx` | `GuardrailContext` |  | Call context (unused by the stub backend; available for real backends needing agent/session identity). |

Returns: `GuardrailResult` — PASS if no configured category meets/exceeds the threshold; otherwise FLAG (report = triggered category → score) or BLOCK (reason = category label only, never content), per ``policy.action``.

## Class `ModerationPolicy`

Configuration for `ModerationGuardrail`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `categories` | `list[str]` |  | Moderation categories to check (keys expected in a backend's `classify()` result). Categories a backend returns but that are NOT listed here are ignored. |
| `threshold` | `float` | `0.8` | Score (0.0-1.0) at or above which a category triggers ``action``. |
| `action` | `str` | `'flag'` | ``"flag"`` (default, observe-only — FLAG verdict) or ``"block"`` (BLOCK verdict, also selects ``on_error="fail_closed"``). |

## Class `StubModerationBackend`

Allow-all reference backend (FEAT-396 default).

Exists solely to prove the `ModerationGuardrail`/`ModerationBackend`
interface is wired correctly end-to-end — NOT a real moderation
implementation. Logs the call shape (text length only, never the
content itself) so the seam is observable in tests/telemetry.

### Method `StubModerationBackend.classify`

Always return ``{}`` (nothing flagged).

`classify(text: str) -> dict[str, float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The content that would be classified by a real backend. |

Returns: `dict[str, float]` — An empty dict.

## Attribute `logger`
