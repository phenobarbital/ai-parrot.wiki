# parrot_tools.ibkr.tws_backend

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/ibkr/tws_backend.py)

TWS API backend for IBKR using ib_async.

Implements all IBKRBackend methods using the ib_async library (async-first
fork of ib_insync). Connects to TWS or IB Gateway for real-time market data,
order management, account info, and more.

## Alias `AccountSummary`

Re-exported from [`parrot_tools.ibkr.models.AccountSummary`](API-Reference-parrot_tools.ibkr.models).

## Alias `BarData`

Re-exported from [`parrot_tools.ibkr.models.BarData`](API-Reference-parrot_tools.ibkr.models).

## Alias `ContractSpec`

Re-exported from [`parrot_tools.ibkr.models.ContractSpec`](API-Reference-parrot_tools.ibkr.models).

## Attribute `HAS_IB_ASYNC`

## Alias `IBKRBackend`

Re-exported from [`parrot_tools.ibkr.backend.IBKRBackend`](API-Reference-parrot_tools.ibkr.backend).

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

## Class `TWSBackend`

TWS API backend using ib_async.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `IBKRConfig` |  |  |

### Method `TWSBackend.connect`

Connect to TWS/IB Gateway.

`connect() -> None`

### Method `TWSBackend.disconnect`

Disconnect from TWS/IB Gateway.

`disconnect() -> None`

### Method `TWSBackend.is_connected`

Check if connected to TWS.

`is_connected() -> bool`

Returns: `bool`

### Method `TWSBackend.get_quote`

Get real-time quote snapshot.

`get_quote(contract: ContractSpec) -> Quote`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract` | `ContractSpec` |  |  |

Returns: `Quote`

### Method `TWSBackend.get_historical_bars`

Get historical OHLCV bars.

`get_historical_bars(contract: ContractSpec, duration: str, bar_size: str) -> list[BarData]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract` | `ContractSpec` |  |  |
| `duration` | `str` |  |  |
| `bar_size` | `str` |  |  |

Returns: `list[BarData]`

### Method `TWSBackend.get_options_chain`

Get options chain for an underlying symbol.

`get_options_chain(symbol: str, expiry: Optional[str] = None) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` | `str` |  |  |
| `expiry` | `Optional[str]` | `None` |  |

Returns: `list[dict]`

### Method `TWSBackend.search_contracts`

Search for contracts matching a pattern.

`search_contracts(pattern: str, sec_type: str = 'STK') -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pattern` | `str` |  |  |
| `sec_type` | `str` | `'STK'` |  |

Returns: `list[dict]`

### Method `TWSBackend.run_scanner`

Run an IBKR market scanner.

`run_scanner(scan_code: str, num_results: int = 25) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scan_code` | `str` |  |  |
| `num_results` | `int` | `25` |  |

Returns: `list[dict]`

### Method `TWSBackend.place_order`

Place a new order.

`place_order(order: OrderRequest) -> OrderStatus`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `order` | `OrderRequest` |  |  |

Returns: `OrderStatus`

### Method `TWSBackend.modify_order`

Modify an existing open order.

`modify_order(order_id: int, **changes) -> OrderStatus`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `order_id` | `int` |  |  |
| `**changes` |  | `{}` |  |

Returns: `OrderStatus`

### Method `TWSBackend.cancel_order`

Cancel an open order.

`cancel_order(order_id: int) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `order_id` | `int` |  |  |

Returns: `dict`

### Method `TWSBackend.get_open_orders`

Get all currently open orders.

`get_open_orders() -> list[OrderStatus]`

Returns: `list[OrderStatus]`

### Method `TWSBackend.get_account_summary`

Get account summary information.

`get_account_summary() -> AccountSummary`

Returns: `AccountSummary`

### Method `TWSBackend.get_positions`

Get all current positions.

`get_positions() -> list[Position]`

Returns: `list[Position]`

### Method `TWSBackend.get_pnl`

Get daily P&L breakdown.

`get_pnl() -> dict`

Returns: `dict`

### Method `TWSBackend.get_trades`

Get recent trade executions.

`get_trades(days: int = 1) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `days` | `int` | `1` |  |

Returns: `list[dict]`

### Method `TWSBackend.get_news`

Get market news, optionally filtered by symbol.

`get_news(symbol: Optional[str] = None, num_articles: int = 5) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` | `Optional[str]` | `None` |  |
| `num_articles` | `int` | `5` |  |

Returns: `list[dict]`

### Method `TWSBackend.get_fundamentals`

Get fundamental data for a symbol.

`get_fundamentals(symbol: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` | `str` |  |  |

Returns: `dict`
