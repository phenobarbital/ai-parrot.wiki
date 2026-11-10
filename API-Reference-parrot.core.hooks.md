# parrot.core.hooks

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/core/hooks/__init__.py)

External hooks system for AutonomousOrchestrator.

FEAT-317: the generic hooks layer (``BaseHook``, ``HookRegistry``,
``HookManager``, ``HookableAgent``, models, ``SchedulerHook``,
``FileWatchdogHook``, and the broker hooks) was extracted to
``navigator_eventbus.hooks`` (FEAT-312/FEAT-316). This module re-exports
that surface and lazy-loads ai-parrot's own integration hooks (jira,
github, sharepoint, whatsapp, matrix, imap, messaging, postgres,
file_upload), which stay local.

All concrete hook imports are lazy to avoid pulling in heavy
transitive dependencies (asyncpg, watchdog, apscheduler, aioimaplib,
azure-identity, etc.) at package import time.

## Alias `BaseHook`

Re-exported from `navigator_eventbus.hooks.BaseHook`.

## Alias `BrokerHookConfig`

Re-exported from `navigator_eventbus.hooks.BrokerHookConfig`.

## Alias `FileUploadHookConfig`

Re-exported from `navigator_eventbus.hooks.FileUploadHookConfig`.

## Alias `FileWatchdogHookConfig`

Re-exported from `navigator_eventbus.hooks.FileWatchdogHookConfig`.

## Alias `GitHubWebhookConfig`

Re-exported from `navigator_eventbus.hooks.GitHubWebhookConfig`.

## Alias `HookEvent`

Re-exported from `navigator_eventbus.hooks.HookEvent`.

## Alias `HookManager`

Re-exported from `navigator_eventbus.hooks.HookManager`.

## Alias `HookRegistry`

Re-exported from `navigator_eventbus.hooks.HookRegistry`.

## Alias `HookType`

Re-exported from `navigator_eventbus.hooks.HookType`.

## Alias `HookableAgent`

Re-exported from `navigator_eventbus.hooks.HookableAgent`.

## Alias `IMAPHookConfig`

Re-exported from `navigator_eventbus.hooks.IMAPHookConfig`.

## Alias `JiraWebhookConfig`

Re-exported from `navigator_eventbus.hooks.JiraWebhookConfig`.

## Alias `MatrixHookConfig`

Re-exported from `navigator_eventbus.hooks.MatrixHookConfig`.

## Alias `MessagingHook`

Re-exported from `navigator_eventbus.hooks.MessagingHook`.

## Alias `MessagingHookConfig`

Re-exported from `navigator_eventbus.hooks.MessagingHookConfig`.

## Alias `PostgresHookConfig`

Re-exported from `navigator_eventbus.hooks.PostgresHookConfig`.

## Alias `SchedulerHookConfig`

Re-exported from `navigator_eventbus.hooks.SchedulerHookConfig`.

## Alias `SharePointHookConfig`

Re-exported from `navigator_eventbus.hooks.SharePointHookConfig`.

## Alias `TransitionAction`

Re-exported from `navigator_eventbus.hooks.TransitionAction`.

## Alias `TransitionActionType`

Re-exported from `navigator_eventbus.hooks.TransitionActionType`.

## Alias `WhatsAppRedisHookConfig`

Re-exported from `navigator_eventbus.hooks.WhatsAppRedisHookConfig`.

## Alias `create_crew_whatsapp_hook`

Re-exported from `navigator_eventbus.hooks.create_crew_whatsapp_hook`.

## Alias `create_multi_agent_whatsapp_hook`

Re-exported from `navigator_eventbus.hooks.create_multi_agent_whatsapp_hook`.

## Alias `create_simple_whatsapp_hook`

Re-exported from `navigator_eventbus.hooks.create_simple_whatsapp_hook`.
