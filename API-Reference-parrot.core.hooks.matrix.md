# parrot.core.hooks.matrix

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/core/hooks/matrix.py)

Matrix protocol hook for AutonomousOrchestrator.

This module is a thin compatibility shim.  The concrete ``MatrixHook``
implementation lives in the satellite package ``ai-parrot-integrations``
(``parrot.integrations.matrix.hook``) and self-registers with
:class:`~parrot.core.hooks.base.HookRegistry` when that package is
imported.

Usage
-----
Install ``ai-parrot-integrations[matrix]`` and import the hook module
to trigger self-registration::

    import parrot.integrations.matrix.hook  # auto-registers MatrixHook
    from parrot.core.hooks import MatrixHook  # resolved via HookRegistry

.. deprecated::
    Direct use of this module is discouraged.  Use the
    :class:`~parrot.core.hooks.base.HookRegistry` instead.

## Class `MatrixHook`

Compatibility shim for MatrixHook.

Delegates lifecycle calls to the concrete implementation registered
in :class:`~parrot.core.hooks.base.HookRegistry` under the key
``"matrix"``.

If ``ai-parrot-integrations[matrix]`` is not installed, ``start()``
raises :class:`ImportError` with installation guidance.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `MatrixHookConfig` |  | Matrix hook configuration. |
| `**kwargs` | `Any` | `{}` | Extra keyword arguments forwarded to :class:`BaseHook`. |

### Method `MatrixHook.set_callback`

Forward callback to delegate if already created.

`set_callback(callback: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `callback` | `Any` |  |  |

### Method `MatrixHook.start`

Start the concrete Matrix hook implementation.

`start() -> None`

### Method `MatrixHook.stop`

Stop the concrete Matrix hook implementation.

`stop() -> None`

### Method `MatrixHook.send_reply`

Forward send_reply to the concrete delegate if available.

`send_reply(room_id: str, message: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `room_id` | `str` |  | Target Matrix room ID. |
| `message` | `str` |  | Message text. |

Returns: `bool` — True if the reply was sent, False otherwise.

## Attribute `logger`
