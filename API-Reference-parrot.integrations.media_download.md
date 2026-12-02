# parrot.integrations.media_download

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/media_download.py)

Bounded download of remote media URLs to temp files (FEAT-601 M12).

Used by channels that cannot send a remote URL directly (Telegram ``send_photo``) and as the WhatsApp
fallback. Default deny: only hosts in the allowlist are fetched, on every redirect hop.

## Attribute `MAX_REDIRECTS`

## Attribute `MEDIA_HOSTS_ENV`

## Class `MediaDownloadRefused`

Raised when a URL, redirect hop, size or timeout violates the download policy.

## Function `allowed_media_hosts`

Return the lower-cased host allowlist from ``PARROT_MEDIA_URL_HOSTS`` (comma-separated).

`allowed_media_hosts() -> tuple[str, ...]`

Returns: `tuple[str, ...]` — A tuple of lower-cased, non-blank hostnames. Empty when the env var is unset or blank.

## Function `download_to_temp`

Download ``url`` to a new temp file and return its path; the caller removes it.

`download_to_temp(url: str, *, allowed_hosts: Sequence[str], max_bytes: int = 10 * 1024 * 1024, timeout_s: float = 15.0) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | Absolute http(s) URL. |
| `allowed_hosts` | `Sequence[str]` |  | Hosts permitted for the initial request and every redirect hop. |
| `max_bytes` | `int` | `10 * 1024 * 1024` | Hard cap on the body size. |
| `timeout_s` | `float` | `15.0` | Total request timeout in seconds. |

Returns: `Path` — Path of the downloaded temp file (suffix guessed from the URL path).

Raises:

- `MediaDownloadRefused` — Foreign host, too many redirects, oversize body, non-2xx or timeout.

## Attribute `logger`

## Function `temp_download`

Async context manager around :func:`download_to_temp` that always removes the file on exit.

`temp_download(url: str, **kwargs: object) -> AsyncIterator[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `**kwargs` | `object` | `{}` |  |

Returns: `AsyncIterator[Path]`
