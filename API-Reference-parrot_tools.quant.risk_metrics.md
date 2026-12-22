# parrot_tools.quant.risk_metrics

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/quant/risk_metrics.py)

Risk Metrics Engine for QuantToolkit.

Provides comprehensive risk calculations for single assets and portfolios:
- VaR (Value at Risk) - parametric and historical methods
- CVaR (Conditional VaR / Expected Shortfall)
- Beta vs benchmark
- Sharpe ratio
- Maximum drawdown
- Rolling metrics

## Alias `AssetRiskInput`

Re-exported from [`parrot_tools.quant.models.AssetRiskInput`](API-Reference-parrot_tools.quant.models).

## Alias `PortfolioRiskInput`

Re-exported from [`parrot_tools.quant.models.PortfolioRiskInput`](API-Reference-parrot_tools.quant.models).

## Alias `PortfolioRiskOutput`

Re-exported from [`parrot_tools.quant.models.PortfolioRiskOutput`](API-Reference-parrot_tools.quant.models).

## Alias `RiskMetricsOutput`

Re-exported from [`parrot_tools.quant.models.RiskMetricsOutput`](API-Reference-parrot_tools.quant.models).

## Function `compute_beta`

Beta = Cov(asset, benchmark) / Var(benchmark).

`compute_beta(asset_returns: np.ndarray, benchmark_returns: np.ndarray) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `asset_returns` | `np.ndarray` |  | Asset daily returns. |
| `benchmark_returns` | `np.ndarray` |  | Benchmark daily returns. |

Returns: `float` — Beta coefficient.

Raises:

- `ValueError` — If arrays have different lengths.

## Function `compute_cvar`

Conditional VaR (Expected Shortfall).

Average of returns beyond the VaR threshold.
CVaR is always more conservative (more negative) than VaR.

`compute_cvar(returns: np.ndarray, confidence: float = 0.95) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `np.ndarray` |  | Array of daily returns. |
| `confidence` | `float` | `0.95` | Confidence level. |

Returns: `float` — CVaR as a decimal (negative value indicates loss).

## Function `compute_exposure`

Compute net and gross exposure from weights.

`compute_exposure(weights: list[float]) -> dict[str, float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `weights` | `list[float]` |  | List of position weights (negative for short). |

Returns: `dict[str, float]` — Dictionary with net_exposure and gross_exposure.

## Function `compute_max_drawdown`

Maximum drawdown from cumulative returns.

`compute_max_drawdown(returns: np.ndarray) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `np.ndarray` |  | Array of daily returns. |

Returns: `float` — Maximum drawdown as a decimal (negative value).

## Function `compute_portfolio_cvar`

Portfolio CVaR (Expected Shortfall).

`compute_portfolio_cvar(returns_df: pd.DataFrame, weights: np.ndarray, confidence: float = 0.95) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns_df` | `pd.DataFrame` |  | DataFrame with asset returns. |
| `weights` | `np.ndarray` |  | Portfolio weights. |
| `confidence` | `float` | `0.95` | Confidence level. |

Returns: `float` — Portfolio CVaR as a decimal.

## Function `compute_portfolio_risk`

Compute all risk metrics for a portfolio.

`compute_portfolio_risk(inp: PortfolioRiskInput) -> PortfolioRiskOutput`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `inp` | `PortfolioRiskInput` |  | PortfolioRiskInput with returns data, weights, and symbols. |

Returns: `PortfolioRiskOutput` — PortfolioRiskOutput with all computed metrics.

## Function `compute_portfolio_var_historical`

Portfolio VaR using historical simulation.

Computes portfolio returns for each day and takes the empirical percentile.

`compute_portfolio_var_historical(returns_df: pd.DataFrame, weights: np.ndarray, confidence: float = 0.95) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns_df` | `pd.DataFrame` |  | DataFrame with asset returns. |
| `weights` | `np.ndarray` |  | Portfolio weights. |
| `confidence` | `float` | `0.95` | Confidence level. |

Returns: `float` — Portfolio VaR as a decimal.

## Function `compute_portfolio_var_parametric`

Portfolio VaR using variance-covariance method.

portfolio_var = z * sqrt(w' * Cov * w)

`compute_portfolio_var_parametric(returns_df: pd.DataFrame, weights: np.ndarray, confidence: float = 0.95) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns_df` | `pd.DataFrame` |  | DataFrame with asset returns (columns are assets). |
| `weights` | `np.ndarray` |  | Portfolio weights. |
| `confidence` | `float` | `0.95` | Confidence level. |

Returns: `float` — Portfolio VaR as a decimal.

## Function `compute_returns`

Convert price series to daily returns.

`compute_returns(prices: list[float]) -> np.ndarray`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prices` | `list[float]` |  | List of closing prices. |

Returns: `np.ndarray` — Array of daily returns (pct_change).

## Function `compute_rolling_metrics`

Compute rolling risk metrics.

`compute_rolling_metrics(returns: np.ndarray, window: int = 20, risk_free_rate: float = 0.04, annualization_factor: int = 252, benchmark_returns: np.ndarray | None = None) -> dict[str, np.ndarray]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `np.ndarray` |  | Array of daily returns. |
| `window` | `int` | `20` | Rolling window size. |
| `risk_free_rate` | `float` | `0.04` | Annualized risk-free rate. |
| `annualization_factor` | `int` | `252` | Trading days per year. |
| `benchmark_returns` | `np.ndarray \| None` | `None` | Optional benchmark for beta calculation. |

Returns: `dict[str, np.ndarray]` — Dictionary with rolling metrics arrays: - rolling_vol: Rolling annualized volatility - rolling_sharpe: Rolling Sharpe ratio - rolling_var_95: Rolling 95% VaR - rolling_beta: Rolling beta (if benchmark provided)

## Function `compute_sharpe_ratio`

Annualized Sharpe ratio.

Sharpe = (annualized_return - risk_free_rate) / annualized_volatility

`compute_sharpe_ratio(returns: np.ndarray, risk_free_rate: float = 0.04, annualization_factor: int = 252) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `np.ndarray` |  | Array of daily returns. |
| `risk_free_rate` | `float` | `0.04` | Annualized risk-free rate (e.g., 0.04 for 4%). |
| `annualization_factor` | `int` | `252` | Trading days per year (252 for stocks, 365 for crypto). |

Returns: `float` — Annualized Sharpe ratio.

## Function `compute_single_asset_risk`

Compute all risk metrics for a single asset.

`compute_single_asset_risk(inp: AssetRiskInput) -> RiskMetricsOutput`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `inp` | `AssetRiskInput` |  | AssetRiskInput with returns and optional benchmark. |

Returns: `RiskMetricsOutput` — RiskMetricsOutput with all computed metrics.

## Function `compute_var_historical`

Historical VaR using empirical percentile.

`compute_var_historical(returns: np.ndarray, confidence: float = 0.95) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `np.ndarray` |  | Array of daily returns. |
| `confidence` | `float` | `0.95` | Confidence level (e.g., 0.95 for 95%). |

Returns: `float` — VaR as a decimal (negative value indicates loss).

## Function `compute_var_parametric`

Parametric VaR assuming normal distribution.

VaR_alpha = mu + z_alpha * sigma

Where z_alpha is the z-score for the (1-confidence) quantile.

`compute_var_parametric(returns: np.ndarray, confidence: float = 0.95) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `np.ndarray` |  | Array of daily returns. |
| `confidence` | `float` | `0.95` | Confidence level (e.g., 0.95 for 95%). |

Returns: `float` — VaR as a decimal (negative value indicates loss).

## Function `compute_volatility_annual`

Annualized volatility.

`compute_volatility_annual(returns: np.ndarray, annualization_factor: int = 252) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `np.ndarray` |  | Array of daily returns. |
| `annualization_factor` | `int` | `252` | Trading days per year. |

Returns: `float` — Annualized volatility.
