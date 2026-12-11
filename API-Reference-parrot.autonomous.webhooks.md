# parrot.autonomous.webhooks

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/autonomous/webhooks.py)

## Class `WebhookEndpoint`

Configuración de un endpoint webhook.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `agent_name` | `str` |  |  |
| `secret` | `Optional[str]` | `None` |  |
| `allowed_sources` | `List[str]` | `list()` |  |
| `transform_fn` | `Optional[Callable[[Dict], str]]` | `None` |  |
| `crew_name` | `Optional[str]` | `None` |  |
| `method_name` | `Optional[str]` | `None` |  |
| `enabled` | `bool` | `True` |  |
| `metadata` | `Dict[str, Any]` | `dict()` |  |
| `call_count` | `int` | `0` |  |
| `last_called` | `Optional[datetime]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `agent_name` | `str` |  |  |
| `secret` | `Optional[str]` | `None` |  |
| `allowed_sources` | `List[str]` | `field(default_factory=list)` |  |
| `transform_fn` | `Optional[Callable[[Dict], str]]` | `None` |  |
| `crew_name` | `Optional[str]` | `None` |  |
| `method_name` | `Optional[str]` | `None` |  |
| `enabled` | `bool` | `True` |  |
| `metadata` | `Dict[str, Any]` | `field(default_factory=dict)` |  |
| `call_count` | `int` | `0` |  |
| `last_called` | `Optional[datetime]` | `None` |  |

## Class `WebhookListener`

Listener HTTP para triggers externos.

Permite que sistemas externos disparen ejecuciones de agentes via webhooks.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_path` | `str` | `'/webhooks'` |  |
| `require_auth` | `bool` | `True` |  |

### Method `WebhookListener.set_executor`

Configura el ejecutor de agentes.

`set_executor(executor: Callable)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `executor` | `Callable` |  | async fn(agent_name, prompt, **kwargs) -> result |

### Method `WebhookListener.set_event_bus`

Conecta con el event bus para emitir eventos.

`set_event_bus(event_bus: EventBus)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event_bus` | `EventBus` |  |  |

### Method `WebhookListener.register_endpoint`

Registra un nuevo endpoint webhook.

`register_endpoint(path: str, agent_name: str, **kwargs) -> WebhookEndpoint`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | Path del endpoint (ej: "/github", "/stripe") |
| `agent_name` | `str` |  | Agente a ejecutar cuando se reciba el webhook |
| `**kwargs` |  | `{}` | Opciones adicionales para WebhookEndpoint |

Returns: `WebhookEndpoint`

### Method `WebhookListener.setup`

Configura las rutas en la aplicación aiohttp.

`setup(app: web.Application)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `web.Application` |  |  |
