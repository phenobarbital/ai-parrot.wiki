# parrot.handlers.openai_compat

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/openai_compat.py)

OpenAI-compatible streaming chat-completions endpoint (FEAT-247).

Exposes an OpenAI-compatible surface so LiveAvatar FULL Mode can call
ai-parrot directly as its **Custom LLM**, removing the frontend from the
LLM<->avatar relay loop (FEAT-248 built the FULL mode session lifecycle;
this module adds the missing wire protocol on top of it):

    POST /v1/chat/completions/{session_id}
        OpenAI-compatible chat-completions endpoint.  ``session_id`` is baked
        into the URL path (minted by ``/full/start``, see
        ``handlers/avatar_fullmode.py`` + TASK-1875) and ``agent`` is passed
        as a query parameter.  Authenticated via a static ``Authorization:
        Bearer <token>`` shared secret (server-to-server call from
        LiveAvatar's infra, not a browser session).

        ``stream=true`` (LiveAvatar's mode) emits OpenAI
        ``chat.completion.chunk`` SSE deltas backed by
        :meth:`AbstractBot.ask_stream`, flattened through
        :class:`SpeakableFlattener` so markdown never leaks into the TTS
        pipeline, and terminates with ``data: [DONE]``.  ``stream=false``
        returns a single JSON completion.

        Structured output on the final ``AIMessage`` (data/code/tool_calls)
        is published via the shared FEAT-249 Mode-B bifurcation function
        (``avatar_fullmode.publish_bifurcated_output``) so it still reaches
        the AgentChat WS side channel — the SAME function
        ``AgentTalk._maybe_publish_bifurcated_output`` (``handlers/agent.py``)
        delegates to, so the logic lives in exactly one place. See
        :func:`_publish_bifurcated_output`.

    GET /v1/models
        Minimal OpenAI-compatible model listing: one "model" per registered
        agent name. Requires the same bearer-token auth as the completions
        endpoint — the agent registry is not public information.

Lazy/defensive: this module has no optional-extra dependency of its own (no
liveavatar import at module scope), so it is always importable; TASK-1876
wires ``register_openai_compat_routes`` into ``manager.py`` under the
standard defensive ``ImportError`` guard used by the other optional route
groups.

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](API-Reference-parrot.models.responses).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.base.AbstractBot`](API-Reference-parrot.bots.base).

## Class `ChatCompletionRequest`

OpenAI-compatible chat-completions request (subset we honour).

Unrecognised fields (``temperature``, ``top_p``, ``max_tokens``, etc.)
are tolerated but ignored — ``model`` is informational only since the
agent is resolved from the URL's per-session route, not from this body.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` | `''` | Informational; agent resolved from URL |
| `messages` | `List[ChatMessage]` |  |  |
| `stream` | `bool` | `False` |  |

## Class `ChatMessage`

A single OpenAI-style chat message.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `role` | `str` |  | 'system' \| 'user' \| 'assistant' |
| `content` | `str` | `''` | Message text content |

## Alias `FULLMODE_SESSIONS_KEY`

Re-exported from [`parrot.handlers.avatar_fullmode.FULLMODE_SESSIONS_KEY`](API-Reference-parrot.handlers.avatar_fullmode).

## Attribute `OPENAI_COMPAT_BEARER_TOKEN_ENV`

## Class `OpenAIChatCompletions`

``POST /v1/chat/completions/{session_id}`` — OpenAI-compatible endpoint.

Bridges LiveAvatar FULL Mode's Custom LLM calls to
:meth:`AbstractBot.ask_stream`, reusing the FEAT-249 Mode-B bifurcation
pattern for structured outputs and :class:`SpeakableFlattener` so
markdown never reaches LiveAvatar's TTS.

### Method `OpenAIChatCompletions.post`

Handle a chat-completions request (streaming or non-streaming).

`post() -> Union[web.StreamResponse, web.Response]`

Returns: `Union[web.StreamResponse, web.Response]`

## Class `OpenAIModels`

``GET /v1/models`` — minimal OpenAI-compatible model listing.

Reports one "model" per agent registered on the ``BotManager``. Requires
the same bearer-token auth as ``OpenAIChatCompletions`` — the agent
registry is not public information for a server-to-server endpoint.

### Method `OpenAIModels.get`

List available agents as OpenAI-style model entries.

`get() -> web.Response`

Returns: `web.Response`

## Function `register_openai_compat_routes`

Register the OpenAI-compat chat-completions and models routes.

Unlike ``register_fullmode_routes``, this module has no optional-extra
import of its own at module scope, so it has no guard to run here;
TASK-1876 wires this function into ``manager.py`` under the standard
defensive ``ImportError`` pattern used for the other optional route
groups (the guard covers the caller failing to import this module at
all, e.g. if a future dependency of this file becomes optional).

`register_openai_compat_routes(router: Any) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `router` | `Any` |  | The aiohttp ``UrlDispatcher`` to register routes on. |

Returns: `bool` — ``True`` — routes are always registered when this function runs.
