# parrot_tools.odoo.transport.jsonrpc

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/odoo/transport/jsonrpc.py)

Legacy JSON-RPC 2.0 transport — adapts the existing async OdooInterface.

## Alias `AbstractOdooTransport`

Re-exported from [`parrot_tools.odoo.transport.base.AbstractOdooTransport`](API-Reference-parrot_tools.odoo.transport.base).

## Class `JsonRpcTransport`

Wrap :class:`parrot.interfaces.OdooInterface` as a transport.

Delegates all calls to the underlying interface. This remains available for
compatibility with deployments that still require Odoo's legacy ``/jsonrpc``
endpoint; auto-detection prefers JSON-2 for Odoo 19+.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interface` | `OdooInterface` |  | A configured :class:`OdooInterface` instance. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `uid` | `int \| None` |  |

### Method `JsonRpcTransport.from_config`

Build a transport from an :class:`OdooConfig` payload.

`from_config(config: OdooConfig) -> 'JsonRpcTransport'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `OdooConfig` |  |  |

Returns: `'JsonRpcTransport'`

### Method `JsonRpcTransport.authenticate`

`authenticate() -> int`

Returns: `int`

### Method `JsonRpcTransport.execute_kw`

`execute_kw(model: str, method: str, args: list[Any] | None = None, kwargs: dict[str, Any] | None = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  |  |
| `method` | `str` |  |  |
| `args` | `list[Any] \| None` | `None` |  |
| `kwargs` | `dict[str, Any] \| None` | `None` |  |

Returns: `Any`

### Method `JsonRpcTransport.version`

`version() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `JsonRpcTransport.close`

`close() -> None`
