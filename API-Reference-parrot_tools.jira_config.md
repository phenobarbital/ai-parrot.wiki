# parrot_tools.jira_config

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/jira_config.py)

JiraToolkit configuration model (FEAT-593).

## Class `JiraToolkitConfig`

Operator-facing Jira toolkit configuration rendered by Agent Studio.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `server_url` | `str \| None` | `None` | Jira base URL, e.g. https://acme.atlassian.net |
| `auth_type` | `Literal['basic_auth', 'token_auth', 'oauth', 'oauth2_local'] \| None` | `None` |  |
| `site_url` | `str \| None` | `None` | Browser site URL for issue links when server_url is the api.atlassian.com gateway |
| `knowledge_base` | `str \| None` | `None` | Path to YAML knowledge base file |
| `username` | `str \| None` | `None` |  |
| `password` | `str \| None` | `None` |  |
| `token` | `str \| None` | `None` |  |
| `default_project` | `str \| None` | `None` | Default project key |
| `verify_credentials` | `bool` | `True` |  |
