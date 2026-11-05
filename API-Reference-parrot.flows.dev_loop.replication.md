# parrot.flows.dev_loop.replication

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/replication.py)

Captura y replicación del error de un bug, antes de investigarlo.

``log_sources`` trae logs ya escritos. Esto hace lo otro: leer el trace que
pegó quien reporta, y **volver a provocar** el error contra un entorno para
verlo de primera mano — estado, cuerpo y traceback observados, no relatados.

Es lo que ``BugIntakeNode`` declaraba como su razón de ser ("severity
classification, stack-trace parsing") y no implementaba.

El objetivo del blanco es un **entorno** (dev, staging), no la app corriendo
en la máquina de quien pide: reproducir contra el entorno donde el 500 pasa
de verdad evita montar el servicio y su base localmente para cada bug.

## Class `ReplicationResult`

Lo que pasó al intentar reproducir el error.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `attempted` | `bool` | `False` |  |
| `reproduced` | `bool` | `False` |  |
| `target` | `str` | `''` |  |
| `url` | `str` | `''` |  |
| `method` | `str` | `'GET'` |  |
| `status` | `Optional[int]` | `None` |  |
| `body_excerpt` | `str` | `''` |  |
| `trace` | `Optional[StackTrace]` | `None` |  |
| `error` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `attempted` | `bool` | `False` | Si se llegó a hacer el request. |
| `reproduced` | `bool` | `False` | Si se observó una respuesta de error (>= 500). |
| `target` | `str` | `''` | Nombre del entorno. |
| `url` | `str` | `''` | URL exacta que se pidió. |
| `method` | `str` | `'GET'` | Método HTTP usado. |
| `status` | `Optional[int]` | `None` | Código devuelto. |
| `body_excerpt` | `str` | `''` | Comienzo del cuerpo de la respuesta. |
| `trace` | `Optional[StackTrace]` | `None` | Traceback encontrado en el cuerpo, si vino. |
| `error` | `str` | `''` | Por qué no se pudo intentar o completar. |

### Method `ReplicationResult.summary`

Una línea para el brief.

`summary() -> str`

Returns: `str`

## Class `ReplicationTarget`

Entorno contra el que reproducir el error.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `str` |  |  |
| `name` | `str` | `'dev'` |  |
| `headers` | `Dict[str, str]` | `dict()` |  |
| `timeout_seconds` | `float` | `30.0` |  |
| `verify_ssl` | `bool` | `True` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `str` |  | Raíz del servicio (``https://dev.example.com``). |
| `name` | `str` | `'dev'` | Etiqueta del entorno, para documentar contra qué se reprodujo. |
| `headers` | `Dict[str, str]` | `field(default_factory=dict)` | Cabeceras fijas (autenticación, tenant). |
| `timeout_seconds` | `float` | `30.0` | Tope por request. |
| `verify_ssl` | `bool` | `True` | ``False`` para entornos con certificado propio. |

## Attribute `Severity`

## Class `StackFrame`

Un frame de un traceback.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file` | `str` |  |  |
| `line` | `int` |  |  |
| `function` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `file` | `str` |  | Archivo del frame. |
| `line` | `int` |  | Línea. |
| `function` | `str` |  | Función o método. |

## Class `StackTrace`

Un traceback parseado.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `language` | `str` | `'unknown'` |  |
| `exception_type` | `Optional[str]` | `None` |  |
| `message` | `str` | `''` |  |
| `frames` | `List[StackFrame]` | `list()` |  |
| `raw` | `str` | `''` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `language` | `str` | `'unknown'` | ``python``, ``javascript`` o ``unknown``. |
| `exception_type` | `Optional[str]` | `None` | Tipo de la excepción, si se pudo identificar. |
| `message` | `str` | `''` | Mensaje de la excepción. |
| `frames` | `List[StackFrame]` | `field(default_factory=list)` | Frames, en el orden del texto. |
| `raw` | `str` | `''` | El texto original. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `culprit` | `Optional[StackFrame]` | El frame que mejor identifica el bug propio.  Dos cuidados. El orden de los frames depende del stack: Python los imprime de afuera hacia adentro (el último es donde reventó) y Node/V8 al revés (el primero). Y en cualquiera de los dos, el frame más interno suele caer en ``node_modules`` o ``site-packages``, que es por dónde pasó el error y no dónde está el bug.  Así que se recorre desde el frame más interno hacia afuera y se devuelve el primero que no sea de una dependencia; si todos lo son, se devuelve el más interno, que es mejor que nada. |

### Method `StackTrace.summary`

Una línea con lo esencial del trace.

`summary() -> str`

Returns: `str`

## Function `classify_severity`

Clasificar la severidad con lo que se observó.

La escala es deliberadamente simple y se apoya en evidencia, no en la
urgencia que declare quien reporta: un error reproducido pesa más que
uno relatado, y una excepción de arranque o de base de datos pesa más
que una de dominio.

`classify_severity(trace: Optional[StackTrace], replication: Optional[ReplicationResult] = None) -> Severity`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `trace` | `Optional[StackTrace]` |  | Traceback parseado, si hay. |
| `replication` | `Optional[ReplicationResult]` | `None` | Resultado de la reproducción, si se intentó. |

Returns: `Severity` — La severidad.

## Function `extract_endpoint`

Sacar del reporte el método y la ruta a reproducir.

Se ignoran las rutas que son claramente de archivo (con extensión) o
que salen de un traceback: ``/usr/lib/python3/site-packages/x.py`` no es
un endpoint. Sin ruta reconocible no hay nada que reproducir.

`extract_endpoint(text: str) -> Tuple[str, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Resumen y descripción del reporte. |

Returns: `Tuple[str, Optional[str]]` — ``(method, path)``; ``path`` es ``None`` si no se encontró ninguna.

## Attribute `logger`

## Function `parse_stack_trace`

Parsear un traceback pegado en el reporte.

Reconoce Python y Node/TypeScript, que son los dos stacks de la
plataforma. Un texto sin frames devuelve un :class:`StackTrace` vacío en
lugar de fallar: que el reportante no haya pegado un trace es lo normal,
no un error.

`parse_stack_trace(text: str) -> StackTrace`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Texto libre que puede contener un traceback. |

Returns: `StackTrace` — El trace parseado, posiblemente vacío.

## Function `proposed_regression_test`

Proponer el test de regresión que cierra el bug.

No escribe archivos: a la hora del intake todavía no existe el worktree
(se provisiona antes de Development). Devuelve el contenido propuesto y
el comando que lo corre, para que Development lo materialice y QA lo use
como criterio de aceptación — el fix está listo cuando este test pasa.

``pytest`` está en ``ACCEPTANCE_CRITERION_ALLOWLIST``, así que el comando
es ejecutable como criterio sin más permisos.

`proposed_regression_test(result: ReplicationResult, trace: Optional[StackTrace] = None) -> Optional[Dict[str, str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `ReplicationResult` |  | La reproducción observada. |
| `trace` | `Optional[StackTrace]` | `None` | Traceback asociado, para el docstring del test. |

Returns: `Optional[Dict[str, str]]` — ``{"path", "content", "command"}``, o ``None`` si no hubo nada reproducido que testear.

## Function `replicate_endpoint`

Pegarle al endpoint en el entorno y quedarse con lo que devuelva.

Un error de red no es un fallo del análisis: se registra en
``error`` y el flujo sigue con lo que haya. Lo que no puede pasar es
que un entorno caído aborte el intake entero.

`replicate_endpoint(target: ReplicationTarget, method: str, path: str, *, payload: Optional[Any] = None) -> ReplicationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `ReplicationTarget` |  | Entorno contra el que reproducir. |
| `method` | `str` |  | Método HTTP. |
| `path` | `str` |  | Ruta, relativa a ``target.base_url``. |
| `payload` | `Optional[Any]` | `None` | Cuerpo JSON opcional, para métodos que lo llevan. |

Returns: `ReplicationResult` — class:`ReplicationResult`.
