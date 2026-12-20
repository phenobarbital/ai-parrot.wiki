# parrot_tools.cloudsploit.comparator

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/cloudsploit/comparator.py)

Scan comparator for diffing two CloudSploit scan results.

## Alias `ComparisonReport`

Re-exported from [`parrot_tools.cloudsploit.models.ComparisonReport`](API-Reference-parrot_tools.cloudsploit.models).

## Class `ScanComparator`

Compares two CloudSploit scan results to track security posture changes.

### Method `ScanComparator.compare`

Compare baseline and current scan results.

`compare(baseline: ScanResult, current: ScanResult) -> ComparisonReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `baseline` | `ScanResult` |  | The earlier (reference) scan result. |
| `current` | `ScanResult` |  | The latest scan result to compare against baseline. |

Returns: `ComparisonReport` — ComparisonReport with new, resolved, unchanged, and severity-changed findings.

## Alias `ScanFinding`

Re-exported from [`parrot_tools.cloudsploit.models.ScanFinding`](API-Reference-parrot_tools.cloudsploit.models).

## Alias `ScanResult`

Re-exported from [`parrot_tools.cloudsploit.models.ScanResult`](API-Reference-parrot_tools.cloudsploit.models).
