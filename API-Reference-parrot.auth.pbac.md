# parrot.auth.pbac

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/auth/pbac.py)

PBAC (Policy-Based Access Control) setup and initialization for AI-Parrot.

This module provides the synchronous ``setup_pbac()`` helper that boots the full
PBAC stack during application startup and wires it into the aiohttp app.

Typical usage in app.py::

    from parrot.auth.pbac import setup_pbac

    pdp, evaluator, guardian = setup_pbac(app, policy_dir="policies")
    if evaluator is not None:
        resolver = PBACPermissionResolver(evaluator=evaluator)
        bot_manager.set_default_resolver(resolver)

## Alias `DataPlanePolicyGuard`

Re-exported from [`parrot.auth.dataplane_guard.DataPlanePolicyGuard`](API-Reference-parrot.auth.dataplane_guard).

## Alias `PARROT_SAAS_MODE`

Re-exported from [`parrot.conf.PARROT_SAAS_MODE`](API-Reference-parrot.conf).

## Alias `RlsRegistry`

Re-exported from [`parrot.auth.rls_registry.RlsRegistry`](API-Reference-parrot.auth.rls_registry).

## Attribute `logger`

## Function `setup_dataplane_guard`

Build and register the default FEAT-598 data-plane authorization guard.

Runs :func:`setup_pbac` and, when it yields a working
``PolicyEvaluator``, wraps it in a fresh :class:`DataPlanePolicyGuard`
(backed by a fresh :class:`~parrot.auth.rls_registry.RlsRegistry`),
registers it as ``app["dataplane_guard"]``, and returns it.

When PBAC cannot initialize (``setup_pbac`` returns ``(None, None,
None)`` — e.g. navigator-auth is not installed or no policy directory
exists), this function sets **nothing** on ``app`` and returns
``None``. Linked A2UI surfaces (FEAT-598) must keep answering 403
(``LinkedGuardRequired``) in that state — wiring a guard that itself
fails open without navigator-auth would silently disable the owner
check, so absence of the key is the safe default on bare installs.

Idempotent: an existing ``app["dataplane_guard"]`` (set by a prior call,
a test, or an operator) is respected and returned unchanged.

`setup_dataplane_guard(app: web.Application, *, policy_dir: str = 'policies', cache_ttl: int = 30) -> Optional[DataPlanePolicyGuard]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp ``web.Application`` to register the guard into. |
| `policy_dir` | `str` | `'policies'` | Path to the PBAC policy directory. Defaults to ``"policies"`` (see :data:`parrot.conf.PARROT_PBAC_POLICY_DIR`). |
| `cache_ttl` | `int` | `30` | Seconds before a cached policy decision expires. Passed straight through to :func:`setup_pbac`. |

Returns: `Optional[DataPlanePolicyGuard]` — The registered :class:`DataPlanePolicyGuard`, or ``None`` when PBAC is unavailable.

Raises:

- `RuntimeError` — Propagated from :func:`setup_pbac` when
``PARROT_SAAS_MODE=true`` and PBAC initialization fails
(fail-closed startup — never silently disables enforcement).

## Function `setup_pbac`

Initialize the PBAC engine and register it with the aiohttp application.

Performs the following steps:
1. Validates that the policy directory exists.
2. Creates a ``YAMLStorage`` pointing at that directory.
3. Creates ``PolicyEvaluator`` with short TTL cache (default 30s) for
   time-dependent policy freshness.
4. Loads YAML policies via ``PolicyLoader.load_from_directory()``.
5. Creates ``PDP(storage=yaml_storage)`` and attaches the evaluator.
6. Calls ``PDP.setup(app)`` which registers:
   - ``app['security']`` → ``Guardian`` instance
   - ``app['abac']`` → ``PDP`` instance
   - ABAC middleware
   - ``POST /api/v1/abac/check`` (and other ABAC endpoints)

Graceful degradation (legacy / ``PARROT_SAAS_MODE=false``): if
*policy_dir* does not exist, the imports fail (navigator-auth not
installed), or policy/PDP initialization raises, the function logs a
warning/error and returns ``(None, None, None)``.  The application
continues running with the existing default resolver (fail-open).

Fail-closed (``PARROT_SAAS_MODE=true``): the same failure conditions
instead raise ``RuntimeError`` (with the original failure cause in the
message) so a misconfigured SaaS deployment fails loudly at startup
instead of silently degrading to an unprotected default resolver.

Example::

    pdp, evaluator, guardian = setup_pbac(
        app,
        policy_dir="/etc/parrot/policies",
        cache_ttl=30,
    )

`setup_pbac(app: web.Application, policy_dir: str = 'policies', cache_ttl: int = 30, default_effect: Optional[object] = None) -> 'tuple[Optional[PDP], Optional[PolicyEvaluator], Optional[Guardian]]'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  | The aiohttp ``web.Application`` to register PBAC into. |
| `policy_dir` | `str` | `'policies'` | Path to directory containing ``*.yaml`` policy files. Defaults to ``"policies"`` (relative to the working directory). |
| `cache_ttl` | `int` | `30` | Seconds before a cached policy decision expires. Use 30s (default) to support time-sensitive policies like business-hours restrictions. |
| `default_effect` | `Optional[object]` | `None` | Default ``PolicyEffect`` when no policy matches. Defaults to ``PolicyEffect.DENY`` (deny-by-default security model). |

Returns: `'tuple[Optional[PDP], Optional[PolicyEvaluator], Optional[Guardian]]'` — A tuple ``(pdp, evaluator, guardian)`` where all three are not None when PBAC was successfully initialized.  Returns ``(None, None, None)`` if the policy directory is missing, empty, or imports fail.
