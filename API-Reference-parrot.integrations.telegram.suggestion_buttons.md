# parrot.integrations.telegram.suggestion_buttons

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-integrations/src/parrot/integrations/telegram/suggestion_buttons.py)

Telegram inline-keyboard rendering of follow-up suggestion chips (FEAT-752).

``callback_data`` is capped at 64 bytes, so each button carries ``sg:<token>`` and the chip itself lives in a TTL
store keyed by that token. Only non-action chips are rendered (Telegram has no explain path).

## Attribute `BUTTONS_PER_ROW`

## Alias `CallbackData`

Re-exported from [`parrot.integrations.telegram.callbacks.CallbackData`](API-Reference-parrot.integrations.telegram.callbacks).

## Alias `InMemoryStateStore`

Re-exported from [`parrot.integrations.core.state.InMemoryStateStore`](API-Reference-parrot.integrations.core.state).

## Attribute `MAX_BUTTONS`

## Attribute `MAX_LABEL`

## Attribute `SUGGESTION_PREFIX`

## Class `SuggestionButtonStore`

Token → chip mapping with expiry. ``store`` must expose async ``set/get/delete`` (InMemoryStateStore API).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ttl_s` | `int` | `86400` |  |
| `store` | `Optional[Any]` | `None` |  |

### Method `SuggestionButtonStore.put`

Store one chip and return its token.

`put(*, prompt: str, output_mode: Optional[str], chat_id: int, user_id: int) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt` | `str` |  |  |
| `output_mode` | `Optional[str]` |  |  |
| `chat_id` | `int` |  |  |
| `user_id` | `int` |  |  |

Returns: `str`

### Method `SuggestionButtonStore.get`

Return the stored chip, or None when unknown/expired/corrupt.

`get(token: str) -> Optional[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `token` | `str` |  |  |

Returns: `Optional[dict]`

## Alias `build_inline_keyboard`

Re-exported from [`parrot.integrations.telegram.callbacks.build_inline_keyboard`](API-Reference-parrot.integrations.telegram.callbacks).

## Function `build_suggestion_keyboard`

Build a ``build_inline_keyboard`` dict for the non-action chips, or None when nothing is renderable.

Chips are read duck-typed (``label``, ``prompt``, ``output_mode``, ``kind``) so plain dicts work too.

`build_suggestion_keyboard(suggestions: Sequence[Any], store: SuggestionButtonStore, *, chat_id: int, user_id: int) -> Optional[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `suggestions` | `Sequence[Any]` |  |  |
| `store` | `SuggestionButtonStore` |  |  |
| `chat_id` | `int` |  |  |
| `user_id` | `int` |  |  |

Returns: `Optional[dict]`
