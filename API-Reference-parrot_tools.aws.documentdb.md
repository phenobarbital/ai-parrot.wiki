# parrot_tools.aws.documentdb

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/aws/documentdb.py)

AWS DocumentDB Toolkit for AI-Parrot.

Provides inspection and management of DocumentDB clusters, instances,
snapshots, logs, and events.

## Alias `AbstractToolkit`

Re-exported from [`parrot_tools.toolkit.AbstractToolkit`](ref:parrot_tools.toolkit).

## Class `CreateSnapshotInput`

Input for creating a manual DocumentDB cluster snapshot.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `str` |  | DocumentDB cluster identifier to snapshot |
| `snapshot_identifier` | `str` |  | Name for the new cluster snapshot |
| `tags` | `Optional[Dict[str, str]]` |  | Tags to assign to the snapshot |

## Class `DescribeEventsInput`

Input for listing DocumentDB operational events.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source_identifier` | `Optional[str]` |  | Cluster or instance identifier to filter events |
| `source_type` | `str` |  | Source type: db-cluster, db-instance, db-parameter-group, db-cluster-snapshot |
| `duration_minutes` | `int` |  | How far back to look in minutes (default 1440 = 24h, max ~14 days) |
| `event_categories` | `Optional[List[str]]` |  | Filter by event categories (e.g. ['availability', 'failure', 'notification']) |
| `limit` | `int` |  | Maximum number of events to return |

## Class `DocumentDBToolkit`

Toolkit for managing AWS DocumentDB clusters, instances, and snapshots.

Each public method is exposed as a separate tool with the `aws_docdb_` prefix.

Available Operations:
- aws_docdb_list_clusters: List DocumentDB clusters
- aws_docdb_get_cluster_details: Get cluster details
- aws_docdb_list_instances: List instances in a cluster
- aws_docdb_get_instance_details: Get instance details
- aws_docdb_start_cluster: Start a stopped cluster
- aws_docdb_stop_cluster: Stop a running cluster
- aws_docdb_reboot_instance: Reboot a cluster instance
- aws_docdb_list_snapshots: List cluster snapshots
- aws_docdb_create_snapshot: Create a manual cluster snapshot
- aws_docdb_list_log_files: List available DB log files
- aws_docdb_download_log: Download DB log file content
- aws_docdb_describe_events: List operational events/alerts

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws_id` | `str` | `'default'` |  |
| `region_name` | `Optional[str]` | `None` |  |
| `**kwargs` |  | `{}` |  |

### Method `DocumentDBToolkit.aws_docdb_list_clusters`

List DocumentDB clusters with pagination.

`aws_docdb_list_clusters(limit: int = 100, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` | `100` |  |
| `next_token` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `DocumentDBToolkit.aws_docdb_get_cluster_details`

Get detailed information about a specific DocumentDB cluster.

`aws_docdb_get_cluster_details(cluster_identifier: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `DocumentDBToolkit.aws_docdb_list_instances`

List DocumentDB instances belonging to a cluster.

`aws_docdb_list_instances(cluster_identifier: str, limit: int = 100, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `str` |  |  |
| `limit` | `int` | `100` |  |
| `next_token` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `DocumentDBToolkit.aws_docdb_get_instance_details`

Get detailed information about a specific DocumentDB instance.

`aws_docdb_get_instance_details(instance_identifier: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_identifier` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `DocumentDBToolkit.aws_docdb_start_cluster`

Start a stopped DocumentDB cluster.

`aws_docdb_start_cluster(cluster_identifier: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `DocumentDBToolkit.aws_docdb_stop_cluster`

Stop a running DocumentDB cluster.

`aws_docdb_stop_cluster(cluster_identifier: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `DocumentDBToolkit.aws_docdb_reboot_instance`

Reboot a DocumentDB instance.

`aws_docdb_reboot_instance(instance_identifier: str, force_failover: bool = False) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_identifier` | `str` |  |  |
| `force_failover` | `bool` | `False` |  |

Returns: `Dict[str, Any]`

### Method `DocumentDBToolkit.aws_docdb_list_snapshots`

List DocumentDB cluster snapshots with optional filtering.

`aws_docdb_list_snapshots(cluster_identifier: Optional[str] = None, snapshot_type: Optional[str] = None, limit: int = 100, next_token: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `Optional[str]` | `None` |  |
| `snapshot_type` | `Optional[str]` | `None` |  |
| `limit` | `int` | `100` |  |
| `next_token` | `Optional[str]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `DocumentDBToolkit.aws_docdb_create_snapshot`

Create a manual DocumentDB cluster snapshot.

`aws_docdb_create_snapshot(cluster_identifier: str, snapshot_identifier: str, tags: Optional[Dict[str, str]] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `str` |  |  |
| `snapshot_identifier` | `str` |  |  |
| `tags` | `Optional[Dict[str, str]]` | `None` |  |

Returns: `Dict[str, Any]`

### Method `DocumentDBToolkit.aws_docdb_list_log_files`

List available DB log files for a DocumentDB instance.

`aws_docdb_list_log_files(instance_identifier: str, filename_contains: Optional[str] = None, last_written_after: Optional[int] = None, limit: int = 100) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_identifier` | `str` |  |  |
| `filename_contains` | `Optional[str]` | `None` |  |
| `last_written_after` | `Optional[int]` | `None` |  |
| `limit` | `int` | `100` |  |

Returns: `Dict[str, Any]`

### Method `DocumentDBToolkit.aws_docdb_download_log`

Download a portion of a DocumentDB log file.

`aws_docdb_download_log(instance_identifier: str, log_file_name: str, marker: Optional[str] = None, number_of_lines: int = 500) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_identifier` | `str` |  |  |
| `log_file_name` | `str` |  |  |
| `marker` | `Optional[str]` | `None` |  |
| `number_of_lines` | `int` | `500` |  |

Returns: `Dict[str, Any]`

### Method `DocumentDBToolkit.aws_docdb_describe_events`

List DocumentDB operational events and alerts.

`aws_docdb_describe_events(source_identifier: Optional[str] = None, source_type: str = 'db-cluster', duration_minutes: int = 1440, event_categories: Optional[List[str]] = None, limit: int = 100) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_identifier` | `Optional[str]` | `None` |  |
| `source_type` | `str` | `'db-cluster'` |  |
| `duration_minutes` | `int` | `1440` |  |
| `event_categories` | `Optional[List[str]]` | `None` |  |
| `limit` | `int` | `100` |  |

Returns: `Dict[str, Any]`

## Class `DownloadLogInput`

Input for downloading DocumentDB log file content.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_identifier` | `str` |  | DocumentDB instance identifier |
| `log_file_name` | `str` |  | Log file name from list_log_files |
| `marker` | `Optional[str]` |  | Pagination marker for large log files |
| `number_of_lines` | `int` |  | Maximum number of lines to download |

## Class `GetClusterDetailsInput`

Input for getting DocumentDB cluster details.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `str` |  | DocumentDB cluster identifier |

## Class `GetInstanceDetailsInput`

Input for getting DocumentDB instance details.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_identifier` | `str` |  | DocumentDB instance identifier |

## Class `ListClusterInstancesInput`

Input for listing instances in a DocumentDB cluster.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `str` |  | DocumentDB cluster identifier to list instances for |
| `limit` | `int` |  | Maximum number of instances to return (AWS allows 20-100) |
| `next_token` | `Optional[str]` |  | Pagination token from a previous response |

## Class `ListClustersInput`

Input for listing DocumentDB clusters.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `int` |  | Maximum number of clusters to return (AWS allows 20-100) |
| `next_token` | `Optional[str]` |  | Pagination token from a previous response |

## Class `ListLogFilesInput`

Input for listing available DB log files.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_identifier` | `str` |  | DocumentDB instance identifier |
| `filename_contains` | `Optional[str]` |  | Filter log files by filename substring (e.g. 'audit', 'slow', 'profiler') |
| `last_written_after` | `Optional[int]` |  | Only return files written after this POSIX timestamp (milliseconds) |
| `limit` | `int` |  | Maximum number of log files to return |

## Class `ListSnapshotsInput`

Input for listing DocumentDB cluster snapshots.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `Optional[str]` |  | Filter snapshots by cluster identifier |
| `snapshot_type` | `Optional[str]` |  | Filter by snapshot type (automated, manual, shared, public) |
| `limit` | `int` |  | Maximum number of snapshots to return (AWS allows 20-100) |
| `next_token` | `Optional[str]` |  | Pagination token from a previous response |

## Class `RebootInstanceInput`

Input for rebooting a DocumentDB instance.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_identifier` | `str` |  | DocumentDB instance identifier to reboot |
| `force_failover` | `bool` |  | Whether to force a failover (for Multi-AZ clusters) |

## Class `StartClusterInput`

Input for starting a DocumentDB cluster.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `str` |  | DocumentDB cluster identifier to start |

## Class `StopClusterInput`

Input for stopping a DocumentDB cluster.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cluster_identifier` | `str` |  | DocumentDB cluster identifier to stop |

## Alias `tool_schema`

Re-exported from [`parrot_tools.decorators.tool_schema`](ref:parrot_tools.decorators).
