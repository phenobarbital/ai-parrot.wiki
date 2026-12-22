# parrot.flows.dev_loop.dispatchers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/__init__.py)

Code-agent dispatchers — orchestration glue between AgentsFlow and each
supported LLM coding backend (FEAT-129/270/375).

Originally a single ``dispatcher.py`` module; split into a sub-package
(renamed ``dispatchers``) so each LLM client's dispatcher lives in its own
file: ``claude.py``, ``codex.py``, ``gemini.py``, ``google_coding.py``,
``llm.py`` (the local OpenAI-compatible base loop), ``grok.py``, ``zai.py``,
``moonshot.py``, and ``mantle.py`` (the FEAT-486 read-only counter-reviewer
over the bedrock-mantle endpoint). Shared exceptions, the ``DevLoopCodeDispatcher``
protocol, and the session-host dual-publish shim live in ``_shared.py``.

This ``__init__`` re-exports every public name that used to live on
``parrot.flows.dev_loop.dispatcher``.

## Alias `ClaudeCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.claude.ClaudeCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.claude).

## Alias `CodexCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.codex.CodexCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.codex).

## Alias `DevLoopCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DevLoopCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `DispatchExecutionError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchExecutionError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `DispatchOutputValidationError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchOutputValidationError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `GeminiCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.gemini.GeminiCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.gemini).

## Alias `GoogleAntigravityDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.google_antigravity.GoogleAntigravityDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.google_antigravity).

## Alias `GoogleCodingDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.google_coding.GoogleCodingDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.google_coding).

## Alias `GoogleCompatCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.google_compat.GoogleCompatCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.google_compat).

## Alias `GrokCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.grok.GrokCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.grok).

## Alias `LLMCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.llm.LLMCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.llm).

## Alias `MantleAdversarialReviewDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.mantle.MantleAdversarialReviewDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.mantle).

## Alias `MoonshotCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.moonshot.MoonshotCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.moonshot).

## Alias `NovaAdversarialReviewDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.nova.NovaAdversarialReviewDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.nova).

## Alias `NovaCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.nova.NovaCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.nova).

## Alias `ZaiCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.zai.ZaiCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.zai).
