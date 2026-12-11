# parrot_tools.cloudsploit.ecr_collector

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/cloudsploit/ecr_collector.py)

ECR image-scan collector for CloudSploit toolkit (FEAT-165).

Implements multi-repo / tag-priority aggregation against ECR Basic Scanning,
with bounded concurrency via ``asyncio.Semaphore``.

## Alias `ECRToolkit`

Re-exported from [`parrot_tools.aws.ecr.ECRToolkit`](API-Reference-parrot_tools.aws.ecr).

## Alias `EcrCollectionPlan`

Re-exported from [`parrot_tools.cloudsploit.models.EcrCollectionPlan`](API-Reference-parrot_tools.cloudsploit.models).

## Alias `EcrCollectionResult`

Re-exported from [`parrot_tools.cloudsploit.models.EcrCollectionResult`](API-Reference-parrot_tools.cloudsploit.models).

## Alias `EcrRepoFindings`

Re-exported from [`parrot_tools.cloudsploit.models.EcrRepoFindings`](API-Reference-parrot_tools.cloudsploit.models).

## Alias `EcrRepoPlan`

Re-exported from [`parrot_tools.cloudsploit.models.EcrRepoPlan`](API-Reference-parrot_tools.cloudsploit.models).

## Class `EcrScanCollector`

Aggregate ECR vulnerability scan findings across many repos.

Orchestrates the multi-repo / tag-priority loop that was previously
implemented in the JS script ``collect_ecr_findings.js``.  For each
repo in the plan it tries the specified tags in priority order, stopping
at the first tag whose image has scan findings (first-match-wins).
Concurrency across repos is bounded by ``asyncio.Semaphore``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `aws` | `AWSInterface` |  | Pre-configured ``AWSInterface`` instance.  All ECR API calls will use the credentials and region from this instance. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `aws` |  | The ``AWSInterface`` instance used for all ECR API calls. |
| `logger` |  | Standard Python logger named after this class. |

### Method `EcrScanCollector.collect`

Run the collection plan with bounded concurrency.

For each repo in ``plan.repos``, tries its tags in priority order
(first-match-wins).  At most ``plan.concurrency`` ECR API calls are
in flight at any time.

The plan's ``region`` and ``aws_id`` are honoured: when they differ
from the collector's current ``AWSInterface``, a fresh region-scoped
interface is built for the call so probes hit the intended region
and account.  Otherwise ``self.aws`` is reused.

`collect(plan: EcrCollectionPlan) -> EcrCollectionResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `EcrCollectionPlan` |  | Validated ``EcrCollectionPlan`` loaded from YAML. |

Returns: `EcrCollectionResult` — ``EcrCollectionResult`` with per-repo findings and a ``skipped`` list for repos where every tag returned no results.

## Alias `EcrScanFinding`

Re-exported from [`parrot_tools.cloudsploit.models.EcrScanFinding`](API-Reference-parrot_tools.cloudsploit.models).

## Alias `EcrSeverity`

Re-exported from [`parrot_tools.cloudsploit.models.EcrSeverity`](API-Reference-parrot_tools.cloudsploit.models).
