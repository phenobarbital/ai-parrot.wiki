# parrot.integrations.a2ui_resume

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/a2ui_resume.py)

Per-channel A2UI deep-link resume helper (Module 8, channel half).

Deep links on baked surfaces resume the ORIGINATING channel/session. TASK-1735 shipped
:class:`~parrot.outputs.a2ui.deeplink.DeepLinkService` and the web route; this helper
encapsulates the shared per-channel resume flow (consume → structured user message →
inject → friendly failure) used by the Telegram and MS Teams wrappers, so each wrapper
only needs a thin detection hook.

The action is injected as a **structured user message** (not dispatched) — action
dispatch / ActionRouter is FEAT-B.

## Class `ChannelDeepLinkResume`

Shared per-channel deep-link resume flow for Telegram / MS Teams.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `service` | `DeepLinkService` |  |  |
| `channel` | `str` |  |  |
| `logger` | `Optional[logging.Logger]` | `None` |  |

### Method `ChannelDeepLinkResume.resume`

Consume ``token`` and inject the action into the original session.

`resume(token: str, *, inject: Injector) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  | The opaque deep-link token from the inbound channel event. |
| `inject` | `Injector` |  | Async callable that injects the structured message into the originating session (``session_id``/``user_id``/``agent_id``/``query``). |

Returns: `dict[str, Any]` — ``{"ok": True, "session_id": ..., "result": ...}`` on success, or ``{"ok": False, "reply": <friendly message>}`` on expired/replayed tokens.

## Function `build_structured_message`

Serialize a resumed action into a structured user-message query string.

Mirrors the web route (TASK-1735): tagged so downstream recognizes it as an A2UI
action resume rather than free-form user text. Uses the same ``"a2ui_action"``
tag (and v1.0 ``action`` envelope shape, FEAT-470 G6) as the Adaptive Cards
native-input submit path (``parrot.integrations.msteams.wrapper``, TASK-2545)
so both ends of the pipe agree on one wire contract.

`build_structured_message(action_payload: dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `action_payload` | `dict[str, Any]` |  |  |

Returns: `str`
