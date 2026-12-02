# parrot_formdesigner.services.workday_sync

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/parrot-formdesigner/src/parrot_formdesigner/services/workday_sync.py)

WorkdayIdentitySyncAdapter — stub de sincronización de identidades con Workday.

FEAT-302 Module 4 — STUB ONLY (§8 RESUELTO).

Por qué solo stub:
- FEAT-026 / FEAT-027 (Workday Identity Sync en ai-parrot) **no existen**.
- Su construcción está bloqueada por un spec prerequisito de guardrails
  ABAC/PBAC para la API de Workday y el Toolkit de Workday.
- Hasta que ese spec esté aprobado e implementado, cualquier llamada HTTP
  real a la API de Workday es prematura e insegura.

Contrato de upgrade:
- La interfaz pública (``sync_user()``) es estable; un upgrade drop-in
  a cliente real requiere únicamente:
  1. Poner ``base_url`` y ``api_key`` reales.
  2. Implementar el cuerpo HTTP en ``sync_user()`` según el contrato del
     spec de guardrails Workday.
  3. Eliminar la bandera ``stub=True`` del retorno.
- El adapter NO modifica permisos; para revocar acceso completo combinar
  con ``RBACService.revoke_all()``.

Uso::

    adapter = WorkdayIdentitySyncAdapter()  # stub
    result = await adapter.sync_user(
        "user-abc",
        action="provision",
        org_id=7,
    )
    # → {"status": "accepted", "stub": True, "action": "provision",
    #    "user_id": "user-abc", "org_id": 7}

## Class `WorkdayIdentitySyncAdapter`

Stub de sincronización de identidades hacia Workday.

Interfaz estable para upgrade drop-in cuando FEAT-026/027 estén
disponibles. Actualmente: loggea la operación y devuelve un dict
de aceptación con ``stub=True``; **cero llamadas HTTP**.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `str \| None` | `None` | URL base del endpoint Workday (ignorada en stub mode). Cuando ``None``, el adapter opera siempre en stub mode. |
| `api_key` | `str \| None` | `None` | API key para autenticación Workday (ignorada en stub mode). Cuando ``None``, no se intenta autenticación. |

### Method `WorkdayIdentitySyncAdapter.sync_user`

Stub: loggea la operación y devuelve aceptación sin llamada HTTP.

Contrato de retorno estable (no cambia al hacer upgrade):
- ``status``: siempre ``"accepted"`` (HTTP 202).
- ``stub``: ``True`` en stub mode; se elimina al implementar real.
- ``action``: la acción recibida.
- ``user_id``: el usuario afectado.
- ``org_id``: la organización de contexto.

`sync_user(user_id: str, *, action: Literal['provision', 'deprovision'], org_id: int) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  | Identificador del usuario a provisionar/desprovisionar. |
| `action` | `Literal['provision', 'deprovision']` |  | ``"provision"`` (crear acceso) o ``"deprovision"`` (revocar acceso). Para deprovisión completa combinar con ``RBACService.revoke_all()``. |
| `org_id` | `int` |  | Identificador de la organización de contexto. |

Returns: `dict[str, Any]` — Dict de aceptación::

{
    "status": "accepted",
    "stub": True,
    "action": "provision" | "deprovision",
    "user_id": str,
    "org_id": int,
}

## Attribute `logger`
