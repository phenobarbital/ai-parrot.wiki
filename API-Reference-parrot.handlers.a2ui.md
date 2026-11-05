# parrot.handlers.a2ui

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/handlers/a2ui.py)

``A2UIHandler`` — dedicated HTTP transport for A2UI R->A envelopes (FEAT-469
TASK-2573, spec §3 Module 6, goal G6).

A renderer talking directly to an agent (not through A2A) posts renderer->agent
envelopes here, at ``/api/v1/agents/{agent_id}/a2ui``. This is a **separate**
endpoint from ``AgentTalk`` (spec §8 explicitly rejected routing A2UI envelopes
through the AgentTalk POST) — it inherits ``AgentTalk`` ONLY to reuse its
``_resolve_bot``/``_get_user_session`` agent/user/session resolution methods
(spec §7: "reutiliza la resolución de agente/usuario/sesión de
AgentTalk._get_user_session"); ``post``/``get`` are fully overridden with A2UI's
own request/response shape — nothing else of AgentTalk's behavior is inherited
in practice.

Security note (spec §8 resolved OQ): ``AgentTalk`` never builds a
``PermissionContext`` at all (``grep -rn "PermissionContext(" packages/*/src``
proves it). Since G7 makes ``permission_context`` the *only* barrier before a
renderer can invoke ANY ToolManager tool, this handler builds one via
:func:`~parrot.auth.permission.build_principal_context`. ``roles`` defaults to
an empty ``frozenset()`` there, so role-gated PBAC policies **deny by
default** — the safe direction for a renderer-invocable surface, at the cost
of requiring real role claims to be threaded in before a role-gated tool will
work here.

Transport stays thin (spec §7): authenticate -> build context -> ``dispatch``
-> serialize. All protocol decisions live in :class:`A2UIRuntime`.

**Auth inheritance caveat**: ``navigator_auth``'s ``@is_authenticated()``
applies via ``setattr`` on the decorated class's own methods.  When a
subclass overrides ``post``/``get``, the wrapped version on the parent is
shadowed and the auth check is silently lost.  Therefore this class
**re-applies** ``@is_authenticated()`` and ``@user_session()`` — matching
every other ``AgentTalk`` subclass (``AgentVoiceTalk``,
``InfographicTalk``, ``AgentTranscribeOnly``).  The internal
``_authenticate()`` helper is a *secondary* gate (agent resolution + 401
on missing ``user_id``); it is **not** a substitute for the decorator,
which performs real credential verification against the auth backends.

## Class `A2UIHandler`

HTTP transport for A2UI Agent Functions (spec §3 Module 6).

Inherits ``AgentTalk`` only for ``_resolve_bot``/``_get_user_session``
(agent/user/session resolution) — ``post``/``get`` are entirely A2UI's own.

Routes (registered in ``manager.py``):
    ``POST /api/v1/agents/{agent_id}/a2ui``: dispatch one R->A envelope
        (or a JSONL/list of envelopes) and return the A->R response(s).
    ``GET /api/v1/agents/{agent_id}/a2ui``: SSE stream of queued
        ``callRendererFunction`` envelopes for the session.
    ``GET /api/v1/agents/{agent_id}/a2ui/capabilities``: the
        :func:`~parrot.outputs.a2ui.catalog.export.agent_capabilities`
        document (same one published on the Agent Card, spec §8).

### Method `A2UIHandler.post`

POST /api/v1/agents/{agent_id}/a2ui — dispatch one or more R->A envelopes.

`post() -> web.Response`

Returns: `web.Response`

### Method `A2UIHandler.get`

GET — SSE stream (default), the capabilities document (``/capabilities``),
or the FEAT-492 surfaces mirror (``/surfaces/{surface_id}``).

Path dispatch happens BEFORE any ``StreamResponse`` preparation —
``/capabilities`` and ``/surfaces/{surface_id}`` both return a plain
``web.Response``; only the default branch prepares an SSE stream.

`get() -> web.StreamResponse`

Returns: `web.StreamResponse`
