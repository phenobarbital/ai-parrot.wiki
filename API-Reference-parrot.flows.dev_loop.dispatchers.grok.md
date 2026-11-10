# parrot.flows.dev_loop.dispatchers.grok

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/grok.py)

GrokCodeDispatcher — local coding-agent loop for xAI Grok Build models.

## Alias `DispatchLabels`

Re-exported from [`parrot.flows.dev_loop.models.DispatchLabels`](API-Reference-parrot.flows.dev_loop.models).

## Alias `GrokCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.GrokCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Class `GrokCodeDispatcher`

Local coding-agent loop tailored for Grok client and Grok Build model.

Extends LLMCodeDispatcher to leverage the local OpenAI-compatible tool loop
while binding to the custom `GrokClient` via LLMFactory and xAI SDK.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_concurrent` | `int` |  |  |
| `redis_url` | `str` |  |  |
| `stream_ttl_seconds` | `int` |  |  |

### Method `GrokCodeDispatcher.dispatch`

`dispatch(*, brief: BaseModel, profile: GrokCodeDispatchProfile, output_model: Type[T], run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, labels: Optional[DispatchLabels] = None) -> T`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  |  |
| `profile` | `GrokCodeDispatchProfile` |  |  |
| `output_model` | `Type[T]` |  |  |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `cwd` | `str` |  |  |
| `session_host` | `Optional[SessionHost]` | `None` |  |
| `labels` | `Optional[DispatchLabels]` | `None` |  |

Returns: `T`

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.LLMCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `LLMCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.llm.LLMCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.llm).

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Alias `SessionHost`

Re-exported from [`parrot.flows.dev_loop.session_state.SessionHost`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `T`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.T`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).
