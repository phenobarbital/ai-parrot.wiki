# parrot.interfaces.http

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/interfaces/http.py)

## Class `ComponentError`

Base class for component errors.

## Alias `CredentialsInterface`

Re-exported from [`parrot.interfaces.credentials.CredentialsInterface`](API-Reference-parrot.interfaces.credentials).

## Class `DuckDuckGoSearchException`

Fallback stub used when duckduckgo-search is not installed.

## Alias `GOOGLE_SEARCH_API_KEY`

Re-exported from [`parrot.conf.GOOGLE_SEARCH_API_KEY`](API-Reference-parrot.conf).

## Alias `GOOGLE_SEARCH_ENGINE_ID`

Re-exported from [`parrot.conf.GOOGLE_SEARCH_ENGINE_ID`](API-Reference-parrot.conf).

## Alias `HTTPCLIENT_MAX_SEMAPHORE`

Re-exported from [`parrot.conf.HTTPCLIENT_MAX_SEMAPHORE`](API-Reference-parrot.conf).

## Alias `HTTPCLIENT_MAX_WORKERS`

Re-exported from [`parrot.conf.HTTPCLIENT_MAX_WORKERS`](API-Reference-parrot.conf).

## Class `HTTPService`

HTTPService.

Overview

        Interface for making connections to HTTP services.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `url` | `str` |  |
| `accept` | `str` |  |
| `use_proxy` | `bool` |  |
| `proxy_type` | `str` |  |
| `rotate_ua` | `bool` |  |
| `use_async` | `bool` |  |
| `google_api_key` | `str` |  |
| `google_cse` | `str` |  |
| `as_binary` | `bool` |  |
| `download` | `bool` |  |
| `timeout` | `int` |  |
| `auth` | `dict` |  |
| `auth_type` | `str` |  |
| `token_type` | `str` |  |
| `method` | `str` |  |
| `headers` | `dict` |  |

### Method `HTTPService.add_metric`

Stub method for adding metrics.
Override in subclasses if needed.

`add_metric(key: str, value: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `value` | `Any` |  |  |

### Method `HTTPService.get_proxies`

Asynchronously retrieves a list of free proxies.
TODO: SELECT or rotate the free/paid proxies.

`get_proxies(session_time: float = 0.4, free_proxy: bool = False)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session_time` | `float` | `0.4` |  |
| `free_proxy` | `bool` | `False` |  |

### Method `HTTPService.refresh_proxies`

Asynchronously refreshes the list of proxies if proxy usage is enabled.

`refresh_proxies()`

### Method `HTTPService.build_url`

Constructs a full URL with optional query parameters and arguments.

:param url: The base URL to be formatted.
:param queryparams: Additional query parameters to be appended to the URL.
:param args: Arguments to format within the URL.
:return: The fully constructed URL.

`build_url(url, queryparams: str = '', args=None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` |  |  |  |
| `queryparams` | `str` | `''` |  |
| `args` |  | `None` |  |

### Method `HTTPService.extract_host`

`extract_host(url)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` |  |  |  |

### Method `HTTPService.session`

Asynchronously sends an HTTP request using HTTPx.

:param url: The URL to send the request to.
:param method: The HTTP method to use (e.g., 'GET', 'POST').
:param data: The data to send in the request body.
:param use_json: Whether to send the data as JSON.
:param cookies: A dictionary of cookies to send with the request.
:param headers: A dictionary of headers to send with the request.
:return: A tuple containing the result and any error information.

`session(url: str, method: str = 'get', data: dict = None, cookies: dict = None, headers: dict = None, use_json: bool = False, follow_redirects: bool = False, use_proxy: bool = False, accept: str = None, return_response: bool = False)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `method` | `str` | `'get'` |  |
| `data` | `dict` | `None` |  |
| `cookies` | `dict` | `None` |  |
| `headers` | `dict` | `None` |  |
| `use_json` | `bool` | `False` |  |
| `follow_redirects` | `bool` | `False` |  |
| `use_proxy` | `bool` | `False` |  |
| `accept` | `str` | `None` |  |
| `return_response` | `bool` | `False` |  |

### Method `HTTPService.async_request`

Asynchronously sends an HTTP request using aiohttp.

:param url: The URL to send the request to.
:param method: The HTTP method to use (e.g., 'GET', 'POST').
:param data: The data to send in the request body.
:param use_json: Whether to send the data as JSON.
:param use_proxy: force proxy usage.
:return: A tuple containing the result and any error information.

`async_request(url, method: str = 'GET', data: dict = None, use_json: bool = False, use_proxy: bool = False, accept: Optional[str] = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` |  |  |  |
| `method` | `str` | `'GET'` |  |
| `data` | `dict` | `None` |  |
| `use_json` | `bool` | `False` |  |
| `use_proxy` | `bool` | `False` |  |
| `accept` | `Optional[str]` | `None` |  |

### Method `HTTPService.evaluate_error`

evaluate_response.

Check Response status and available payloads.
Args:
    response (_type_): _description_
    url (str): _description_

`evaluate_error(response: Union[str, list], message: Union[str, list, dict]) -> tuple`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Union[str, list]` |  |  |
| `message` | `Union[str, list, dict]` |  |  |

Returns: `tuple` — _description_

### Method `HTTPService.process_response`

Processes the response from an HTTP request.

:param response: The response object from aiohttp.
:param url: The URL that was requested.
:return: A tuple containing the processed result and any error information.

`process_response(response, url: str) -> tuple`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` |  |  |  |
| `url` | `str` |  |  |

Returns: `tuple`

### Method `HTTPService.request`

Sends an HTTP request using the requests library.

:param url: The URL to send the request to.
:param method: The HTTP method to use (e.g., 'GET', 'POST').
:param data: The data to send in the request body.
:return: A tuple containing the result and any error information.

`request(url: str, method: str = 'GET', data: dict = None, use_proxy: bool = False, accept: Optional[str] = None) -> tuple`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `method` | `str` | `'GET'` |  |
| `data` | `dict` | `None` |  |
| `use_proxy` | `bool` | `False` |  |
| `accept` | `Optional[str]` | `None` |  |

Returns: `tuple`

### Method `HTTPService.process_request`

Processes the result of an asynchronous HTTP request.

:param future: The future object representing the asynchronous operation.
:param url: The URL that was requested.
:return: A tuple containing the result and any error information.

`process_request(future, url: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `future` |  |  |  |
| `url` | `str` |  |  |

### Method `HTTPService.response_read`

`response_read(response)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` |  |  |  |

### Method `HTTPService.response_json`

`response_json(response)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` |  |  |  |

### Method `HTTPService.response_status`

`response_status(response)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` |  |  |  |

### Method `HTTPService.response_text`

`response_text(response)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` |  |  |  |

### Method `HTTPService.response_reason`

`response_reason(response)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` |  |  |  |

### Method `HTTPService.api_get`

Make an asynchronous HTTP GET request.

`api_get(url: str, cookies: httpx.Cookies = None, params: Dict[str, Any] = None, headers: Dict[str, str] = None, use_proxy: bool = None, free_proxy: bool = False, use_http2: bool = True) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | The URL to send the GET request to. |
| `cookies` | `httpx.Cookies` | `None` | Cookies to include in the request. |
| `params` | `Dict[str, Any]` | `None` | Dictionary of query parameters to include in the URL. |
| `headers` | `Dict[str, str]` | `None` |  |
| `use_proxy` | `bool` | `None` |  |
| `free_proxy` | `bool` | `False` |  |
| `use_http2` | `bool` | `True` |  |

Returns: `Dict[str, Any]` — The JSON response from the API if the request is successful. Returns an empty dictionary if the request fails.

### Method `HTTPService.api_post`

`api_post(url: str, payload: Dict, cookies: httpx.Cookies = None, use_proxy: bool = None, free_proxy: bool = False, full_response: bool = False) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `payload` | `Dict` |  |  |
| `cookies` | `httpx.Cookies` | `None` |  |
| `use_proxy` | `bool` | `None` |  |
| `free_proxy` | `bool` | `False` |  |
| `full_response` | `bool` | `False` |  |

Returns: `Dict[str, Any]`

### Method `HTTPService.get_httpx_cookies`

`get_httpx_cookies(domain: str = None, path: str = '/', cookies: dict = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `domain` | `str` | `None` |  |
| `path` | `str` | `'/'` |  |
| `cookies` | `dict` | `None` |  |

## Alias `PandasDataframe`

Re-exported from [`parrot.interfaces.dataframes.PandasDataframe`](API-Reference-parrot.interfaces.dataframes).

## Class `RatelimitException`

Fallback stub used when duckduckgo-search is not installed.

## Alias `SafeDict`

Re-exported from [`parrot.utils.SafeDict`](API-Reference-parrot.utils).

## Class `TimeoutException`

Fallback stub used when duckduckgo-search is not installed.

## Attribute `UA_LIST`

## Function `bad_gateway_exception`

Check if the exception is a 502 Bad Gateway error.

`bad_gateway_exception(exc)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `exc` |  |  |  |

## Alias `cPrint`

Re-exported from [`parrot.utils.cPrint`](API-Reference-parrot.utils).

## Attribute `impersonates`

## Attribute `impersonates_os`

## Attribute `mobile_ua`

## Attribute `ua`

## Attribute `valid_methods`
