# parrot.integrations.msteams.formdesigner_submit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-integrations/src/parrot/integrations/msteams/formdesigner_submit.py)

Pure helpers for forwarding FormDesigner Teams-card submissions (FEAT-551 M4).

No botbuilder import here on purpose: everything is unit-testable without the ``msteams`` extra.
The wrapper (``wrapper.py``) owns the aiohttp session and calls these in order:
parse_envelope -> verify_envelope -> RecentActivityCache.seen -> extract_answers -> post_submission -> build_reply_card.

## Alias `DEFAULT_ADAPTIVE_CARD_VERSION`

Re-exported from [`parrot.outputs.cards.spec.DEFAULT_ADAPTIVE_CARD_VERSION`](API-Reference-parrot.outputs.cards.spec).

## Class `EnvelopeRejected`

User-facing reason why a card submission was refused.

## Attribute `MAX_RESPONSE_BYTES`

Type: `int`

## Class `RecentActivityCache`

Best-effort in-process TTL set of Bot Framework activity ids (spec S9).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ttl_seconds` | `float` | `300.0` |  |
| `max_items` | `int` | `2048` |  |

### Method `RecentActivityCache.seen`

Return True if ``activity_id`` was recorded within the TTL; otherwise record it and return False.

`seen(activity_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `activity_id` | `str` |  |  |

Returns: `bool`

## Class `SubmitOutcome`

Result of the forwarding POST. ``status == 0`` means the request never completed.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `status` | `int` |  |  |
| `body` | `dict[str, Any] \| None` | `None` |  |
| `error` | `str \| None` | `None` |  |

## Function `build_reply_card`

Map the outcome to an Adaptive Card dict (spec §3 M4 mapping: 200 / 422 / 401-403 / 404 / 0-5xx).

`build_reply_card(outcome: SubmitOutcome, env: TeamsSubmitEnvelope) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `outcome` | `SubmitOutcome` |  |  |
| `env` | `TeamsSubmitEnvelope` |  |  |

Returns: `dict[str, Any]`

## Function `extract_answers`

Raw card values minus exactly the reserved control keys (spec S5/S6 — no coercion here).

`extract_answers(submitted_data: dict[str, Any]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `submitted_data` | `dict[str, Any]` |  |  |

Returns: `dict[str, Any]`

## Attribute `logger`

## Function `parse_envelope`

Validate ``submitted_data["_formdesigner"]``; raise EnvelopeRejected when missing/malformed.

`parse_envelope(submitted_data: dict[str, Any]) -> TeamsSubmitEnvelope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `submitted_data` | `dict[str, Any]` |  |  |

Returns: `TeamsSubmitEnvelope`

## Function `post_submission`

POST the legacy JSON body to ``env.submit_url`` (no redirects, bounded timeout and body size).

`post_submission(session: aiohttp.ClientSession, env: TeamsSubmitEnvelope, answers: dict[str, Any], *, bearer_token: str | None, timeout: float, max_response_bytes: int = MAX_RESPONSE_BYTES) -> SubmitOutcome`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `env` | `TeamsSubmitEnvelope` |  |  |
| `answers` | `dict[str, Any]` |  |  |
| `bearer_token` | `str \| None` |  |  |
| `timeout` | `float` |  |  |
| `max_response_bytes` | `int` | `MAX_RESPONSE_BYTES` |  |

Returns: `SubmitOutcome`

## Function `resolve_submit_tenant`

Return ``(envelope, overridden)``. A mapped ``asserted_tenant_id`` wins over ``env.tenant``.

``asserted_tenant_id`` is the Bot Framework-asserted Azure AD tenant GUID; ``tenant_map``
maps it to a FormDesigner tenant slug. On override the ``submit_url`` path is REBUILT from
``api_base_path``/tenant/``form_uid`` — never string-replaced. Returns the envelope
unchanged with ``False`` when the id is None, unmapped, or already agrees.

`resolve_submit_tenant(env: TeamsSubmitEnvelope, *, asserted_tenant_id: str | None, tenant_map: dict[str, str] | None, api_base_path: str = '/api/v1') -> tuple[TeamsSubmitEnvelope, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `TeamsSubmitEnvelope` |  |  |
| `asserted_tenant_id` | `str \| None` |  |  |
| `tenant_map` | `dict[str, str] \| None` |  |  |
| `api_base_path` | `str` | `'/api/v1'` |  |

Returns: `tuple[TeamsSubmitEnvelope, bool]`

## Function `verify_envelope`

SSRF guard (spec S3). Order: https -> host allowlist -> path/tenant/uid -> signature.

``tenant`` and ``form_uid`` inside the envelope are client-supplied card data, so an
unsigned envelope is unauthenticated routing. Raises ``EnvelopeRejected`` when
``require_signature`` is True and ``secret`` is None; pass ``require_signature=False``
only where unsigned submissions were explicitly allowed.

`verify_envelope(env: TeamsSubmitEnvelope, *, allowed_hosts: list[str], secret: str | None, api_base_path: str = '/api/v1', require_signature: bool = True) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `TeamsSubmitEnvelope` |  |  |
| `allowed_hosts` | `list[str]` |  |  |
| `secret` | `str \| None` |  |  |
| `api_base_path` | `str` | `'/api/v1'` |  |
| `require_signature` | `bool` | `True` |  |
