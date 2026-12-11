# parrot.integrations.slack.commands.jira_commands

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/slack/commands/jira_commands.py)

Slack command handlers for the Jira OAuth 2.0 (3LO) flow (FEAT-225).

Exposes three user-facing slash commands:

- ``/connect_jira`` — generates a Jira authorization URL and returns an
  ephemeral message with a button linking to the consent page.
- ``/disconnect_jira`` — revokes the user's stored Jira tokens.
- ``/jira_status`` — reports whether a valid Jira connection is on file.

All handlers are registered on a :class:`SlackCommandRouter` via
:func:`register_jira_commands`.

User identity in ``JiraOAuthManager`` is keyed as
``f"{team_id}:{slack_user_id}"`` to be multi-workspace safe.

## Alias `JiraOAuthManager`

Re-exported from [`parrot.auth.jira_oauth.JiraOAuthManager`](API-Reference-parrot.auth.jira_oauth).

## Alias `Principal`

Re-exported from [`parrot.auth.principal.Principal`](API-Reference-parrot.auth.principal).

## Alias `SlackCommandRouter`

Re-exported from [`parrot.integrations.slack.commands.SlackCommandRouter`](API-Reference-parrot.integrations.slack.commands).

## Function `connect_jira_handler`

Handle ``/connect_jira`` slash command.

Checks whether the user already has a valid Jira token. If yes, returns
an "already connected" ephemeral. If no, generates an auth URL and sends
an ephemeral message with a button.

`connect_jira_handler(payload: Dict[str, Any], oauth_manager: 'JiraOAuthManager') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Dict[str, Any]` |  | Slack slash-command POST data (team_id, user_id, channel_id, …). |
| `oauth_manager` | `'JiraOAuthManager'` |  | Backing Jira OAuth manager. |

Returns: `Dict[str, Any]` — An ephemeral response dict suitable for Slack's slash-command response.

## Function `disconnect_jira_handler`

Handle ``/disconnect_jira`` slash command.

Revokes the user's stored Jira tokens and confirms disconnection.

`disconnect_jira_handler(payload: Dict[str, Any], oauth_manager: 'JiraOAuthManager') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Dict[str, Any]` |  | Slack slash-command POST data. |
| `oauth_manager` | `'JiraOAuthManager'` |  | Backing Jira OAuth manager. |

Returns: `Dict[str, Any]` — An ephemeral response dict confirming disconnection.

## Function `jira_status_handler`

Handle ``/jira_status`` slash command.

Reports whether a valid Jira token is on file for the calling user.

`jira_status_handler(payload: Dict[str, Any], oauth_manager: 'JiraOAuthManager') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Dict[str, Any]` |  | Slack slash-command POST data. |
| `oauth_manager` | `'JiraOAuthManager'` |  | Backing Jira OAuth manager. |

Returns: `Dict[str, Any]` — An ephemeral response dict with connection status.

## Attribute `logger`

## Function `register_jira_commands`

Register the three Jira commands on *router*.

The handlers are closed over the provided ``oauth_manager``, so there is
no need to thread it through as a request-time dependency.

`register_jira_commands(router: 'SlackCommandRouter', oauth_manager: 'JiraOAuthManager') -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `'SlackCommandRouter'` |  | Target :class:`SlackCommandRouter` instance. |
| `oauth_manager` | `'JiraOAuthManager'` |  | Backing Jira OAuth manager. |
