# parrot.bots.internal_call

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/internal_call.py)

Re-entrancy guard for internal LLM calls made while a turn is prepared.

Some framework internals (the intent router's LLM fallbacks, the store
router's LLM ranking) call ``self.invoke()`` while an ``ask()`` /
``ask_stream()`` turn is being assembled. ``invoke()`` otherwise delegates to
``ask()``, which would recurse into routing and run tools on a prompt that
embeds user text. This module marks such a call: ``invoke()`` then makes a
bare LLM call, and an ``ask()`` / ``ask_stream()`` reached anyway skips
output-mode resolution and intent routing.

The flag is a :class:`contextvars.ContextVar`, so it propagates into tasks
created inside the guard (e.g. by ``asyncio.wait_for``) and never leaks
across concurrent turns.

## Function `in_internal_llm_call`

Return whether the current context is an internal LLM call.

`in_internal_llm_call() -> bool`

Returns: `bool` — ``True`` inside :func:`internal_llm_call`, ``False`` otherwise.

## Function `internal_llm_call`

Mark the current context as an internal LLM call.

Inside the ``with`` block :func:`in_internal_llm_call` returns ``True``;
the flag is reset with the token on exit, including when the block
raises. Nesting is allowed: an inner block restores the outer ``True``.

`internal_llm_call() -> Iterator[None]`

Returns: `Iterator[None]`
