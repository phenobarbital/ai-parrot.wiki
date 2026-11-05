# parrot_tools.resttool

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/resttool.py)

RESTTool - A tool for calling REST APIs with natural language interface.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Class `DynamicRESTTool`

Dynamic REST tool that can be configured with custom endpoints.

This allows creating REST tools without subclassing, by providing
endpoint definitions at initialization.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `endpoints` | `Optional[Dict[str, Dict[str, Any]]]` | `None` | Dictionary of endpoint definitions |
| `**kwargs` |  | `{}` | Arguments passed to RESTTool |

## Class `RESTArgsSchema`

Base schema for REST API calls.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `endpoint` | `str` |  |
| `method` | `str` |  |
| `params` | `Optional[Dict[str, Any]]` |  |
| `data` | `Optional[Dict[str, Any]]` |  |
| `headers` | `Optional[Dict[str, str]]` |  |

## Class `RESTTool`

Base class for creating REST API tools.

This tool allows LLMs to call REST APIs with natural language instructions like:
- "please, run via GET get_batch for batch_id=xyz"
- "create a new user with POST to /users endpoint"
- "update user 123 with PUT"

The tool automatically:
- Composes URLs from base_url + endpoint
- Handles JSON inputs/outputs
- Supports all HTTP methods
- Provides retry logic via HTTPService
- Returns structured responses

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `Optional[str]` | `None` | Base URL for the API (e.g., "https://api.example.com/v1") |
| `api_key` | `Optional[str]` | `None` | API key for authentication |
| `credentials` | `Optional[Dict[str, str]]` | `None` | Dictionary with authentication credentials |
| `use_http2` | `bool` | `False` | Enable HTTP/2 |
| `use_proxy` | `bool` | `False` | Enable proxy usage |
| `timeout` | `int` | `30` | Request timeout in seconds |
| `debug` | `bool` | `False` | Enable debug logging |
| `**kwargs` |  | `{}` | Additional arguments passed to AbstractTool |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |
| `base_url` | `str` |  |
| `default_headers` | `Dict[str, str]` |  |
| `use_auth` | `bool` |  |
| `auth_header_name` | `str` |  |
| `auth_token_prefix` | `str` |  |

### Method `RESTTool.get_schema`

Get the JSON schema for this tool.

`get_schema() -> Dict[str, Any]`

Returns: `Dict[str, Any]` — Tool schema in the format expected by LLMs

## Class `SimpleRESTTool`

Simplified REST tool for quick API integrations.

Provides convenience methods for common operations.

### Method `SimpleRESTTool.get`

Convenience method for GET requests.

`get(endpoint: str, params: Optional[Dict[str, Any]] = None, **kwargs) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `endpoint` | `str` |  |  |
| `params` | `Optional[Dict[str, Any]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `ToolResult`

### Method `SimpleRESTTool.post`

Convenience method for POST requests.

`post(endpoint: str, data: Optional[Dict[str, Any]] = None, **kwargs) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `endpoint` | `str` |  |  |
| `data` | `Optional[Dict[str, Any]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `ToolResult`

### Method `SimpleRESTTool.put`

Convenience method for PUT requests.

`put(endpoint: str, data: Optional[Dict[str, Any]] = None, **kwargs) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `endpoint` | `str` |  |  |
| `data` | `Optional[Dict[str, Any]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `ToolResult`

### Method `SimpleRESTTool.patch`

Convenience method for PATCH requests.

`patch(endpoint: str, data: Optional[Dict[str, Any]] = None, **kwargs) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `endpoint` | `str` |  |  |
| `data` | `Optional[Dict[str, Any]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `ToolResult`

### Method `SimpleRESTTool.delete`

Convenience method for DELETE requests.

`delete(endpoint: str, params: Optional[Dict[str, Any]] = None, **kwargs) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `endpoint` | `str` |  |  |
| `params` | `Optional[Dict[str, Any]]` | `None` |  |
| `**kwargs` |  | `{}` |  |

Returns: `ToolResult`

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
