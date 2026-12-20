# parrot.auth

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/auth/__init__.py)

Authentication and authorization module for AI-Parrot.

This module provides granular permission control for tools and toolkits.

## Exports

This package resolves its public names from its submodules, so they are documented on the
pages listed below rather than here.

- `AbstractPermissionResolver`
- `AgentAccessDenied`
- `AllowAllResolver`
- `AuthKind`
- `AuthorizationRequired`
- `ConfirmationConfig`
- `ConfirmationDecision`
- `ConfirmationGuard`
- `ConfirmationWindowStore`
- `CredentialBroker`
- `CredentialRequired`
- `CredentialResolver`
- `CredentialResolverFactory`
- `DataPlanePolicyGuard`
- `DatasetPolicyGuard`
- `DefaultPermissionResolver`
- `DenyAllResolver`
- `EmployeeHierarchyService`
- `EmployeeProfile`
- `EmployeeRecord`
- `Grant`
- `GrantConfig`
- `GrantGuard`
- `GrantStore`
- `GuardDecision`
- `HierarchySummary`
- `InMemoryConfirmationWindowStore`
- `InMemoryGrantStore`
- `NeedsAuth`
- `OAuthCredentialResolver`
- `PBACPermissionResolver`
- `PermissionContext`
- `PolicyRuleConfig`
- `Principal`
- `PrincipalResolver`
- `ProviderCredentialConfig`
- `ResolvedCredential`
- `RlsPredicate`
- `RlsRegistry`
- `RlsRule`
- `SessionProfile`
- `SessionProfileResolver`
- `StaticCredentialResolver`
- `StaticCredentials`
- `UserContext`
- `UserInfoService`
- `UserSession`
- `UserdataConfig`
- `bind_tool_caller`
- `build_eval_context`
- `compute_args_hash`
- `current_session_profile`
- `render_userdata`
- `resolve_principal`
- `resolve_session_user_id`
- `set_principal_resolver`
- `setup_pbac`
- `tool_caller`

## Submodules

- [`parrot.auth.agent_guard`](API-Reference-parrot.auth.agent_guard)
- [`parrot.auth.approval_token`](API-Reference-parrot.auth.approval_token)
- [`parrot.auth.audit`](API-Reference-parrot.auth.audit)
- [`parrot.auth.broker`](API-Reference-parrot.auth.broker)
- [`parrot.auth.channel_link`](API-Reference-parrot.auth.channel_link)
- [`parrot.auth.confirmation`](API-Reference-parrot.auth.confirmation)
- [`parrot.auth.context`](API-Reference-parrot.auth.context)
- [`parrot.auth.credentials`](API-Reference-parrot.auth.credentials)
- [`parrot.auth.dataplane_guard`](API-Reference-parrot.auth.dataplane_guard)
- [`parrot.auth.dataset_guard`](API-Reference-parrot.auth.dataset_guard)
- [`parrot.auth.eval_context`](API-Reference-parrot.auth.eval_context)
- [`parrot.auth.exceptions`](API-Reference-parrot.auth.exceptions)
- [`parrot.auth.grants`](API-Reference-parrot.auth.grants)
- [`parrot.auth.hierarchy`](API-Reference-parrot.auth.hierarchy)
- [`parrot.auth.identity`](API-Reference-parrot.auth.identity)
- [`parrot.auth.jira_oauth`](API-Reference-parrot.auth.jira_oauth)
- [`parrot.auth.manifest`](API-Reference-parrot.auth.manifest)
- [`parrot.auth.models`](API-Reference-parrot.auth.models)
- [`parrot.auth.o365_oauth`](API-Reference-parrot.auth.o365_oauth)
- [`parrot.auth.oauth2`](API-Reference-parrot.auth.oauth2)
- [`parrot.auth.oauth2_base`](API-Reference-parrot.auth.oauth2_base)
- [`parrot.auth.oauth2_routes`](API-Reference-parrot.auth.oauth2_routes)
- [`parrot.auth.pbac`](API-Reference-parrot.auth.pbac)
- [`parrot.auth.pending`](API-Reference-parrot.auth.pending)
- [`parrot.auth.permission`](API-Reference-parrot.auth.permission)
- [`parrot.auth.principal`](API-Reference-parrot.auth.principal)
- [`parrot.auth.resolver`](API-Reference-parrot.auth.resolver)
- [`parrot.auth.retry_safety`](API-Reference-parrot.auth.retry_safety)
- [`parrot.auth.rls_registry`](API-Reference-parrot.auth.rls_registry)
- [`parrot.auth.routes`](API-Reference-parrot.auth.routes)
- [`parrot.auth.session_identity`](API-Reference-parrot.auth.session_identity)
- [`parrot.auth.session_pdp`](API-Reference-parrot.auth.session_pdp)
- [`parrot.auth.session_profile`](API-Reference-parrot.auth.session_profile)
- [`parrot.auth.system_account`](API-Reference-parrot.auth.system_account)
- [`parrot.auth.token_exchange`](API-Reference-parrot.auth.token_exchange)
- [`parrot.auth.userinfo`](API-Reference-parrot.auth.userinfo)
