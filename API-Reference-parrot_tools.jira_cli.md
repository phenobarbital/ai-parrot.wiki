# parrot_tools.jira_cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/jira_cli.py)

Deprecated Jira commands backed by the generic connection flow.

## Attribute `DEFAULT_KB_FILENAME`

## Alias `IssueTypeEntry`

Re-exported from [`parrot_tools.jira_kb.IssueTypeEntry`](API-Reference-parrot_tools.jira_kb).

## Alias `JiraKnowledgeBase`

Re-exported from [`parrot_tools.jira_kb.JiraKnowledgeBase`](API-Reference-parrot_tools.jira_kb).

## Alias `PrioritiesEntry`

Re-exported from [`parrot_tools.jira_kb.PrioritiesEntry`](API-Reference-parrot_tools.jira_kb).

## Alias `ProjectEntry`

Re-exported from [`parrot_tools.jira_kb.ProjectEntry`](API-Reference-parrot_tools.jira_kb).

## Function `auth`

Deprecated alias of `parrot connect jira` (FEAT-774).

`auth(site, scopes, env_file, client_id, client_secret, redirect_uri, allow_bare_code) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `site` |  |  |  |
| `scopes` |  |  |  |
| `env_file` |  |  |  |
| `client_id` |  |  |  |
| `client_secret` |  |  |  |
| `redirect_uri` |  |  |  |
| `allow_bare_code` |  |  |  |

## Function `cli`

Jira toolkit utilities.

`cli() -> None`

## Attribute `jiratoolkit`

## Function `logout`

Disconnect Jira and remove its cached access token.

`logout(site: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `site` | `Optional[str]` |  |  |

## Function `status`

Show the current Jira connection status.

`status(site: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `site` | `Optional[str]` |  |  |

## Function `sync_kb`

Generate or update a Jira knowledge base YAML file.

`sync_kb(output: Optional[str], projects: Optional[str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output` | `Optional[str]` |  |  |
| `projects` | `Optional[str]` |  |  |
