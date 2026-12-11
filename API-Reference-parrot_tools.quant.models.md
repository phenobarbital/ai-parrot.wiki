# parrot_tools.quant.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/quant/models.py)

Pydantic models for QuantToolkit input/output contracts.

These models define the data structures used across all quantitative
analysis functions: risk metrics, correlation, Piotroski F-Score,
volatility analytics, and stress testing.

## Class `AssetRiskInput`

Input for single-asset risk metrics.

Used by compute_risk_metrics() to calculate VaR, CVaR, beta,
Sharpe ratio, and maximum drawdown for a single asset.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `list[float]` |  | Daily return series for the asset |
| `benchmark_returns` | `list[float] \| None` |  | Benchmark returns for beta calculation (e.g., SPY) |
| `risk_free_rate` | `float` |  | Annualized risk-free rate |
| `annualization_factor` | `int` |  | Trading days per year (252 for stocks, 365 for crypto) |

## Class `CorrelationInput`

Input for correlation analysis.

Used by compute_correlation_matrix() to calculate pairwise
correlations between multiple assets.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `price_data` | `dict[str, list[float]]` |  | Dict of {symbol: [close_prices]} for each asset |
| `method` | `Literal['pearson', 'spearman', 'kendall']` |  | Correlation method to use |
| `returns_based` | `bool` |  | If True, convert prices to returns before correlating (recommended) |

## Class `PiotroskiInput`

Input for Piotroski F-Score calculation.

Used by calculate_piotroski_score() to evaluate company financial
health using 9 accounting criteria.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `quarterly_financials` | `dict[str, float]` |  | Current quarter financial data (net_income, total_assets, etc.) |
| `prior_year_financials` | `dict[str, float]` |  | Prior year data for YoY comparison (current_ratio, gross_margin, etc.) |

## Class `PortfolioRiskInput`

Input for portfolio-level risk computation.

Used by compute_portfolio_risk() to calculate VaR, CVaR, beta,
Sharpe ratio, and other portfolio-level metrics.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `returns_data` | `dict[str, list[float]]` |  | Dict of {symbol: [daily_returns]} for each position |
| `weights` | `list[float]` |  | Position weights (must sum to 1.0) |
| `symbols` | `list[str]` |  | Symbol names matching returns_data keys |
| `confidence` | `float` |  | VaR confidence level (e.g., 0.95 for 95%) |
| `risk_free_rate` | `float` |  | Annualized risk-free rate (e.g., 0.04 for 4%) |
| `annualization_factor` | `int` |  | Trading days per year (252 for stocks, 365 for crypto) |

### Method `PortfolioRiskInput.validate_weights`

Validate that weights sum to 1.0 and match symbols length.

`validate_weights() -> PortfolioRiskInput`

Returns: `PortfolioRiskInput`

## Class `PortfolioRiskOutput`

Output from portfolio risk calculation.

Contains portfolio-level risk metrics for use in AnalystReport
and ExecutorConstraints validation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `var_1d_95_pct` | `float` |  | 1-day portfolio VaR at 95% confidence as percentage |
| `var_1d_99_pct` | `float` |  | 1-day portfolio VaR at 99% confidence as percentage |
| `cvar_1d_95_pct` | `float` |  | 1-day portfolio CVaR at 95% confidence as percentage |
| `portfolio_volatility` | `float` |  | Annualized portfolio volatility |
| `portfolio_beta` | `float \| None` |  | Portfolio beta relative to benchmark |
| `portfolio_sharpe` | `float` |  | Annualized portfolio Sharpe ratio |
| `max_drawdown` | `float` |  | Maximum portfolio drawdown as decimal |
| `net_exposure` | `float` |  | Net exposure (long - short) as decimal |
| `gross_exposure` | `float` |  | Gross exposure (\|long\| + \|short\|) as decimal |

## Class `RiskMetricsOutput`

Output from single-asset risk calculation.

Contains all computed risk metrics for a single asset.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `volatility_annual` | `float` |  | Annualized volatility (standard deviation of returns) |
| `beta` | `float \| None` |  | Beta relative to benchmark (None if no benchmark provided) |
| `sharpe_ratio` | `float` |  | Annualized Sharpe ratio (excess return / volatility) |
| `max_drawdown` | `float` |  | Maximum drawdown as decimal (e.g., -0.25 for -25%) |
| `var_95` | `float` |  | 1-day Value at Risk at 95% confidence (decimal) |
| `var_99` | `float` |  | 1-day Value at Risk at 99% confidence (decimal) |
| `cvar_95` | `float` |  | Conditional VaR (Expected Shortfall) at 95% confidence |

## Class `StressScenario`

A single stress test scenario definition.

Used by stress_test_portfolio() to define hypothetical or historical
shock scenarios with percentage changes per asset.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Scenario name (e.g., 'covid_crash_2020', 'rate_hike_shock') |
| `description` | `str \| None` |  | Human-readable description of the scenario |
| `asset_shocks` | `dict[str, float]` |  | Dict of {symbol: shock_pct} where shock_pct is decimal (e.g., -0.34 for -34%) |
