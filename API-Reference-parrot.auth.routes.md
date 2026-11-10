# parrot.auth.routes

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/auth/routes.py)

Compatibility route registration for Jira OAuth callbacks.

## Function `setup_jira_oauth_routes`

Mount the generic OAuth2 callback at Jira's registered redirect URI (alias, AC-14).

`setup_jira_oauth_routes(app: web.Application) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |
