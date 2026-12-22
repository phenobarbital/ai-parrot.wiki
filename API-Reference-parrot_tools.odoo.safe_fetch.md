# parrot_tools.odoo.safe_fetch

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/odoo/safe_fetch.py)

Fetch a caller-supplied URL without reaching private networks (SSRF guard).

``set_binary_field`` / ``attach_document`` accept an ``http(s)`` source that a model may choose. A bare
GET would let it read cloud metadata endpoints or internal services and store the bytes in Odoo, so:

* the host is judged exactly as aiohttp will connect to it — parsed by ``yarl`` (which applies IDNA/NFKC:
  ``①②⑦.0.0.1`` and ``127。0。0。1`` are ``127.0.0.1``), never by ``urllib``;
* names are resolved by ``PublicOnlyResolver`` inside the connector, so the connection uses exactly the
  checked addresses (no DNS-rebinding gap); IP-literal hosts, which aiohttp never resolves, are checked
  before the request;
* "public" unwraps IPv4 embedded in IPv6 (mapped, 6to4, NAT64) and refuses site-local, Teredo and the
  6to4 relay range, which ``is_global`` alone lets through;
* redirects are followed by hand, at most ``MAX_REDIRECTS``, each hop re-checked the same way;
* environment proxies are never used; the whole chain has ONE deadline (``DEADLINE_S``), not one per hop,
  and the body a size cap.

## Attribute `CONNECT_TIMEOUT_S`

## Attribute `DEADLINE_S`

## Attribute `MAX_BYTES`

## Attribute `MAX_REDIRECTS`

## Class `PublicOnlyResolver`

Resolver that drops every non-public address and fails when none is left.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `inner` | `AbstractResolver \| None` | `None` |  |

### Method `PublicOnlyResolver.resolve`

Resolve *host* and keep only globally routable addresses.

`resolve(host: str, port: int = 0, family: socket.AddressFamily = socket.AF_INET) -> list[ResolveResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `str` |  |  |
| `port` | `int` | `0` |  |
| `family` | `socket.AddressFamily` | `socket.AF_INET` |  |

Returns: `list[ResolveResult]`

### Method `PublicOnlyResolver.close`

Close the wrapped resolver.

`close() -> None`

## Class `UnsafeSourceError`

The URL is not fetchable under the guard (scheme, private address, redirects or size).

## Function `check_url`

Return the host aiohttp will connect to after the static checks; raise ``UnsafeSourceError``.

The URL is parsed with ``yarl`` — the parser aiohttp uses — so the host judged here is the host used.

`check_url(url: str | URL) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str \| URL` |  |  |

Returns: `str`

## Function `fetch_public_url`

Download *url* only from public addresses (every hop), within the timeout and size cap.

`fetch_public_url(url: str, max_bytes: int = MAX_BYTES) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `max_bytes` | `int` | `MAX_BYTES` |  |

Returns: `bytes`

## Function `is_public_address`

True when *host* is an IP address that is globally routable, not multicast, not a tunnel to a private one.

`is_public_address(host: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `str` |  |  |

Returns: `bool`

## Function `read_capped`

GET *url*, following at most ``MAX_REDIRECTS`` redirects by hand, with a size cap.

With ``guard`` every hop's URL goes through ``check_url``; together with ``PublicOnlyResolver`` in the
session's connector that covers every address a connection can be opened to (IP literals here, names
there). The connected peer is deliberately not re-read: aiohttp releases the connection of a response
whose body arrived with its headers, so it is not observable reliably.

`read_capped(session: aiohttp.ClientSession, url: str, max_bytes: int = MAX_BYTES, *, guard: bool = False) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `aiohttp.ClientSession` |  |  |
| `url` | `str` |  |  |
| `max_bytes` | `int` | `MAX_BYTES` |  |
| `guard` | `bool` | `False` |  |

Returns: `bytes`
