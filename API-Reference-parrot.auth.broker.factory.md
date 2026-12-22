# parrot.auth.broker.factory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/auth/broker/factory.py)

Strategy factory for the CredentialBroker (FEAT-264) and its vault-backed fallback resolvers.

## Alias `CredentialResolver`

Re-exported from [`parrot.auth.credentials.CredentialResolver`](API-Reference-parrot.auth.credentials).

## Class `CredentialResolverFactory`

Maps ``auth`` kind to a constructed :class:`CredentialResolver` strategy.

Strategies are built lazily from a :class:`ProviderCredentialConfig` and
injected dependencies.  The factory itself performs no I/O.

Supported kinds
---------------
``obo``
    OBO exchange via ``WorkIQOBOCredentialResolver``
    (``O365Client.acquire_token_on_behalf_of`` + ``VaultTokenSync``).
``oauth2``
    Generic OAuth2 3LO via :class:`~parrot.auth.credentials.OAuthCredentialResolver`.
``static_key``
    Static API-key with OOB capture via ``FirefliesCredentialResolver``
    (or any vault-backed static resolver).
``mcp``
    Thin MCP-backed strategy: reads a bearer token from vault and
    applies it per-call.  Integrated with TASK-1676.

Dependency injection
--------------------
The deps dict carries the runtime objects the factory needs to construct
resolvers (e.g. ``o365_interface``, ``vault``, ``oauth_manager``).
These are never passed via the declarative config; they are provided by
the broker builder in :meth:`CredentialBroker.from_config`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `deps` | `dict[str, Any] \| None` | `None` | Runtime dependency mapping supplied by the caller   (e.g. ``{"vault": vault_token_sync, "o365": o365_interface}``). |

### Method `CredentialResolverFactory.build`

Build a :class:`CredentialResolver` for *cfg*.

`build(cfg: ProviderCredentialConfig) -> CredentialResolver`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cfg` | `ProviderCredentialConfig` |  | Declarative provider credential configuration. |

Returns: `CredentialResolver` — A fully-constructed :class:`CredentialResolver`.

Raises:

- `ValueError` — If ``cfg.auth`` is not a supported kind.
- `KeyError` — If a required dependency is missing from *deps*.

### Method `CredentialResolverFactory.build_user_llm_key_resolver`

Build a :class:`_UserLLMKeyResolver` (FEAT-467 TASK-2516 — BYOK).

NOT wired into the ``cfg.auth``-driven :meth:`build` dispatch above:
every other strategy resolves an AGENT's credential for an
externally-declared provider (:class:`ProviderCredentialConfig`,
whose ``auth`` field is a closed ``Literal`` — ``obo``/``oauth2``/
``static_key``/``mcp``/``device_code``). BYOK resolves a SESSION
USER's own bring-your-own LLM key and has no such declarative
config; it is session-user-driven, not agent-declared. Exposed as
its own factory method so callers still obtain a resolver
uniformly through :class:`CredentialResolverFactory` (spec §3
Module 8: "registered with CredentialResolverFactory").

`build_user_llm_key_resolver() -> CredentialResolver`

Returns: `CredentialResolver` — A stateless :class:`_UserLLMKeyResolver` instance.

## Alias `ProviderCredentialConfig`

Re-exported from [`parrot.auth.credentials.ProviderCredentialConfig`](API-Reference-parrot.auth.credentials).
