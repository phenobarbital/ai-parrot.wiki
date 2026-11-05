# parrot.knowledge.wiki.roblox.acquire

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/roblox/acquire.py)

Explicit async Roblox API acquisition (FEAT-532 TASK-2900).

Owns every network call the Roblox API plane makes — and only those
calls; no local build ever imports this module implicitly. Per the
spec's final §8 owner decisions:

- The official API dump: resolve the current Studio version from
  ``https://setup.rbxcdn.com/versionQTStudio``, then fetch
  ``https://setup.rbxcdn.com/<version>-API-Dump.json``.
- creator-docs prose: resolve the ``Roblox/creator-docs`` ``main`` branch
  commit SHA via one GitHub API call, then fetch **one** SHA-pinned
  ``codeload.github.com`` tarball and extract class YAML files **in
  memory** (``io.BytesIO`` + ``tarfile``, never written to disk). This
  replaced a previously-accepted 625-raw-file-fetch design after
  measurement showed the tarball is both fewer requests (2 vs. 625) and
  a smaller total download (compressed YAML beats 625 separate
  responses) — see ``sdd/specs/wikitoolkit-luau-roblox.spec.md`` §8.

No retries, no backoff, no per-file cache: a transport failure, timeout,
non-2xx status, or malformed identity fails the whole acquisition once
(spec: "Honor section 8: no raw-file fan-out, per-file cache, automatic
retries or backoff"). Publication is TASK-2902's responsibility — nothing
here writes to ``PARROT_HOME`` or any SQLite generation.

## Attribute `API_DUMP_URL_TEMPLATE`

## Class `AcquiredApiPayloads`

Raw, validated acquisition inputs for one API generation.

Immutable-generation inputs handed to TASK-2901's renderer; this type
carries no rendering decisions of its own (join logic, sorting,
structural-only detection are the renderer's job).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `studio_version` | `str` |  | The resolved Studio version string. |
| `api_dump` | `dict[str, Any]` |  | The parsed API dump JSON (``dict``), validated only for basic structural sanity (a ``"Classes"`` list is present). |
| `creator_docs_commit` | `str` |  | SHA-pinned commit of ``Roblox/creator-docs``. |
| `class_docs` | `dict[str, Any]` |  | Class name -> parsed YAML content, for every dump class whose YAML file was present and valid in the tarball. A class absent from this mapping is a structural-only class (spec: "A missing YAML file for a class is a supported structural-only page"). |
| `source_hashes` | `dict[str, str]` |  | ``{"api_dump": sha256hex, "creator_docs_tarball": sha256hex}`` — content identity for ``--refresh`` comparison. |

## Attribute `CREATOR_DOCS_COMMIT_URL`

## Attribute `CREATOR_DOCS_TARBALL_URL_TEMPLATE`

## Attribute `DEFAULT_HTTP_TIMEOUT_SECONDS`

## Attribute `MAX_DUMP_BYTES`

## Attribute `MAX_MEMBER_BYTES`

## Attribute `MAX_STUDIO_VERSION_BYTES`

## Attribute `MAX_TARBALL_BYTES`

## Attribute `MAX_TARBALL_MEMBERS`

## Class `RobloxApiAcquisitionError`

Raised on any acquisition failure: transport, identity, or content.

## Attribute `STUDIO_VERSION_URL`

## Function `acquire_roblox_api_payloads`

Acquire (or reuse) one API generation's inputs.

Resolves both identities first (Studio version, creator-docs commit —
2 cheap requests), then compares against ``reuse`` (a previously
acquired generation's payloads): when both identities are unchanged,
the expensive dump/tarball fetches are skipped entirely and
``reuse`` is returned as-is — "compare is not invalidate; nothing
caches on a TTL" (spec §8). Otherwise fetches the dump (1 request)
and the tarball (1 request), for up to 4 total requests on a full
acquisition.

`acquire_roblox_api_payloads(*, reuse: AcquiredApiPayloads | None = None, http_timeout: float = DEFAULT_HTTP_TIMEOUT_SECONDS, session: aiohttp.ClientSession | None = None) -> tuple[AcquiredApiPayloads, bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reuse` | `AcquiredApiPayloads \| None` | `None` | A previously acquired generation's payloads, or ``None`` for a first/forced acquisition. |
| `http_timeout` | `float` | `DEFAULT_HTTP_TIMEOUT_SECONDS` | Per-request timeout in seconds. |
| `session` | `aiohttp.ClientSession \| None` | `None` | An existing session to use, or ``None`` to create one for the duration of this call. |

Returns: `tuple[AcquiredApiPayloads, bool]` — ``(payloads, reused)`` — ``reused=True`` when the identity comparison found nothing changed and made zero additional requests beyond the two identity checks.

Raises:

- `RobloxApiAcquisitionError` — On any failure. Never partially
returns — either a complete, validated result or an
exception; publication (TASK-2902) decides what happens to
the last good generation on failure, not this function.

## Function `extract_class_docs`

Extract class YAML docs from the tarball, entirely in memory.

Reads only regular-file members matching
``*/content/en-us/reference/engine/classes/<Name>.yaml`` via
``TarFile.extractfile`` — never ``extractall``, never writes to disk,
never follows a symlink/hardlink member (rejected outright), and
never reads a member whose declared size exceeds
:data:`MAX_MEMBER_BYTES`. Filters to ``class_names`` (the dump's own
class set) so documentation for classes the dump does not know about
is never used to fabricate a page (spec: "Do not generate classes
solely because documentation mentions them").

`extract_class_docs(tarball_bytes: bytes, class_names: set[str]) -> tuple[dict[str, Any], list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tarball_bytes` | `bytes` |  | Raw gzip tarball bytes. |
| `class_names` | `set[str]` |  | Class names the API dump declares — the only names this function will ever return docs for. |

Returns: `tuple[dict[str, Any], list[str]]` — ``(class_name -> parsed YAML dict, diagnostics)``. Never raises for a per-member problem (unsafe/oversize/malformed member) — each is skipped with a diagnostic; only a tarball that cannot be opened at all raises.

Raises:

- `RobloxApiAcquisitionError` — If the tarball itself cannot be opened
(corrupt archive, not a gzip tarball, or an archive
declaring more than :data:`MAX_TARBALL_MEMBERS` members —
treated as a transport/content failure, not a per-file skip).

## Function `fetch_api_dump`

Fetch and minimally validate the API dump for ``studio_version``.

`fetch_api_dump(session: aiohttp.ClientSession, studio_version: str, timeout: float = DEFAULT_HTTP_TIMEOUT_SECONDS) -> tuple[dict[str, Any], str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `studio_version` | `str` |  | Must already be validated by :func:`resolve_studio_version` — re-validated here defensively before URL construction. |
| `timeout` | `float` | `DEFAULT_HTTP_TIMEOUT_SECONDS` |  |

Returns: `tuple[dict[str, Any], str]` — ``(dump, sha256_hex)`` — the parsed dump and its raw-bytes content hash.

Raises:

- `RobloxApiAcquisitionError` — On invalid identity, transport
failure, or a dump missing a ``"Classes"`` list.

## Function `fetch_creator_docs_tarball`

Fetch the SHA-pinned ``creator-docs`` tarball.

`fetch_creator_docs_tarball(session: aiohttp.ClientSession, commit_sha: str, timeout: float = DEFAULT_HTTP_TIMEOUT_SECONDS) -> tuple[bytes, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `commit_sha` | `str` |  | Must already be validated by :func:`resolve_creator_docs_commit` — re-validated here defensively before URL construction. |
| `timeout` | `float` | `DEFAULT_HTTP_TIMEOUT_SECONDS` |  |

Returns: `tuple[bytes, str]` — ``(raw_tarball_bytes, sha256_hex)``.

Raises:

- `RobloxApiAcquisitionError` — On invalid identity or transport failure.

## Attribute `logger`

## Function `resolve_creator_docs_commit`

Resolve the ``Roblox/creator-docs`` ``main`` branch commit SHA.

The single GitHub API call this module makes; its only purpose is to
pin a version, never used for anything else (spec §8), so it does not
consume the API's 60 req/h unauthenticated quota beyond this one call.

`resolve_creator_docs_commit(session: aiohttp.ClientSession, timeout: float = DEFAULT_HTTP_TIMEOUT_SECONDS) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `timeout` | `float` | `DEFAULT_HTTP_TIMEOUT_SECONDS` |  |

Returns: `str`

Raises:

- `RobloxApiAcquisitionError` — On failure or an invalid SHA shape.

## Function `resolve_studio_version`

Resolve the current Studio version string.

`resolve_studio_version(session: aiohttp.ClientSession, timeout: float = DEFAULT_HTTP_TIMEOUT_SECONDS) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `timeout` | `float` | `DEFAULT_HTTP_TIMEOUT_SECONDS` |  |

Returns: `str`

Raises:

- `RobloxApiAcquisitionError` — On any transport failure, non-2xx
status, oversize response, or a value that fails identity
validation (never used unvalidated in a subsequent URL).
