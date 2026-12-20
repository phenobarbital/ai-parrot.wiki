# parrot.interfaces.soap

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/interfaces/soap.py)

## Class `NoProxyAsyncTransport`

Zeep AsyncTransport subclass that:
- Omits 'proxies=' when building the sync httpx.Client (avoids httpx>=0.28 errors).
- Provides the attributes Zeep expects (client, logger, _close_session).
- Disables automatic session close in destructor to avoid AsyncClient.close errors.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `httpx.AsyncClient` |  |  |
| `cache` | `Any` | `None` |  |
| `timeout` | `float` | `300` |  |
| `operation_timeout` | `Optional[float]` | `None` |  |
| `headers` | `dict` | `None` |  |

## Alias `REDIS_SERVICES_URL`

Re-exported from [`parrot.conf.REDIS_SERVICES_URL`](API-Reference-parrot.conf).

## Class `SOAPClient`

SOAPClient

    Overview

        The SOAPClient class is a generic asynchronous base for SOAP integrations.
        It provides OAuth2 refresh_token grant, Redis caching of access_token, and
        customizable httpx.AsyncClient for Zeep. Designed for easy extension to
        specific SOAP APIs.

    .. table:: Properties
    :widths: auto

        +-------------------+----------+-----------+---------------------------------------------------------------+
        | Name              | Required | Summary                                                           |
        +-------------------+----------+-----------+---------------------------------------------------------------+
        | credentials       |   Yes    | Dict with client_id, client_secret, token_url, wsdl_path, refresh_token |
        | httpx_client      |   No     | Optionally inject a configured AsyncClient                        |
        | redis_url         |   No     | Redis DSN for token cache                                         |
        | redis_key         |   No     | Key under which to cache the access token                         |
        | timeout           |   No     | HTTP request timeout (seconds)                                    |
        +-------------------+----------+-----------+---------------------------------------------------------------+

    Returns

        This component provides an async interface to SOAP APIs, handling authentication,
        caching, and Zeep client/service setup. Subclasses should implement specific
        SOAP operations.

    Example:

    ```python
    class MyClient(SOAPClient):
        ...
    ```

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `dict` |  |  |
| `httpx_client` | `Optional[httpx.AsyncClient]` | `None` |  |
| `redis_url` | `Optional[str]` | `None` |  |
| `redis_key` | `str` | `'soap:access_token'` |  |
| `timeout` | `int` | `30` |  |
| `**kwargs` |  | `{}` |  |

### Method `SOAPClient.start`

1) Connect to Redis
2) Get or refresh the bearer token
3) Build Zeep transport, client, and bind the service

`start() -> None`

### Method `SOAPClient.get_transport`

Wrap an AsyncClient in our NoProxyAsyncTransport.

`get_transport() -> NoProxyAsyncTransport`

Returns: `NoProxyAsyncTransport`

### Method `SOAPClient.get_settings`

Zeep settings: non-strict, support huge XML trees.

`get_settings() -> Settings`

Returns: `Settings`

### Method `SOAPClient.get_client`

Instantiate the Zeep AsyncClient for our WSDL.

`get_client() -> ZeepAsyncClient`

Returns: `ZeepAsyncClient`

### Method `SOAPClient.bind_service`

Return the bound service proxy from Zeep.

`bind_service() -> Any`

Returns: `Any`

### Method `SOAPClient.run`

Invoke a named SOAP operation with kwargs.

`run(operation: str, **kwargs) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `operation` | `str` |  |  |
| `**kwargs` |  | `{}` |  |

Returns: `Any`

### Method `SOAPClient.close`

Cleanup HTTP session and Redis connection.

Idempotent: the transport and Redis handles are dropped after being
released, so a second call (e.g. an explicit ``close()`` inside a
``finally`` nested in an ``async with`` block) is a no-op.

`close() -> None`
