# parrot.handlers.semantic

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/semantic.py)

Authenticated semantic-layer HTTP views with trusted session identity.

## Alias `PermissionContext`

Re-exported from [`parrot.auth.PermissionContext`](API-Reference-parrot.auth).

## Class `SemanticLayerHandler`

Resolve host identity and call semantic tools within scoped binding.

### Method `SemanticLayerHandler.get`

Return only the authenticated subject's authorized catalog.

`get() -> web.Response`

Returns: `web.Response`

### Method `SemanticLayerHandler.post`

Dispatch compile/query or guarded result publication.

`post() -> web.Response`

Returns: `web.Response`

## Alias `UserSession`

Re-exported from [`parrot.auth.UserSession`](API-Reference-parrot.auth).
