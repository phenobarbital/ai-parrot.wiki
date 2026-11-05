# parrot.auth.oauth2

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/auth/oauth2/__init__.py)

OAuth2 integration package for AI-Parrot.

Provides a registry of OAuth2 providers, Pydantic wire models, and the
``IntegrationsService`` that orchestrates connect / enable / disconnect flows
for the web AgentChat channel.

Channel constant
----------------
``_WEB_CHANNEL`` mirrors the ``_TELEGRAM_CHANNEL = "telegram"`` constant in
``parrot.integrations.telegram.jira_commands`` and is used to tag OAuth2
state payloads that originate from the web channel.

## Alias `AuthRequiredEnvelope`

Re-exported from [`parrot.auth.oauth2.models.AuthRequiredEnvelope`](API-Reference-parrot.auth.oauth2.models).

## Alias `ChannelLinkPreview`

Re-exported from [`parrot.auth.oauth2.models.ChannelLinkPreview`](API-Reference-parrot.auth.oauth2.models).

## Alias `ChannelNotifier`

Re-exported from [`parrot.auth.oauth2.events.ChannelNotifier`](API-Reference-parrot.auth.oauth2.events).

## Alias `ChannelNotifierRegistry`

Re-exported from [`parrot.auth.oauth2.events.ChannelNotifierRegistry`](API-Reference-parrot.auth.oauth2.events).

## Alias `ConnectInitRequest`

Re-exported from [`parrot.auth.oauth2.models.ConnectInitRequest`](API-Reference-parrot.auth.oauth2.models).

## Alias `ConnectInitResponse`

Re-exported from [`parrot.auth.oauth2.models.ConnectInitResponse`](API-Reference-parrot.auth.oauth2.models).

## Alias `ConnectionEvent`

Re-exported from [`parrot.auth.oauth2.events.ConnectionEvent`](API-Reference-parrot.auth.oauth2.events).

## Alias `ConnectionEventPublisher`

Re-exported from [`parrot.auth.oauth2.events.ConnectionEventPublisher`](API-Reference-parrot.auth.oauth2.events).

## Alias `DescriptorOAuth2Provider`

Re-exported from [`parrot.auth.oauth2.descriptor.DescriptorOAuth2Provider`](API-Reference-parrot.auth.oauth2.descriptor).

## Alias `DisconnectResponse`

Re-exported from [`parrot.auth.oauth2.models.DisconnectResponse`](API-Reference-parrot.auth.oauth2.models).

## Alias `EnableResponse`

Re-exported from [`parrot.auth.oauth2.models.EnableResponse`](API-Reference-parrot.auth.oauth2.models).

## Alias `IntegrationDescriptor`

Re-exported from [`parrot.auth.oauth2.models.IntegrationDescriptor`](API-Reference-parrot.auth.oauth2.models).

## Alias `IntegrationsService`

Re-exported from [`parrot.auth.oauth2.service.IntegrationsService`](API-Reference-parrot.auth.oauth2.service).

## Alias `JiraOAuth2Provider`

Re-exported from [`parrot.auth.oauth2.jira_provider.JiraOAuth2Provider`](API-Reference-parrot.auth.oauth2.jira_provider).

## Alias `OAuth2Provider`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2Provider`](API-Reference-parrot.auth.oauth2.registry).

## Alias `OAuth2ProviderDescriptor`

Re-exported from [`parrot.auth.oauth2.descriptor.OAuth2ProviderDescriptor`](API-Reference-parrot.auth.oauth2.descriptor).

## Alias `OAuth2ProviderRegistry`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2ProviderRegistry`](API-Reference-parrot.auth.oauth2.registry).

## Alias `RefreshPolicy`

Re-exported from [`parrot.auth.oauth2.descriptor.RefreshPolicy`](API-Reference-parrot.auth.oauth2.descriptor).

## Alias `StandardOAuth2Manager`

Re-exported from [`parrot.auth.oauth2.descriptor.StandardOAuth2Manager`](API-Reference-parrot.auth.oauth2.descriptor).

## Alias `UsersIntegrationRow`

Re-exported from [`parrot.auth.oauth2.models.UsersIntegrationRow`](API-Reference-parrot.auth.oauth2.models).

## Alias `list_users_integrations`

Re-exported from [`parrot.auth.oauth2.persistence.list_users_integrations`](API-Reference-parrot.auth.oauth2.persistence).

## Alias `register_descriptor_providers`

Re-exported from [`parrot.auth.oauth2.descriptor.register_descriptor_providers`](API-Reference-parrot.auth.oauth2.descriptor).

## Alias `register_oauth2_provider`

Re-exported from [`parrot.auth.oauth2.registry.register_oauth2_provider`](API-Reference-parrot.auth.oauth2.registry).
