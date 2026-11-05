# parrot.integrations.msteams.formdesigner_turn

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-integrations/src/parrot/integrations/msteams/formdesigner_turn.py)

Request-local FormDesigner context for one Teams turn (FEAT-734 normal-turn toolkit lifecycle).

## Class `FormDesignerTurn`

Identity + pending-card queue for exactly one turn. Plain values only.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |
| `tenant_source` | `str \| None` | `None` |  |
| `bearer` | `str \| None` | `None` |  |
| `user_id` | `str \| None` | `None` |  |
| `login_required` | `bool` | `False` |  |
| `error` | `str \| None` | `None` |  |
| `pending` | `list[uuid.UUID]` | `list()` |  |
| `closed` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |
| `tenant_source` | `str \| None` | `None` |  |
| `bearer` | `str \| None` | `None` |  |
| `user_id` | `str \| None` | `None` |  |
| `login_required` | `bool` | `False` |  |
| `error` | `str \| None` | `None` |  |
| `pending` | `list[uuid.UUID]` | `field(default_factory=list)` |  |
| `closed` | `bool` | `False` |  |

### Method `FormDesignerTurn.enqueue`

Queue a card; False when closed. Dedupes, first-request order.

`enqueue(form_uid: uuid.UUID) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form_uid` | `uuid.UUID` |  |  |

Returns: `bool`

### Method `FormDesignerTurn.drain`

Return and clear the queue.

`drain() -> list[uuid.UUID]`

Returns: `list[uuid.UUID]`

### Method `FormDesignerTurn.close`

Mark closed and drop credentials and queue.

`close() -> None`

## Function `active_turn`

The bound, still-open turn, or None (unbound or closed).

`active_turn() -> FormDesignerTurn | None`

Returns: `FormDesignerTurn | None`

## Function `bind_turn`

Bind `turn` for the block; always close it and reset the ContextVar.

`bind_turn(turn: FormDesignerTurn) -> AsyncIterator[FormDesignerTurn]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `turn` | `FormDesignerTurn` |  |  |

Returns: `AsyncIterator[FormDesignerTurn]`
