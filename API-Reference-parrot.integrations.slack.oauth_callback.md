# parrot.integrations.slack.oauth_callback

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/slack/oauth_callback.py)

Slack OAuth callback helpers for Jira 3LO flow (FEAT-225).

After a Slack user authorizes their Jira account, Atlassian redirects to
``/api/auth/jira/callback``.  When ``extra_state["channel"] == "slack"``
this module handles:

1. Claiming a team-qualified ``auth.user_identities`` row through
   :meth:`IdentityMappingService.claim_channel_identity`, when the OAuth state
   carries a Navigator ``nav_user_id``.
2. Returning a plain HTML success/error page shown in the user's browser.
3. Firing a DM notification via :class:`SlackOAuthNotifier` (fire-and-forget).

The notifier must be registered on the aiohttp app as
``app["slack_jira_oauth_notifier"]`` by :class:`SlackAgentWrapper` during
``__init__`` (wired in TASK-1470).

## Alias `JiraTokenSet`

Re-exported from [`parrot.auth.jira_oauth.JiraTokenSet`](API-Reference-parrot.auth.jira_oauth).

## Class `SlackOAuthNotifier`

Push a DM confirmation to a Slack user after a successful Jira OAuth callback.

Uses the Slack Web API ``chat.postMessage`` method with the user's Slack ID
as the ``channel`` parameter, which opens a DM thread.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_token` | `str` |  | Slack bot token (``xoxb-…``) used to authenticate API calls. |

### Method `SlackOAuthNotifier.notify_connected`

Send a DM to *slack_user_id* confirming Jira connection.

`notify_connected(team_id: str, slack_user_id: str, display_name: str, site_url: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `team_id` | `str` |  | Slack workspace team ID (used for logging). |
| `slack_user_id` | `str` |  | Slack user ID who connected their Jira account. |
| `display_name` | `str` |  | Jira display name from the token set. |
| `site_url` | `str` |  | Atlassian site URL from the token set. |

### Method `SlackOAuthNotifier.notify_failure`

Send a DM to *slack_user_id* reporting a Jira OAuth failure.

`notify_failure(team_id: str, slack_user_id: str, reason: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `team_id` | `str` |  | Slack workspace team ID (used for logging). |
| `slack_user_id` | `str` |  | Slack user ID who attempted to connect. |
| `reason` | `str` |  | Human-readable error description. |

## Function `handle_slack_jira_callback`

Process a Jira OAuth callback originating from the Slack integration.

Responsibilities:
1. Return an HTML error page when Atlassian reports a consent denial
   (``?error=`` query param is present), and optionally DM the user.
2. Claim a team-qualified ``auth.user_identities`` row (if
   ``identity_mapping_service`` is available on the app AND the state
   carries a team id and numeric Navigator ``nav_user_id``).
3. Fire a DM notification via ``app["slack_jira_oauth_notifier"]``
   (fire-and-forget).
4. Return an HTML success page that instructs the user to return to Slack.

`handle_slack_jira_callback(request: 'web.Request', token_set: Optional['JiraTokenSet'], state_payload: Dict[str, Any]) -> 'web.Response'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `'web.Request'` |  | The incoming aiohttp request. |
| `token_set` | `Optional['JiraTokenSet']` |  | Token and identity data from ``JiraOAuthManager.handle_callback``, or ``None`` when invoked on the consent-denial (``?error=``) path. |
| `state_payload` | `Dict[str, Any]` |  | Full state payload (``channel``, ``user_id``, ``extra``) decoded from the CSRF nonce. |

Returns: `'web.Response'` — class:`aiohttp.web.Response` for the browser.

## Attribute `logger`
