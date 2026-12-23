# parrot.handlers.models.bots

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/models/bots.py)

Backward-compatible re-export of the bot models.

``BotModel`` and its companions moved to core :mod:`parrot.models.bots` so that
``parrot.bots`` (and everything that imports it, e.g. ``wikitoolkit``) no longer
depends on the ai-parrot-server distribution at import time. Import from
``parrot.models.bots`` in new code.

## Alias `BotModel`

Re-exported from [`parrot.models.bots.BotModel`](API-Reference-parrot.models.bots).

## Alias `ChatbotFeedback`

Re-exported from [`parrot.models.bots.ChatbotFeedback`](API-Reference-parrot.models.bots).

## Alias `ChatbotUsage`

Re-exported from [`parrot.models.bots.ChatbotUsage`](API-Reference-parrot.models.bots).

## Alias `FeedbackType`

Re-exported from [`parrot.models.bots.FeedbackType`](API-Reference-parrot.models.bots).

## Alias `PromptCategory`

Re-exported from [`parrot.models.bots.PromptCategory`](API-Reference-parrot.models.bots).

## Alias `PromptLibrary`

Re-exported from [`parrot.models.bots.PromptLibrary`](API-Reference-parrot.models.bots).

## Alias `create_bot`

Re-exported from [`parrot.models.bots.create_bot`](API-Reference-parrot.models.bots).

## Alias `created_at`

Re-exported from [`parrot.models.bots.created_at`](API-Reference-parrot.models.bots).
