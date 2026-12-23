# parrot.auth.oauth2.jira_provider

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/auth/oauth2/jira_provider.py)

Jira OAuth2 provider for the AI-Parrot integrations registry.

``JiraOAuth2Provider`` wraps the existing ``JiraOAuthManager`` (thin wrapper —
no Jira-specific business logic lives here) and the ``JiraToolkit`` factory.

## Alias `CredentialResolver`

Re-exported from [`parrot.auth.credentials.CredentialResolver`](API-Reference-parrot.auth.credentials).

## Class `JiraOAuth2Provider`

OAuth2 provider for Atlassian Jira Cloud (3LO flow).

This provider thin-wraps the existing :class:`~parrot.auth.jira_oauth.JiraOAuthManager`
and :class:`~parrot_tools.jiratoolkit.JiraToolkit`.

Register it at application startup once the ``JiraOAuthManager`` is
available::

    register_oauth2_provider(JiraOAuth2Provider(manager=jira_oauth_manager))

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manager` | `'JiraOAuthManager'` |  | The application-level ``JiraOAuthManager`` instance stored at ``app["jira_oauth_manager"]`` after startup.  Injected at provider registration time so the provider can be unit-tested with a mock. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `provider_id` | `str` | Always ``"jira"``. |
| `display_name` | `str` | Always ``"Jira"``. |
| `icon` | `str` | Material Design Icon key ``"mdi:jira"``. |
| `default_scopes` | `List[str]` | Standard Jira read/write + offline_access scopes. |
| `pbac_action_namespace` | `str` | ``"integration"``. |
| `manager` | `'JiraOAuthManager'` | Return the underlying :class:`~parrot.auth.jira_oauth.JiraOAuthManager`. |

### Method `JiraOAuth2Provider.toolkit_factory`

Build a fresh :class:`~parrot_tools.jiratoolkit.JiraToolkit` bound to
*credential_resolver*.

`toolkit_factory(credential_resolver: 'CredentialResolver') -> '_JiraToolkit'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credential_resolver` | `'CredentialResolver'` |  | Resolver that the toolkit uses to retrieve a valid access token at tool-call time. |

Returns: `'_JiraToolkit'` — class:`~parrot_tools.jiratoolkit.JiraToolkit` configured for ``auth_type="oauth2_3lo"`` with the supplied resolver.

Raises:

- `ValueError` — If ``credential_resolver`` is ``None`` (the toolkit
enforces this at construction; see jiratoolkit.py:766-770).

## Alias `JiraOAuthManager`

Re-exported from [`parrot.auth.jira_oauth.JiraOAuthManager`](API-Reference-parrot.auth.jira_oauth).

## Alias `OAuth2Provider`

Re-exported from [`parrot.auth.oauth2.registry.OAuth2Provider`](API-Reference-parrot.auth.oauth2.registry).

## Attribute `logger`
