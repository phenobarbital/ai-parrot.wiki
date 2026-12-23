# parrot.bots.guardrails.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/guardrails/registry.py)

Named registry for guardrail factories.

Maps short names (``"prompt_injection"``, ``"secrets"``, ...) to factory
callables so bot configuration can reference guardrails by name (or by a
``{"name": ..., "policy": {...}}`` dict, or by passing a ``Guardrail``
instance directly). See ``sdd/specs/guardrails-infrastructure.spec.md``
§2/§3 Module 1 (FEAT-396).

Built-in factory registrations are lazy: they defer importing the concrete
plugin module (``parrot.bots.guardrails.builtin.*``) until the factory is
actually called, mirroring the lazy-``pytector``-import constraint on
``PromptInjectionGuardrail`` itself (spec §3 Module 2) — registering a name
here never pulls in a plugin's heavy dependencies (or the plugin module at
all) unless that guardrail is actually requested.

## Attribute `GUARDRAIL_PRESETS`

Type: `dict[str, tuple[str, ...]]`

## Alias `Guardrail`

Re-exported from [`parrot.bots.guardrails.base.Guardrail`](API-Reference-parrot.bots.guardrails.base).

## Function `build_guardrails`

Coerce a mixed guardrail spec list into concrete ``Guardrail`` instances.

``prompt_injection`` entries are dropped when the deployment turned the
detection off (``PARROT_INJECTION_DETECTION_ENABLED=false``).

`build_guardrails(spec: list[str | dict[str, Any] | Guardrail]) -> list[Guardrail]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `list[str \| dict[str, Any] \| Guardrail]` |  | The mixed list of guardrail references. |

Returns: `list[Guardrail]` — The list of constructed (or passed-through) ``Guardrail`` instances, in the same order as ``spec``.

Raises:

- `NotImplementedError` — A reserved name was requested.
- `ValueError` — An unknown name was requested, or a dict entry is
missing ``"name"``.
- `TypeError` — An entry is not a ``str``, ``dict``, or ``Guardrail``.

## Alias `conf`

Re-exported from [`parrot.conf`](API-Reference-parrot).

## Function `expand_presets`

Replace preset names in ``spec`` with their member names, in order.

Idempotent; non-preset entries pass through unchanged. A member that is
already present elsewhere in ``spec`` (by name) is not duplicated — the
explicit entry wins, so ``["security", {"name": "jailbreak", ...}]``
yields one configured ``jailbreak``.

`expand_presets(spec: list[str | dict[str, Any] | Guardrail]) -> list[str | dict[str, Any] | Guardrail]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `list[str \| dict[str, Any] \| Guardrail]` |  |  |

Returns: `list[str | dict[str, Any] | Guardrail]`

Raises:

- `ValueError` — A preset name appears inside a dict entry.

## Attribute `logger`

## Function `register_guardrail`

Register (or replace) a named guardrail factory.

`register_guardrail(name: str, factory: Callable[..., Guardrail]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The short name used in ``guardrails=[...]`` config entries. |
| `factory` | `Callable[..., Guardrail]` |  | A callable accepting arbitrary keyword arguments (the guardrail's policy) and returning a ``Guardrail`` instance. |
