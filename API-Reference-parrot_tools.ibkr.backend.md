# parrot_tools.ibkr.backend

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/ibkr/backend.py)

Abstract backend interface for IBKR connections.

Defines the contract that both TWSBackend and PortalBackend must implement.
The IBKRToolkit delegates all operations to whichever backend is configured.

## Alias `AccountSummary`

Re-exported from [`parrot_tools.ibkr.models.AccountSummary`](API-Reference-parrot_tools.ibkr.models).

## Alias `BarData`

Re-exported from [`parrot_tools.ibkr.models.BarData`](API-Reference-parrot_tools.ibkr.models).

## Alias `ContractSpec`

Re-exported from [`parrot_tools.ibkr.models.ContractSpec`](API-Reference-parrot_tools.ibkr.models).

## Class `IBKRBackend`

Abstract base class for IBKR connection backends.

Subclasses must implement all abstract methods to provide a complete
IBKR integration via either TWS API or Client Portal REST API.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `IBKRConfig` |  |  |

### Method `IBKRBackend.connect`

Establish connection to IBKR.

`connect() -> None`

### Method `IBKRBackend.disconnect`

Close connection gracefully.

`disconnect() -> None`

### Method `IBKRBackend.is_connected`

Check if currently connected to IBKR.

`is_connected() -> bool`

Returns: `bool`

### Method `IBKRBackend.get_quote`

Get real-time quote snapshot for a contract.

`get_quote(contract: ContractSpec) -> Quote`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract` | `ContractSpec` |  |  |

Returns: `Quote`

### Method `IBKRBackend.get_historical_bars`

Get historical OHLCV bars for a contract.

`get_historical_bars(contract: ContractSpec, duration: str, bar_size: str) -> list[BarData]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract` | `ContractSpec` |  |  |
| `duration` | `str` |  |  |
| `bar_size` | `str` |  |  |

Returns: `list[BarData]`

### Method `IBKRBackend.get_options_chain`

Get options chain for an underlying symbol.

`get_options_chain(symbol: str, expiry: Optional[str] = None) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` | `str` |  |  |
| `expiry` | `Optional[str]` | `None` |  |

Returns: `list[dict]`

### Method `IBKRBackend.search_contracts`

Search for contracts matching a pattern.

`search_contracts(pattern: str, sec_type: str = 'STK') -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pattern` | `str` |  |  |
| `sec_type` | `str` | `'STK'` |  |

Returns: `list[dict]`

### Method `IBKRBackend.run_scanner`

Run an IBKR market scanner.

`run_scanner(scan_code: str, num_results: int = 25) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scan_code` | `str` |  |  |
| `num_results` | `int` | `25` |  |

Returns: `list[dict]`

### Method `IBKRBackend.place_order`

Place a new order.

`place_order(order: OrderRequest) -> OrderStatus`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `order` | `OrderRequest` |  |  |

Returns: `OrderStatus`

### Method `IBKRBackend.modify_order`

Modify an existing open order.

`modify_order(order_id: int, **changes) -> OrderStatus`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `order_id` | `int` |  |  |
| `**changes` |  | `{}` |  |

Returns: `OrderStatus`

### Method `IBKRBackend.cancel_order`

Cancel an open order.

`cancel_order(order_id: int) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `order_id` | `int` |  |  |

Returns: `dict`

### Method `IBKRBackend.get_open_orders`

Get all currently open orders.

`get_open_orders() -> list[OrderStatus]`

Returns: `list[OrderStatus]`

### Method `IBKRBackend.get_account_summary`

Get account summary information.

`get_account_summary() -> AccountSummary`

Returns: `AccountSummary`

### Method `IBKRBackend.get_positions`

Get all current positions.

`get_positions() -> list[Position]`

Returns: `list[Position]`

### Method `IBKRBackend.get_pnl`

Get daily P&L breakdown.

`get_pnl() -> dict`

Returns: `dict`

### Method `IBKRBackend.get_trades`

Get recent trade executions.

`get_trades(days: int = 1) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `days` | `int` | `1` |  |

Returns: `list[dict]`

### Method `IBKRBackend.get_news`

Get market news, optionally filtered by symbol.

`get_news(symbol: Optional[str] = None, num_articles: int = 5) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` | `Optional[str]` | `None` |  |
| `num_articles` | `int` | `5` |  |

Returns: `list[dict]`

### Method `IBKRBackend.get_fundamentals`

Get fundamental data for a symbol.

`get_fundamentals(symbol: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` | `str` |  |  |

Returns: `dict`

## Alias `IBKRConfig`

Re-exported from [`parrot_tools.ibkr.models.IBKRConfig`](API-Reference-parrot_tools.ibkr.models).

## Alias `OrderRequest`

Re-exported from [`parrot_tools.ibkr.models.OrderRequest`](API-Reference-parrot_tools.ibkr.models).

## Alias `OrderStatus`

Re-exported from [`parrot_tools.ibkr.models.OrderStatus`](API-Reference-parrot_tools.ibkr.models).

## Alias `Position`

Re-exported from [`parrot_tools.ibkr.models.Position`](API-Reference-parrot_tools.ibkr.models).

## Alias `Quote`

Re-exported from [`parrot_tools.ibkr.models.Quote`](API-Reference-parrot_tools.ibkr.models).
