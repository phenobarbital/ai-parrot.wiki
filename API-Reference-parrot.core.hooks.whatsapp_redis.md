# parrot.core.hooks.whatsapp_redis

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/core/hooks/whatsapp_redis.py)

WhatsApp Redis Bridge Hook.

Listens to WhatsApp messages via Redis Pub/Sub (published by an external bridge)
and routes them to agents in AutonomousOrchestrator.

Based on BaseHook pattern for AI-Parrot.

## Class `WhatsAppRedisHook`

WhatsApp message listener via Redis Pub/Sub.

Features:
- Listens to 'whatsapp:messages' (configurable)
- Filters by allowed_phones / allowed_groups
- Supports command_prefix
- Routes to specific agents based on keywords/phones via 'routes' config
- Auto-reply support with WhatsApp Bridge integration
- Session management per phone number

Example configuration::

    config = WhatsAppRedisHookConfig(
        name="whatsapp_hook",
        enabled=True,
        target_type="agent",
        target_id="CustomerServiceAgent",
        redis_url="redis://localhost:6379",
        channel="whatsapp:messages",
        command_prefix="!",
        allowed_phones=["14155552671", "34612345678"],
        auto_reply=True,
        routes=[
            {
                "name": "sales",
                "keywords": ["precio", "comprar", "venta"],
                "target_id": "SalesAgent",
                "target_type": "agent"
            },
            {
                "name": "vip_customer",
                "phones": ["14155551234"],
                "target_id": "VIPAgent",
                "target_type": "agent"
            }
        ]
    )

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `WhatsAppRedisHookConfig` |  |  |
| `**kwargs` |  | `{}` |  |

### Method `WhatsAppRedisHook.start`

Start listening to Redis Pub/Sub for WhatsApp messages.

`start() -> None`

### Method `WhatsAppRedisHook.stop`

Stop listening and cleanup resources.

`stop() -> None`

### Method `WhatsAppRedisHook.send_reply`

Send a WhatsApp reply via the bridge.

Typically called by the orchestrator after processing.

`send_reply(phone: str, message: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `phone` | `str` |  | Recipient phone number. |
| `message` | `str` |  | Message content. |

Returns: `bool` — True if sent successfully, False otherwise.
