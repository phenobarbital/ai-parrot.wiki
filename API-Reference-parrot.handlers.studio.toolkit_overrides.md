# parrot.handlers.studio.toolkit_overrides

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/handlers/studio/toolkit_overrides.py)

Per-user toolkit override endpoints (FEAT-593): /agents/{name}/toolkits/{slug}/me.

## Alias `AgentToolingStore`

Re-exported from [`parrot.handlers.studio.tooling_store.AgentToolingStore`](ref:parrot.handlers.studio.tooling_store).

## Alias `SECRET_MASK`

Re-exported from [`parrot.tools.spec.SECRET_MASK`](ref:parrot.tools.spec).

## Alias `ServerManagedParamsRejected`

Re-exported from [`parrot.handlers.studio.tooling_store.ServerManagedParamsRejected`](ref:parrot.handlers.studio.tooling_store).

## Alias `StudioBaseView`

Re-exported from [`parrot.handlers.studio._base.StudioBaseView`](ref:parrot.handlers.studio._base).

## Alias `StudioError`

Re-exported from [`parrot.handlers.studio.models.StudioError`](ref:parrot.handlers.studio.models).

## Class `StudioUserToolkitOverrideHandler`

GET/PUT/DELETE the caller's override. No owner check; PBAC ``astudio:toolkits:override``.

### Method `StudioUserToolkitOverrideHandler.get`

Return the caller's masked override and current overridable parameters.

`get()`

### Method `StudioUserToolkitOverrideHandler.put`

Save the caller's overridable parameters and vault their secret values.

`put()`

### Method `StudioUserToolkitOverrideHandler.delete`

Remove the caller's override and its user-scoped vault credential.

`delete()`

## Alias `ToolkitConfigService`

Re-exported from [`parrot.handlers.toolkit_persistence.ToolkitConfigService`](ref:parrot.handlers.toolkit_persistence).

## Alias `UserToolkitOverride`

Re-exported from [`parrot.handlers.toolkit_persistence.UserToolkitOverride`](ref:parrot.handlers.toolkit_persistence).

## Alias `delete_vault_credential`

Re-exported from [`parrot.security.vault_utils.delete_vault_credential`](ref:parrot.security.vault_utils).

## Alias `reject_server_managed`

Re-exported from [`parrot.handlers.studio.tooling_store.reject_server_managed`](ref:parrot.handlers.studio.tooling_store).

## Alias `retrieve_vault_credential`

Re-exported from [`parrot.security.vault_utils.retrieve_vault_credential`](ref:parrot.security.vault_utils).

## Alias `secret_paths`

Re-exported from [`parrot.tools.config_schema.secret_paths`](ref:parrot.tools.config_schema).

## Alias `store_vault_credential`

Re-exported from [`parrot.security.vault_utils.store_vault_credential`](ref:parrot.security.vault_utils).

## Alias `toolkit_override_vault_name`

Re-exported from [`parrot.tools.spec.toolkit_override_vault_name`](ref:parrot.tools.spec).
