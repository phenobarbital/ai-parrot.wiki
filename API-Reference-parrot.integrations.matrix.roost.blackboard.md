# parrot.integrations.matrix.roost.blackboard

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-integrations/src/parrot/integrations/matrix/roost/blackboard.py)

Room-state blackboard over ``m.parrot.blackboard`` state events (FEAT-747 M12).

## Alias `Blackboard`

Re-exported from [`parrot.roost.blackboard.Blackboard`](API-Reference-parrot.roost.blackboard).

## Alias `BlackboardEntry`

Re-exported from [`parrot.roost.blackboard.BlackboardEntry`](API-Reference-parrot.roost.blackboard).

## Alias `BlackboardStateContent`

Re-exported from [`parrot.integrations.matrix.events.BlackboardStateContent`](API-Reference-parrot.integrations.matrix.events).

## Alias `KeyACL`

Re-exported from [`parrot.roost.blackboard.KeyACL`](API-Reference-parrot.roost.blackboard).

## Class `MatrixBlackboard`

Blackboard whose keys are room state events (``state_key`` = key), replaced and never appended.

Writes are read-compare-set: the stored ``version`` is compared to ``expected_version`` and then the state
event is replaced. A per-key asyncio lock serialises local writers; writers in *other processes* can still race
inside the read-compare-set window (Matrix state has no server-side CAS), so that window bounds the guarantee.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `'MatrixClientWrapper'` |  | Connected Matrix client wrapper. |
| `room_id` | `str` |  | Room whose state holds the blackboard. |
| `scope` | `str` |  | Blackboard scope (conversation or channel id). |
| `policy` | `WriterPolicy` |  | Writer policy deciding the owner of each key. |

### Method `MatrixBlackboard.get`

Read a key from room state (``ReadDeniedError`` if the ACL forbids it).

`get(key: str, *, reader: str) -> Optional[BlackboardEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `reader` | `str` |  |  |

Returns: `Optional[BlackboardEntry]`

### Method `MatrixBlackboard.put`

Compare-and-set write replacing the key's state event.

`put(key: str, value: Any, *, writer: str, expected_version: Optional[int], acl: Optional[KeyACL] = None, provenance: Optional[Dict[str, Any]] = None, producer: Optional[str] = None) -> BlackboardEntry`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  |  |
| `value` | `Any` |  |  |
| `writer` | `str` |  |  |
| `expected_version` | `Optional[int]` |  |  |
| `acl` | `Optional[KeyACL]` | `None` |  |
| `provenance` | `Optional[Dict[str, Any]]` | `None` |  |
| `producer` | `Optional[str]` | `None` |  |

Returns: `BlackboardEntry`

Raises:

- `WriterDeniedError` — *writer* does not own the key.
- `StaleWriteError` — ``expected_version`` does not match the stored version.

### Method `MatrixBlackboard.keys`

List readable keys this blackboard instance has read or written (the client has no state listing).

`keys(*, reader: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reader` | `str` |  |  |

Returns: `List[str]`

## Alias `MatrixClientWrapper`

Re-exported from [`parrot.integrations.matrix.client.MatrixClientWrapper`](API-Reference-parrot.integrations.matrix.client).

## Alias `ParrotEventType`

Re-exported from [`parrot.integrations.matrix.events.ParrotEventType`](API-Reference-parrot.integrations.matrix.events).

## Alias `ReadDeniedError`

Re-exported from [`parrot.roost.blackboard.ReadDeniedError`](API-Reference-parrot.roost.blackboard).

## Alias `StaleWriteError`

Re-exported from [`parrot.roost.blackboard.StaleWriteError`](API-Reference-parrot.roost.blackboard).

## Alias `WriterDeniedError`

Re-exported from [`parrot.roost.blackboard.WriterDeniedError`](API-Reference-parrot.roost.blackboard).

## Alias `WriterPolicy`

Re-exported from [`parrot.roost.blackboard.WriterPolicy`](API-Reference-parrot.roost.blackboard).

## Attribute `logger`
