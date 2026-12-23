# parrot_formdesigner.services.forwarder

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/parrot-formdesigner/src/parrot_formdesigner/services/forwarder.py)

Submission forwarding service.

Sends validated form submission data to the external URL configured in a
``SubmitAction`` using ``aiohttp.ClientSession``. Authentication headers are
resolved at forwarding time via ``AuthConfig.resolve()`` — credentials are
never stored in the form schema.

The ``forward()`` method never raises — it always returns a ``ForwardResult``.

## Class `ForwardResult`

Result of a submission forwarding attempt.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `success` | `bool` |  | ``True`` when the remote endpoint returned a 2xx/3xx response. |
| `status_code` | `int \| None` | `None` | HTTP status code received from the remote endpoint (if any). |
| `error` | `str \| None` | `None` | Human-readable error message when ``success`` is ``False``. |

## Class `SubmissionForwarder`

Forward form submission data to configured SubmitAction endpoints.

Uses ``aiohttp.ClientSession`` for all HTTP requests. Auth headers are
resolved via ``submit_action.auth.resolve()`` if auth is configured.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `timeout` | `int` | `DEFAULT_TIMEOUT` | Request timeout in seconds. Defaults to ``DEFAULT_TIMEOUT``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `DEFAULT_TIMEOUT` | `int` | Default request timeout in seconds (30). |
| `timeout` |  | Configured timeout for this forwarder instance. |

### Method `SubmissionForwarder.forward`

Forward submission data to the endpoint configured in ``submit_action``.

Only forwards when ``submit_action.action_type == "endpoint"``.
Auth headers are resolved from ``submit_action.auth`` if set.
Network errors are caught and returned as a failed ``ForwardResult``.

`forward(data: dict[str, Any], submit_action: SubmitAction) -> ForwardResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  | The validated (sanitized) submission data to send as JSON. |
| `submit_action` | `SubmitAction` |  | The ``SubmitAction`` defining URL, method, and auth. |

Returns: `ForwardResult` — A ``ForwardResult`` describing the outcome. Never raises.

## Alias `SubmitAction`

Re-exported from [`parrot_formdesigner.core.schema.SubmitAction`](API-Reference-parrot_formdesigner.core.schema).
