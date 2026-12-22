# parrot.clients.amazon.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-client-amazon/src/parrot/clients/amazon/models.py)

Bedrock model-ID translator for AI-Parrot.

Translates public Anthropic/Amazon model IDs (e.g. ``claude-sonnet-4-6``,
``nova-2-sonic``) to the AWS Bedrock ID format (e.g.
``us.anthropic.claude-sonnet-4-5-20250929-v1:0``, ``amazon.nova-2-sonic-v1:0``).

Translation strategy (applied in order):
0. **Retired**: a model AWS has taken out of service (:data:`RETIRED_MODELS`),
   asked for by its public ID or by its Bedrock ID with or without a region
   prefix, raises :class:`RetiredModelError` naming the end-of-life date —
   the request would only fail at AWS with ``ResourceNotFoundException``.
1. **Pass-through**: IDs that are already Bedrock-shaped (contain ``anthropic.``
   or ``amazon.``, start with ``arn:``, begin with a known region prefix like
   ``us.`` / ``eu.`` / ``apac.`` / ``au.`` / ``jp.`` / ``global.``, or begin with a
   vendor namespace served natively on Bedrock — ``minimax.`` / ``zai.`` /
   ``moonshotai.`` — FEAT-405) are returned verbatim. If the caller also
   passed an explicit *region_prefix* for one of these, and the id is not in
   :data:`REQUIRES_REGION_PREFIX`, the prefix is ignored and a warning is
   logged (never silently discarded).
2. **Repair**: an unprefixed Bedrock-shaped ID that is not usable as written
   is resolved by lookup instead of passed through — the vendor namespace glued
   onto a public ID (``anthropic.claude-haiku-4-5``) and a bare base ID for a
   model with no in-region access (``anthropic.claude-opus-5``) both produce
   ``The provided model identifier is invalid`` from the Converse API. Never
   guesses a ``-vN:0`` suffix: an ID absent from the maps is passed through.
3. **Map**: public ID looked up in a static ``PUBLIC_TO_BEDROCK`` dict; the map
   values are the Bedrock base IDs (``anthropic.<id>-vN:0`` form — except
   the Claude 4.6+ / 5 generation, whose ids carry no dated ``-vN:0`` suffix:
   ``anthropic.claude-opus-5-5``, ``anthropic.claude-sonnet-4-6``,
   ``anthropic.claude-opus-4-6-v1``).
4. **Region prefix (explicit)**: when *region_prefix* is provided (e.g.
   ``"us"``), the prefix ``"<prefix>."`` is prepended to the mapped base ID to
   form a cross-region inference-profile ID. Applied unconditionally for any
   mapped model — the caller is trusted to know whether the model supports
   the requested prefix (unchanged from pre-FEAT-405 behaviour).
5. **Region prefix (default)**: when *region_prefix* is NOT provided and the
   public ID is present in :data:`REQUIRES_REGION_PREFIX` (an ALLOWLIST — see
   FEAT-405 [R6]), that model's declared default prefix is applied
   automatically. Models absent from the allowlist are NEVER auto-prefixed —
   this is the inversion that keeps ``NovaClient``'s ``region_prefix="us"``
   default from leaking onto prefix-less vendor models (e.g. MiniMax M2.5).
   The ``BEDROCK_REGION_PREFIX`` environment variable (navconfig exports
   ``env/.env`` into the process environment) replaces that default
   process-wide — e.g. ``global`` — for every allowlisted model whose
   :data:`REGION_PREFIX_PROFILES` entry publishes it; any other model keeps
   its own default.
6. **Unknown fallback**: IDs not in the map and not Bedrock-shaped are returned
   unchanged and a warning is logged — no exception is raised.

## Class `AmazonModel`

Public model IDs known to :data:`PUBLIC_TO_BEDROCK` (documentation
convenience only — see module note above; ``translate()`` accepts any
string, not just these members).

## Attribute `PUBLIC_TO_BEDROCK`

Type: `dict[str, str]`

## Attribute `REGION_PREFIX_ENV`

## Attribute `REGION_PREFIX_PROFILES`

Type: `dict[str, frozenset[str]]`

## Attribute `REQUIRES_REGION_PREFIX`

Type: `dict[str, str]`

## Function `translate`

Translate a public Anthropic model ID to its AWS Bedrock equivalent.

`translate(public_id: str, region_prefix: str | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `public_id` | `str` |  | A public model ID (e.g. ``"claude-sonnet-4-6"``) or an already-translated Bedrock ID / ARN / vendor-namespaced id (e.g. ``"minimax.minimax-m2.5"``) — in which case it is returned verbatim. |
| `region_prefix` | `str \| None` | `None` | Optional cross-region inference-profile prefix, e.g. ``"us"``, ``"eu"``, ``"apac"``, ``"au"``, or ``"global"``. When provided, the translated base ID is prefixed with ``"<region_prefix>."``. For an already Bedrock-shaped/vendor id NOT present in :data:`REQUIRES_REGION_PREFIX`, the prefix is ignored and a warning is logged instead of being applied. When omitted, a default prefix is applied automatically ONLY for models present in :data:`REQUIRES_REGION_PREFIX` — models absent from that allowlist are NEVER prefixed (FEAT-405 [R6]). |

Returns: `str` — The corresponding Bedrock model ID string.

Raises:

- `RetiredModelError` — When ``public_id`` names a model in
:data:`RETIRED_MODELS`, in any of its accepted forms.
