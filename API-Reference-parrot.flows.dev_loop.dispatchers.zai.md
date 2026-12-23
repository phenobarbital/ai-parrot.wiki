# parrot.flows.dev_loop.dispatchers.zai

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/zai.py)

ZaiCodeDispatcher — local coding-agent loop bound to ``ZaiClient`` / GLM-5.2.

## Alias `DispatchLabels`

Re-exported from [`parrot.flows.dev_loop.models.DispatchLabels`](API-Reference-parrot.flows.dev_loop.models).

## Alias `LLMCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.llm.LLMCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.llm).

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Alias `SessionHost`

Re-exported from [`parrot.flows.dev_loop.session_state.SessionHost`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `T`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.T`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `ZaiCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.ZaiCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Class `ZaiCodeDispatcher`

Local coding-agent loop bound to ``ZaiClient`` / GLM-5.2.

Extends ``LLMCodeDispatcher`` to reuse the inherited local tool loop,
Redis event streaming, cwd-safety guard, and output validation, while
overriding the completion-args and chat-completion hooks so requests
carry Z.ai-native ``thinking``/``reasoning_effort`` parameters instead
of the Nvidia-style ``extra_body.chat_template_kwargs`` block emitted
by the base class.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_concurrent` | `int` |  |  |
| `redis_url` | `str` |  |  |
| `stream_ttl_seconds` | `int` |  |  |

### Method `ZaiCodeDispatcher.dispatch`

`dispatch(*, brief: BaseModel, profile: ZaiCodeDispatchProfile, output_model: Type[T], run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, labels: Optional[DispatchLabels] = None) -> T`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  |  |
| `profile` | `ZaiCodeDispatchProfile` |  |  |
| `output_model` | `Type[T]` |  |  |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `cwd` | `str` |  |  |
| `session_host` | `Optional[SessionHost]` | `None` |  |
| `labels` | `Optional[DispatchLabels]` | `None` |  |

Returns: `T`
