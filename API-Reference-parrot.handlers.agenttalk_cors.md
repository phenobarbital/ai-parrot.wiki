# parrot.handlers.agenttalk_cors

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/agenttalk_cors.py)

Optional cross-origin allowlist for the AgentTalk chat views.

Navigator registers every view with a ``"*"`` CORS rule that allows credentials. ``aiohttp_cors`` falls
back to that rule for any origin a view does not list, and it resolves actual (non-preflight) responses
without consulting the view. Restricting AgentTalk therefore takes two steps: replace the preflight
configuration, and refuse actual requests from unlisted origins before they run.

## Class `AgentTalkCorsMixin`

Apply :data:`SETTING` to a Navigator view. List it before ``BaseView`` in the bases.

### Method `AgentTalkCorsMixin.get_request_config`

Resolve the CORS table ``aiohttp_cors`` uses for both preflight and actual requests.

`get_request_config(request: web.Request, request_method: str) -> Mapping[str, ResourceOptions]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |
| `request_method` | `str` |  |  |

Returns: `Mapping[str, ResourceOptions]`

## Attribute `SETTING`

## Function `allowed_origins`

Return the configured AgentTalk origins.

`allowed_origins() -> Optional[frozenset[str]]`

Returns: `Optional[frozenset[str]]` — ``None`` when the setting is unset or blank (Navigator's default applies), an empty set when it is ``none`` (no cross-origin access), otherwise the comma-separated origins without trailing slashes. ``*`` is ignored, so it can never re-open the rule.

## Function `origin_allowed`

Say whether ``request`` may run under :data:`SETTING`.

Requests without an ``Origin`` header (non-browser clients) and same-origin requests always pass.

`origin_allowed(request: web.Request) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `bool`
