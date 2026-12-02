# parrot_formdesigner.renderers.telegram.router

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/parrot-formdesigner/src/parrot_formdesigner/renderers/telegram/router.py)

Telegram form conversation router.

An aiogram Router that handles multi-step form conversations via inline
keyboards (FSMContext) and WebApp data submissions.

## Alias `FormActionCallback`

Re-exported from [`parrot_formdesigner.renderers.telegram.models.FormActionCallback`](API-Reference-parrot_formdesigner.renderers.telegram.models).

## Alias `FormFieldCallback`

Re-exported from [`parrot_formdesigner.renderers.telegram.models.FormFieldCallback`](API-Reference-parrot_formdesigner.renderers.telegram.models).

## Class `FormFilling`

FSM state for an active form conversation.

## Alias `FormRegistry`

Re-exported from [`parrot_formdesigner.services.registry.FormRegistry`](API-Reference-parrot_formdesigner.services.registry).

## Alias `FormValidator`

Re-exported from [`parrot_formdesigner.services.validators.FormValidator`](API-Reference-parrot_formdesigner.services.validators).

## Alias `TelegramFormPayload`

Re-exported from [`parrot_formdesigner.renderers.telegram.models.TelegramFormPayload`](API-Reference-parrot_formdesigner.renderers.telegram.models).

## Class `TelegramFormRouter`

aiogram Router that handles form conversations.

Supports inline keyboard multi-step flows via FSMContext and
WebApp data reception. Can be included in any aiogram Dispatcher.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `renderer` | `TelegramRenderer` |  | TelegramRenderer for rendering forms. |
| `registry` | `FormRegistry` |  | FormRegistry for looking up forms by ID. |
| `validator` | `FormValidator \| None` | `None` | Optional FormValidator. Created if not provided. |
| `on_submit` | `Callable \| None` | `None` | Optional callback invoked after successful validation. Signature: ``async def on_submit(form_uid, data, chat_id) -> None`` (FEAT-389 — the callback receives the immutable ``form_uid``, not the mutable ``form_id`` slug). |

### Method `TelegramFormRouter.start_form`

Initiate a form conversation in the given chat.

`start_form(form_id: str, chat_id: int, bot: Bot, state: FSMContext, mode: TelegramRenderMode = TelegramRenderMode.AUTO, *, tenant: str | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form_id` | `str` |  | Human-typed slug of the form to present (public, bot-facing API — kept as ``form_id`` since external callers supply a slug, not a UUID). Resolved via :meth:`FormRegistry.get_by_slug`; every downstream step in this conversation (FSM state, hashing, re-fetching) then uses the resolved ``form.form_uid`` (FEAT-389). |
| `chat_id` | `int` |  | Telegram chat ID. |
| `bot` | `Bot` |  | aiogram Bot instance. |
| `state` | `FSMContext` |  | FSMContext for this chat. |
| `mode` | `TelegramRenderMode` | `TelegramRenderMode.AUTO` | Rendering mode override. |
| `tenant` | `str \| None` | `None` | Optional tenant slug. When ``None``, the registry falls back to its configured ``default_tenant``. |

## Alias `TelegramFormStep`

Re-exported from [`parrot_formdesigner.renderers.telegram.models.TelegramFormStep`](API-Reference-parrot_formdesigner.renderers.telegram.models).

## Alias `TelegramRenderMode`

Re-exported from [`parrot_formdesigner.renderers.telegram.models.TelegramRenderMode`](API-Reference-parrot_formdesigner.renderers.telegram.models).

## Alias `TelegramRenderer`

Re-exported from [`parrot_formdesigner.renderers.telegram.renderer.TelegramRenderer`](API-Reference-parrot_formdesigner.renderers.telegram.renderer).

## Attribute `logger`
