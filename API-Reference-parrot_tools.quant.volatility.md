# parrot_tools.quant.volatility

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/quant/volatility.py)

Volatility Analytics for QuantToolkit.

Provides volatility analysis for sentiment and risk monitoring:
- Realized volatility estimators (close-to-close, Parkinson, Garman-Klass)
- Volatility cone analysis (percentile ranks across windows)
- IV vs RV spread analysis with regime classification

Volatility Estimator Comparison:
- Close-to-Close: Most common, uses return standard deviation
- Parkinson (1980): Uses high-low range, ~5x more efficient
- Garman-Klass (1980): Uses OHLC, most efficient estimator

## Function `classify_term_structure`

Classify volatility term structure shape.

`classify_term_structure(term_structure: dict) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `term_structure` | `dict` |  | Result from compute_volatility_term_structure. |

Returns: `str` — "contango" (normal), "backwardation" (inverted), or "flat".

## Function `compute_iv_rv_spread`

Compute IV vs RV spread and classify the regime.

- IV >> RV: Fear premium is elevated (contrarian buy signal)
- IV << RV: Complacency (contrarian sell signal)
- IV ≈ RV: Normal regime

`compute_iv_rv_spread(implied_vol: float, realized_vol_series: list[float], window: int = 20) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `implied_vol` | `float` |  | Current implied volatility (annualized, from options). |
| `realized_vol_series` | `list[float]` |  | Historical realized vol series. |
| `window` | `int` | `20` | Window for current RV calculation. |

Returns: `dict` — Dictionary with: - implied_vol: float - realized_vol: float - spread: float (IV - RV) - spread_pct: float ((IV - RV) / RV * 100) - percentile: float (where current spread falls historically) - regime: "fear_premium" | "complacent" | "normal"

## Function `compute_realized_volatility`

Compute rolling realized volatility.

Methods:
- close_to_close: Standard deviation of returns (most common)
- parkinson: Uses high-low range, ~5x more efficient than close-to-close
- garman_klass: Uses OHLC, most efficient estimator

`compute_realized_volatility(returns: list[float], window: int = 20, annualization: int = 252, method: Literal['close_to_close', 'parkinson', 'garman_klass'] = 'close_to_close', ohlc_data: dict[str, list[float]] | None = None) -> list[float]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `list[float]` |  | Daily return series (for close_to_close method). |
| `window` | `int` | `20` | Rolling window size. |
| `annualization` | `int` | `252` | 252 for stocks, 365 for crypto. |
| `method` | `Literal['close_to_close', 'parkinson', 'garman_klass']` | `'close_to_close'` | Volatility estimator method. |
| `ohlc_data` | `dict[str, list[float]] \| None` | `None` | Required for parkinson/garman_klass. Format: {"high": [], "low": [], "open": [], "close": []} |

Returns: `list[float]` — List of rolling annualized volatility values.

Raises:

- `ValueError` — If method requires ohlc_data but not provided.

## Function `compute_volatility_cone`

Compute percentile ranks of current volatility across multiple windows.

Answers: "Is current 20-day vol high or low relative to history?"

`compute_volatility_cone(returns: list[float], windows: list[int] | None = None, annualization: int = 252) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `list[float]` |  | Daily return series. |
| `windows` | `list[int] \| None` | `None` | List of window sizes to analyze. Default: [10, 20, 30, 60, 90, 120]. |
| `annualization` | `int` | `252` | Annualization factor. |

Returns: `dict` — Dictionary with structure: {
window: {
    "current": float,
    "percentile": float (0-100),
    "min": float,
    "max": float,
    "median": float,
} }

## Function `compute_volatility_single`

Compute single volatility value from returns.

`compute_volatility_single(returns: list[float], annualization: int = 252) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `list[float]` |  | Return series. |
| `annualization` | `int` | `252` | Annualization factor. |

Returns: `float` — Annualized volatility.

## Function `compute_volatility_term_structure`

Compute volatility across different time horizons.

`compute_volatility_term_structure(returns: list[float], windows: list[int] | None = None, annualization: int = 252) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `returns` | `list[float]` |  | Daily return series. |
| `windows` | `list[int] \| None` | `None` | List of window sizes. Default: [5, 10, 20, 60, 120]. |
| `annualization` | `int` | `252` | Annualization factor. |

Returns: `dict` — Dictionary with {window: volatility}.

## Function `interpret_iv_rv_spread`

Interpret IV/RV spread results.

`interpret_iv_rv_spread(spread_result: dict) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spread_result` | `dict` |  | Result from compute_iv_rv_spread. |

Returns: `str` — Interpretation string with trading implications.

## Function `interpret_volatility_cone`

Interpret volatility cone results.

`interpret_volatility_cone(cone_result: dict) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cone_result` | `dict` |  | Result from compute_volatility_cone. |

Returns: `str` — Interpretation string.
