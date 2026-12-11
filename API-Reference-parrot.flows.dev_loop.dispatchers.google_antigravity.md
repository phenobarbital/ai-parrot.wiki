# parrot.flows.dev_loop.dispatchers.google_antigravity

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/google_antigravity.py)

Google Antigravity managed-agent dispatcher (FEAT-966 M6).

Provider imports remain inside the methods that need them (FEAT-523).  The
operator probe established that a strict listing covers the whole environment
and does not carry hashes, so this module builds manifest hashes from downloaded
remote bytes before it permits any local application.

## Alias `AttemptTelemetry`

Re-exported from [`parrot.flows.dev_loop.models.telemetry.AttemptTelemetry`](API-Reference-parrot.flows.dev_loop.models.telemetry).

## Alias `CONVENTIONS_PREAMBLE`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.CONVENTIONS_PREAMBLE`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `DispatchExecutionError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchExecutionError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `GoogleAntigravityDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.google_antigravity.GoogleAntigravityDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.google_antigravity).

## Class `GoogleAntigravityDispatcher`

sdd-coder seat over GeminiClient.run_managed_agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_concurrent` | `int` |  |  |
| `redis_url` | `str` |  |  |
| `stream_ttl_seconds` | `int` |  |  |

## Alias `LLMCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.llm.LLMCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.llm).

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Alias `PROJECT_ROOT`

Re-exported from [`parrot.flows.dev_loop.dispatchers.antigravity_remote.PROJECT_ROOT`](API-Reference-parrot.flows.dev_loop.dispatchers.antigravity_remote).

## Alias `RemoteEntry`

Re-exported from [`parrot.flows.dev_loop.dispatchers.antigravity_remote.RemoteEntry`](API-Reference-parrot.flows.dev_loop.dispatchers.antigravity_remote).

## Alias `RemoteFidelityError`

Re-exported from [`parrot.flows.dev_loop.dispatchers.antigravity_remote.RemoteFidelityError`](API-Reference-parrot.flows.dev_loop.dispatchers.antigravity_remote).

## Alias `RemoteManifest`

Re-exported from [`parrot.flows.dev_loop.dispatchers.antigravity_remote.RemoteManifest`](API-Reference-parrot.flows.dev_loop.dispatchers.antigravity_remote).

## Alias `SCRATCH_ROOT`

Re-exported from [`parrot.flows.dev_loop.dispatchers.antigravity_remote.SCRATCH_ROOT`](API-Reference-parrot.flows.dev_loop.dispatchers.antigravity_remote).

## Alias `build_baseline`

Re-exported from [`parrot.flows.dev_loop.dispatchers.antigravity_remote.build_baseline`](API-Reference-parrot.flows.dev_loop.dispatchers.antigravity_remote).

## Alias `diff_manifests`

Re-exported from [`parrot.flows.dev_loop.dispatchers.antigravity_remote.diff_manifests`](API-Reference-parrot.flows.dev_loop.dispatchers.antigravity_remote).

## Alias `load_project_conventions`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.load_project_conventions`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `load_subagent_definition`

Re-exported from [`parrot.flows.dev_loop._subagent_defs.load_subagent_definition`](API-Reference-parrot.flows.dev_loop._subagent_defs).

## Alias `parse_task_files`

Re-exported from [`parrot.flows.dev_loop.sdd_coder.fidelity.parse_task_files`](API-Reference-parrot.flows.dev_loop.sdd_coder.fidelity).

## Alias `usage_attribution`

Re-exported from [`parrot.observability.context.usage_attribution`](API-Reference-parrot.observability.context).

## Alias `validate_remote_diff`

Re-exported from [`parrot.flows.dev_loop.dispatchers.antigravity_remote.validate_remote_diff`](API-Reference-parrot.flows.dev_loop.dispatchers.antigravity_remote).
