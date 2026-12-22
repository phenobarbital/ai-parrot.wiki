# parrot.handlers.chat_interaction

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/chat_interaction.py)

REST handler for chat interaction persistence.

Provides endpoints to list, load, and delete chat conversations
stored via ChatStorage (Redis + DocumentDB).

## Class `ChatInteractionHandler`

Manage persisted chat interactions.

GET    /api/v1/chat/interactions          — list conversations
GET    /api/v1/chat/interactions/{sid}     — load messages for a session
POST   /api/v1/chat/interactions          — create a conversation
PUT    /api/v1/chat/interactions/{sid}     — update conversation title
DELETE /api/v1/chat/interactions/{sid}     — delete a conversation

### Method `ChatInteractionHandler.get`

List conversations or load a specific session's messages.

`get() -> web.Response`

Returns: `web.Response`

### Method `ChatInteractionHandler.post`

Create a new conversation.

`post() -> web.Response`

Returns: `web.Response`

### Method `ChatInteractionHandler.put`

Update the title of a conversation.

`put() -> web.Response`

Returns: `web.Response`

### Method `ChatInteractionHandler.delete`

Delete a conversation by session_id.

`delete() -> web.Response`

Returns: `web.Response`

### Method `ChatInteractionHandler.patch`

Delete a specific turn from a conversation.

`patch() -> web.Response`

Returns: `web.Response`

## Alias `ConversationDeletedError`

Re-exported from [`parrot.storage.errors.ConversationDeletedError`](API-Reference-parrot.storage.errors).

## Alias `StorageError`

Re-exported from [`parrot.storage.errors.StorageError`](API-Reference-parrot.storage.errors).
