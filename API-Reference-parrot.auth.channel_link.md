# parrot.auth.channel_link

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/auth/channel_link.py)

Single-use channel-link nonces (FEAT-777 M2, D2).

A nonce binds *which* channel user is being linked; the Navigator principal always comes from the
authenticated web session that confirms it.

## Class `ChannelLinkClaim`

The channel identity a link nonce stands for.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `channel_user_id` | `str` |  |  |
| `extra` | `Dict[str, str]` |  |  |
| `issued_at` | `float` |  |  |

## Class `ChannelLinkIssuer`

Redis key ``channel_link:{nonce}``, TTL ``ttl_seconds``, ``GETDEL`` on consume.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `redis_client` | `Any` |  |  |
| `base_url` | `str` |  |  |
| `ttl_seconds` | `int` | `600` |  |

### Method `ChannelLinkIssuer.issue`

Store a claim and return ``{base_url}/account/link?token={nonce}``.

`issue(channel: str, channel_user_id: str, extra: Optional[Dict[str, str]] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `channel_user_id` | `str` |  |  |
| `extra` | `Optional[Dict[str, str]]` | `None` |  |

Returns: `str`

Raises:

- `ValueError` — Empty channel, channel user ID, or base URL, or a secret-looking key in ``extra``.

### Method `ChannelLinkIssuer.peek`

Read without deletion or TTL extension; ``None`` when missing or expired.

`peek(nonce: str) -> Optional[ChannelLinkClaim]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nonce` | `str` |  |  |

Returns: `Optional[ChannelLinkClaim]`

### Method `ChannelLinkIssuer.consume`

Single use: ``None`` when missing, expired or already consumed.

`consume(nonce: str) -> Optional[ChannelLinkClaim]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nonce` | `str` |  |  |

Returns: `Optional[ChannelLinkClaim]`

### Method `ChannelLinkIssuer.restore`

Put back a consumed claim whose confirm failed transiently, for its remaining TTL only.

``SET NX`` never overwrites, and an expired claim is not revived. Returns whether it was stored.

`restore(nonce: str, claim: ChannelLinkClaim) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `nonce` | `str` |  |  |
| `claim` | `ChannelLinkClaim` |  |  |

Returns: `bool`

## Attribute `logger`
