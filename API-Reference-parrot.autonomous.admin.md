# parrot.autonomous.admin

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/autonomous/admin.py)

Admin login page for the Autonomous Orchestrator.

Serves a simple HTML page at ``/autonomous/admin`` that:

1. Collects *username* + *password*.
2. POSTs to ``/api/v1/login`` with header ``X-Auth-Method: BasicAuth``.
3. On success, stores the JWT token and full user payload in **localStorage**.
4. Redirects the admin to the WhatsApp dashboard (or any protected page).

## Function `admin_login_page`

Serve the admin login HTML page (no auth required).

`admin_login_page(request: web.Request) -> web.Response`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.Response`
