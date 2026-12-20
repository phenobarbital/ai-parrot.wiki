# parrot_tools.troc.tool

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/troc/tool.py)

TROCOperationsToolkit - KPI computation tools for TROC vending operations.

Provides specialized tools for computing operational KPIs across
TROC's kiosk fleet: burn rate, fill rate, LRW, KMR, merchandiser
workload, growth feasibility, and burn rate forecasting.

All tools accept a QuerySource-style filter dict and a group_by list,
delegating filtering logic to the toolkit rather than requiring the LLM
to generate Pandas code.

## Class `TROCOperationsToolkit`

TROC vending operations KPI toolkit.

Computes operational KPIs over pre-loaded DataFrames managed by
a DatasetManager instance. All heavy joins (e.g., restock_cycles)
are pre-computed in BigQuery/FlowTask — this toolkit only filters
and aggregates.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_manager` | `DatasetManager` |  | DatasetManager with the following datasets registered: - kiosks_daily_summary - fso_daily_summary - restock_cycles - employees_weekly (or active_employees_monthly) - warehouse_summary |
| `**kwargs` |  | `{}` |  |

### Method `TROCOperationsToolkit.compute_burn_rate`

Compute inventory burn rate (units depleted per day) for kiosks.

Burn rate measures how quickly a kiosk consumes inventory.
High burn rate indicates strong demand (a positive business signal)
but also means the kiosk needs more frequent replenishment visits.

Only days with actual depletion (inventory_depletion > 0) are
considered to avoid diluting the average with restock days.

`compute_burn_rate(filters: Optional[Dict[str, Any]] = None, group_by: Optional[List[str]] = None) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filters` | `Optional[Dict[str, Any]]` | `None` | QuerySource-style filter dict. Supported keys include warehouse_alias, warehouse_id, kiosk_id, region_id, date_range (list of [start, end] date strings). Example: {"warehouse_alias": "PHONX", "date_range": ["2026-03-01", "2026-03-31"]} |
| `group_by` | `Optional[List[str]]` | `None` | Columns to aggregate by. Example: ["warehouse_alias"] for per-warehouse burn rate. Default: per-kiosk aggregation ["kiosk_id"]. |

Returns: `ToolResult` — ToolResult with DataFrame containing avg_burn_rate, median_burn_rate, max_burn_rate, and days_with_depletion per group.

### Method `TROCOperationsToolkit.compute_fill_rate`

Compute fill rate statistics for kiosks.

Fill rate is the ratio of stocked slots to total slots (0.0 to 1.0).
A fill rate below 0.15 is functionally empty; above 0.70 is healthy.

`compute_fill_rate(filters: Optional[Dict[str, Any]] = None, group_by: Optional[List[str]] = None) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filters` | `Optional[Dict[str, Any]]` | `None` | QuerySource-style filter dict. Example: {"warehouse_alias": "ATLAN", "date_range": ["2026-03-01", "2026-03-15"]} |
| `group_by` | `Optional[List[str]]` | `None` | Aggregation columns. Example: ["warehouse_alias"] for per-warehouse, ["kiosk_id"] for per-kiosk. Default: ["warehouse_alias"]. |

Returns: `ToolResult` — ToolResult with DataFrame containing avg_fill_rate, min_fill_rate, pct_critically_low (fill_rate < 0.15), and total_kiosks per group.

### Method `TROCOperationsToolkit.compute_lrw`

Compute Lost Revenue Window (LRW) statistics.

LRW measures the hours between a kiosk becoming empty and being
restocked. Every hour a kiosk is empty represents lost revenue.
This is the strongest signal of understaffing.

`compute_lrw(filters: Optional[Dict[str, Any]] = None, group_by: Optional[List[str]] = None, exclude_abandoned: bool = True) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filters` | `Optional[Dict[str, Any]]` | `None` | QuerySource-style filter dict. Example: {"warehouse_alias": "PHONX", "date_range": ["2026-01-01", "2026-03-31"]} |
| `group_by` | `Optional[List[str]]` | `None` | Aggregation columns. Example: ["warehouse_alias"] for per-warehouse LRW. Default: ["warehouse_id"]. |
| `exclude_abandoned` | `bool` | `True` | If True (default), exclude kiosks with no restock (is_abandoned = True). Set False to include them in analysis. |

Returns: `ToolResult` — ToolResult with DataFrame containing avg_lrw_hours, median_lrw_hours, max_lrw_hours, total_cycles, abandoned_count, and total_estimated_revenue_loss per group.

### Method `TROCOperationsToolkit.compute_kmr`

Compute Kiosk-Merchandiser Ratio (KMR) per warehouse.

KMR = active_kiosks / active_merchandisers (FIELDPOK only).

IMPORTANT: KMR alone is meaningless. Always pair with LRW and burn_rate
for actionable insight. A warehouse with KMR=40 and LRW=12h is efficient.
A warehouse with KMR=25 and LRW=96h has a non-staffing problem.

`compute_kmr(filters: Optional[Dict[str, Any]] = None, group_by: Optional[List[str]] = None, period: str = 'latest') -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filters` | `Optional[Dict[str, Any]]` | `None` | QuerySource-style filter dict. Example: {"warehouse_alias": "PHONX"} |
| `group_by` | `Optional[List[str]]` | `None` | Aggregation columns. Default: ["warehouse_alias"]. |
| `period` | `str` | `'latest'` | Time period for headcount calculation. "latest" (default) uses the most recent employee snapshot. A date string "YYYY-MM-DD" uses headcount as of that date. |

Returns: `ToolResult` — ToolResult with DataFrame containing active_kiosks, active_headcount, kmr (ratio), and warehouse identifiers per group.

### Method `TROCOperationsToolkit.merchandiser_workload`

Compute merchandiser workload metrics.

Workload goes beyond simple KMR by factoring in demand intensity
(burn rate of assigned kiosks) and actual visit metrics (FSO count,
visit duration). A merchandiser with 30 high-burn kiosks has more
real work than one with 40 low-burn kiosks.

`merchandiser_workload(filters: Optional[Dict[str, Any]] = None, group_by: Optional[List[str]] = None) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filters` | `Optional[Dict[str, Any]]` | `None` | QuerySource-style filter dict. Example: {"warehouse_alias": "CMBUS", "date_range": ["2026-03-01", "2026-03-15"]} |
| `group_by` | `Optional[List[str]]` | `None` | Aggregation columns. Default: ["visitor_username"] for per-merchandiser breakdown. Use ["warehouse_alias"] for warehouse-level summary. |

Returns: `ToolResult` — ToolResult with DataFrame containing fso_count, avg_visit_length, total_delivered, avg_delivered_per_visit per group.

### Method `TROCOperationsToolkit.growth_feasibility`

Simulate growth feasibility for a warehouse.

Analyzes whether a warehouse can absorb additional kiosks without
hiring, and if not, how many merchandisers would be needed.

Presents three scenarios:
- Optimistic: current efficiency maintained, slack capacity absorbed
- Moderate: LRW increases proportionally with load
- Conservative: LRW increases faster than load (diminishing returns)

`growth_feasibility(warehouse_alias: str, additional_kiosks: int = 10, target_max_lrw_hours: float = 48.0) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `warehouse_alias` | `str` |  | Warehouse to analyze (e.g., "PHONX"). |
| `additional_kiosks` | `int` | `10` | Number of kiosks to simulate adding. Default: 10. |
| `target_max_lrw_hours` | `float` | `48.0` | Maximum acceptable LRW in hours. Default: 48. |

Returns: `ToolResult` — ToolResult with scenario analysis including current state, projected KMR, projected LRW, and hiring recommendations.

### Method `TROCOperationsToolkit.burn_rate_forecast`

Forecast when kiosks will reach empty based on current burn rate.

Uses the average daily depletion rate to project days until each
kiosk reaches zero inventory. Enables proactive replenishment
scheduling instead of reactive response to emptiness notifications.

`burn_rate_forecast(filters: Optional[Dict[str, Any]] = None, group_by: Optional[List[str]] = None, forecast_days: int = 7) -> ToolResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filters` | `Optional[Dict[str, Any]]` | `None` | QuerySource-style filter dict. Example: {"warehouse_alias": "PHONX"} |
| `group_by` | `Optional[List[str]]` | `None` | Aggregation columns. Default: ["kiosk_id", "warehouse_alias"]. |
| `forecast_days` | `int` | `7` | Number of days to look ahead. Default: 7. Kiosks predicted to empty within this window are flagged as urgent. |

Returns: `ToolResult` — ToolResult with DataFrame containing current_count, avg_burn_rate, estimated_days_to_empty, is_urgent, and projected_empty_date per kiosk.
