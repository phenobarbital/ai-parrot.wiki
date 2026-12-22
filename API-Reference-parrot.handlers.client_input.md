# parrot.handlers.client_input

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/client_input.py)

Sanitizers for client-supplied bot call arguments.

## Attribute `LLM_OVERRIDE_KEYS`

## Function `drop_llm_override`

Remove every LLM override argument from ``data`` in place, logging the ones that were set.

The warning names the dropped keys and the bot, never the client-supplied values.

`drop_llm_override(data: MutableMapping[str, Any], bot_name: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `MutableMapping[str, Any]` |  |  |
| `bot_name` | `Any` |  |  |

## Alias `get_scope_resolver`

Re-exported from [`parrot.handlers.scope.get_scope_resolver`](API-Reference-parrot.handlers.scope).

## Function `has_llm_override`

Tell whether a client payload asks for another provider, model or client configuration.

`has_llm_override(data: Mapping[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Mapping[str, Any]` |  |  |

Returns: `bool`

## Function `llm_override_allowed`

Tell whether this request may choose the provider or model a bot answers with.

The override is allowed when the bot opts in (``allow_custom_llm`` is exactly ``True``)
or when the caller is a superuser. A scope resolver that fails never grants it.

`llm_override_allowed(request: web.Request, bot: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  | The current HTTP request. |
| `bot` | `Any` |  | The bot the request is addressed to. |

Returns: `bool` — ``True`` when a client-supplied ``llm``/``model``/``llm_config`` may be honoured.

Raises:

- `web.HTTPException` — When the scope resolver itself answers with an HTTP error.

## Attribute `logger`

## Function `restrict_llm_override`

Drop a client LLM override from ``data`` unless the bot opts in or the caller is a superuser.

A payload without any override argument is left untouched and costs no scope resolution.

`restrict_llm_override(request: web.Request, bot: Any, data: MutableMapping[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |
| `bot` | `Any` |  |  |
| `data` | `MutableMapping[str, Any]` |  |  |

Raises:

- `web.HTTPException` — When the scope resolver itself answers with an HTTP error.

## Function `sanitize_search_kwargs`

Reduce client ``search_kwargs`` to the entries that cannot redirect or inject a search.

``search_kwargs`` is splatted into the vector store, which also accepts table,
schema and column names. Only ``k``, ``fetch_k``, ``lambda_mult`` and
``metadata_filters`` survive; everything else is dropped and logged. A filter
that cannot be forwarded safely is rejected, because dropping it would widen the
search beyond what the caller asked for.

`sanitize_search_kwargs(value: Any) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  | The raw ``search_kwargs`` from a client payload. |

Returns: `Optional[Dict[str, Any]]` — The safe subset, or ``None`` when nothing usable was supplied.

Raises:

- `web.HTTPBadRequest` — For an unsafe filter or a malformed size.

## Function `sanitize_search_params`

Validate every client-supplied vector-search argument of a bot call, in place.

Covers ``search_kwargs``, ``limit``, ``score_threshold`` and ``ensemble_config``;
some stores interpolate the numeric ones into query text. ``None`` values are
removed so the bot's own defaults apply.

`sanitize_search_params(data: MutableMapping[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `MutableMapping[str, Any]` |  |  |

Raises:

- `web.HTTPBadRequest` — When a value is unsafe or malformed.
