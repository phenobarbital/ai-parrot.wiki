# parrot.flows.dev_loop.dispatchers

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/__init__.py)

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

Re-exported from [`parrot.flows.dev_loop.dispatchers.claude.ClaudeCodeDispatcher`](ref:parrot.flows.dev_loop.dispatchers.claude).

## Alias `CodexCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.codex.CodexCodeDispatcher`](ref:parrot.flows.dev_loop.dispatchers.codex).

## Alias `DevLoopCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DevLoopCodeDispatcher`](ref:parrot.flows.dev_loop.dispatchers._shared).

## Alias `DispatchExecutionError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchExecutionError`](ref:parrot.flows.dev_loop.dispatchers._shared).

## Alias `DispatchOutputValidationError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchOutputValidationError`](ref:parrot.flows.dev_loop.dispatchers._shared).

## Alias `GeminiCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.gemini.GeminiCodeDispatcher`](ref:parrot.flows.dev_loop.dispatchers.gemini).

## Alias `GoogleCodingDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.google_coding.GoogleCodingDispatcher`](ref:parrot.flows.dev_loop.dispatchers.google_coding).

## Alias `GoogleCompatCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.google_compat.GoogleCompatCodeDispatcher`](ref:parrot.flows.dev_loop.dispatchers.google_compat).

## Alias `GrokCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.grok.GrokCodeDispatcher`](ref:parrot.flows.dev_loop.dispatchers.grok).

## Alias `LLMCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.llm.LLMCodeDispatcher`](ref:parrot.flows.dev_loop.dispatchers.llm).

## Alias `MantleAdversarialReviewDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.mantle.MantleAdversarialReviewDispatcher`](ref:parrot.flows.dev_loop.dispatchers.mantle).

## Alias `MoonshotCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.moonshot.MoonshotCodeDispatcher`](ref:parrot.flows.dev_loop.dispatchers.moonshot).

## Alias `NovaAdversarialReviewDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.nova.NovaAdversarialReviewDispatcher`](ref:parrot.flows.dev_loop.dispatchers.nova).

## Alias `NovaCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.nova.NovaCodeDispatcher`](ref:parrot.flows.dev_loop.dispatchers.nova).

## Alias `ZaiCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.zai.ZaiCodeDispatcher`](ref:parrot.flows.dev_loop.dispatchers.zai).
