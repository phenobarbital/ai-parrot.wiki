# parrot.clients.google.reel.download

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-client-google/src/parrot/clients/google/reel/download.py)

Bounded, origin-restricted media downloader for provider result URIs (FEAT-564, spec module M4).

Manually follows redirects (never ``allow_redirects=True``) so scheme, an
SSRF guard, and credential re-attachment can all be re-validated at every
hop — a redirect Location is never trusted blindly.

Evidence gate (spec §8 Q3, "Omni URI download authentication is unverified"):
this module has no live-verified answer for what host(s) an Omni
``VideoContent.uri`` actually resolves to, or whether it requires a bearer
credential at all. ``DEFAULT_CREDENTIAL_ORIGINS`` is a conservative,
publicly-documented Google API hostname set (not an invented allowlist) used
ONLY to decide whether to attach a caller-supplied credential — it is not a
claim that Omni download URIs live there. See this task's Completion Note.

## Attribute `DEFAULT_CREDENTIAL_ORIGINS`

Type: `FrozenSet[str]`

## Alias `DownloadFailure`

Re-exported from [`parrot.clients.google.reel.errors.DownloadFailure`](API-Reference-parrot.clients.google.reel.errors).

## Class `ProviderMediaDownloader`

Downloads one provider-hosted media URI to a local path, bounded and origin-aware.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credential_provider` | `Optional[Callable[[], Optional[str]]]` | `None` | Optional zero-arg callable returning a bearer token to attach as ``Authorization: Bearer <token>`` — called fresh for every hop, only when that hop's host is in ``credential_origins``. |
| `credential_origins` | `FrozenSet[str]` | `DEFAULT_CREDENTIAL_ORIGINS` | Hostnames credentials may be attached to. Defaults to :data:`DEFAULT_CREDENTIAL_ORIGINS`. |
| `max_redirects` | `int` | `_DEFAULT_MAX_REDIRECTS` | Maximum number of redirect hops followed before failing. |

### Method `ProviderMediaDownloader.fetch`

Downloads ``uri`` to ``dest``, bounded by byte count and an absolute deadline.

`fetch(uri: str, dest: Path, *, max_bytes: int, deadline: float) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `str` |  | The media URI to download. Must be ``https``. |
| `dest` | `Path` |  | The local destination path. Only removed by this call if THIS call created it (a pre-existing file at ``dest`` is never touched on failure). |
| `max_bytes` | `int` |  | Maximum response body size accepted, in bytes. |
| `deadline` | `float` |  | An absolute ``time.monotonic()``-comparable deadline (e.g. ``time.monotonic() + remaining_seconds``) — checked before every chunk read and every redirect hop, so this call shares a job-wide time budget rather than its own relative timeout. |

Returns: `Path` — ``dest``, once the full body has been written.

Raises:

- `DownloadFailure` — Unsupported scheme, an unauthorized/SSRF-guarded
destination, too many redirects, a non-2xx status, a
rejected response content type, or an oversized/expired
download.
- `asyncio.CancelledError` — Propagated unchanged; any partial file
created by this call is removed first.
