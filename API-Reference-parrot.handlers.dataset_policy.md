# parrot.handlers.dataset_policy

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/dataset_policy.py)

Dataset PBAC for session DatasetManagers, shared by AgentTalk and the dataset endpoints.

A configured policy that raises or cannot be evaluated refuses the request. Where navigator-auth offers no
``DATASET`` resource type, or no security guardian is configured, there is no dataset policy to apply.

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.DatasetManager`](API-Reference-parrot.tools.dataset_manager).

## Class `DatasetPolicyError`

The configured dataset policy could not be applied, so the catalog must not be used.

## Attribute `POLICY_ERROR_MESSAGE`

## Alias `build_eval_context`

Re-exported from [`parrot.auth.eval_context.build_eval_context`](API-Reference-parrot.auth.eval_context).

## Function `filter_datasets_for_request`

Hide from a session catalog every dataset the caller may not query.

Covers every registered dataset, loaded or not, and composites that join a denied dataset. A denial
is not a deletion: denied entries are set aside on the manager and come back once the policy allows
them again. Never pass an agent's own DatasetManager: the catalog is modified in place.

`filter_datasets_for_request(dataset_manager: DatasetManager, request: web.Request, logger: logging.Logger) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_manager` | `DatasetManager` |  | The session catalog. |
| `request` | `web.Request` |  | The current request, whose app carries the security guardian. |
| `logger` | `logging.Logger` |  | Caller's logger. |

Returns: `List[str]` — The names of this catalog the caller may not query.

Raises:

- `DatasetPolicyError` — The policy is configured but could not be evaluated or applied.

## Alias `find_composite`

Re-exported from [`parrot.tools.dataset_manager.sources.composite.find_composite`](API-Reference-parrot.tools.dataset_manager.sources.composite).
