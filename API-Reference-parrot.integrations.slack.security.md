# parrot.integrations.slack.security

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/slack/security.py)

Slack request signature verification.

This module provides HMAC-SHA256 signature verification to secure
Slack webhook endpoints against spoofing attacks.

Reference: https://api.slack.com/authentication/verifying-requests-from-slack

## Attribute `logger`

## Function `verify_slack_signature_raw`

Verify that an incoming request actually comes from Slack.

Uses HMAC-SHA256 to validate the X-Slack-Signature header against the
request body and timestamp. This prevents request forgery attacks.

`verify_slack_signature_raw(raw_body: bytes, headers: Mapping[str, str], signing_secret: Optional[str], max_age_seconds: int = 300) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw_body` | `bytes` |  | The raw request body bytes (must be unparsed). |
| `headers` | `Mapping[str, str]` |  | The request headers mapping (case-sensitive lookup). |
| `signing_secret` | `Optional[str]` |  | The Slack app's signing secret from app credentials. If empty/None, verification is skipped (dev mode). |
| `max_age_seconds` | `int` | `300` | Maximum allowed age of the request in seconds. Defaults to 300 (5 minutes) to prevent replay attacks. |

Returns: `bool` — True if the signature is valid or dev mode is enabled. False if verification fails for any reason.
