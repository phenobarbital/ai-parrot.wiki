# parrot.roost.protocols

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/roost/protocols.py)

Roost interaction protocols — pure per-conversation state machines (FEAT-747 M2).

## Alias `AgentAddress`

Re-exported from [`parrot.roost.messages.AgentAddress`](API-Reference-parrot.roost.messages).

## Alias `Award`

Re-exported from [`parrot.roost.scoring.Award`](API-Reference-parrot.roost.scoring).

## Alias `Bid`

Re-exported from [`parrot.roost.scoring.Bid`](API-Reference-parrot.roost.scoring).

## Alias `BidScorer`

Re-exported from [`parrot.roost.scoring.BidScorer`](API-Reference-parrot.roost.scoring).

## Class `ContractNetMachine`

Contract Net collects proposals until its bid window closes.

### Method `ContractNetMachine.initial_state`

Return the proposal-collection state.

`initial_state(opener: RoostMessage) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `opener` | `RoostMessage` |  |  |

Returns: `str`

### Method `ContractNetMachine.step`

Collect proposals and refusals while the bid window is active.

`step(state: ConversationState, msg: RoostMessage, *, now: datetime) -> Transition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `ConversationState` |  |  |
| `msg` | `RoostMessage` |  |  |
| `now` | `datetime` |  |  |

Returns: `Transition`

## Class `ConversationBudget`

Limits applied to one conversation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `hop_limit` | `int` | `8` |  |
| `hops` | `int` | `0` |  |
| `token_budget` | `Optional[int]` | `None` |  |
| `tokens_used` | `int` | `0` |  |
| `deadline` | `Optional[datetime]` | `None` |  |
| `bid_window_ms` | `Optional[int]` | `None` |  |

## Class `ConversationExistsError`

Raised when ``ProtocolEngine.open`` receives an already-open id.

## Class `ConversationState`

Mutable deterministic state held for one conversation id.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |
| `protocol` | `InteractionProtocol` |  |  |
| `initiator` | `AgentAddress` |  |  |
| `state` | `str` |  |  |
| `envelope` | `Any` | `None` |  |
| `terminal` | `Optional[TerminalState]` | `None` |  |
| `budget` | `ConversationBudget` |  |  |
| `last_message_id` | `Optional[str]` | `None` |  |
| `proposals` | `list[RoostMessage]` |  |  |
| `opened_at` | `datetime` |  |  |

## Alias `FailureCode`

Re-exported from [`parrot.roost.performatives.FailureCode`](API-Reference-parrot.roost.performatives).

## Alias `FailureInfo`

Re-exported from [`parrot.roost.messages.FailureInfo`](API-Reference-parrot.roost.messages).

## Class `InformMachine`

Inform is complete as soon as its opener is recorded.

### Method `InformMachine.initial_state`

Return the sole Inform state.

`initial_state(opener: RoostMessage) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `opener` | `RoostMessage` |  |  |

Returns: `str`

### Method `InformMachine.step`

Reject all messages after the opener.

`step(state: ConversationState, msg: RoostMessage, *, now: datetime) -> Transition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `ConversationState` |  |  |
| `msg` | `RoostMessage` |  |  |
| `now` | `datetime` |  |  |

Returns: `Transition`

## Alias `InteractionProtocol`

Re-exported from [`parrot.roost.performatives.InteractionProtocol`](API-Reference-parrot.roost.performatives).

## Attribute `MACHINES`

Type: `dict[InteractionProtocol, ProtocolMachine]`

## Alias `Performative`

Re-exported from [`parrot.roost.performatives.Performative`](API-Reference-parrot.roost.performatives).

## Class `ProtocolEngine`

Owns ConversationState per conversation_id and applies the machines deterministically.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `default_hop_limit` | `int` | `8` |  |
| `scorer` | `Optional[BidScorer]` | `None` |  |
| `tie_epsilon` | `float` | `1e-06` |  |
| `clock` | `Callable[[], datetime]` | `_utcnow` |  |

### Method `ProtocolEngine.open`

Create state for ``opener.conversation_id``; budget defaults from ``opener.envelope``.

`open(opener: RoostMessage, *, budget: Optional[ConversationBudget] = None) -> ConversationState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `opener` | `RoostMessage` |  |  |
| `budget` | `Optional[ConversationBudget]` | `None` |  |

Returns: `ConversationState`

Raises:

- `ConversationExistsError` — If the id is already open.

### Method `ProtocolEngine.accept`

Apply *msg*; never raises on protocol errors.

`accept(msg: RoostMessage, *, hops: int = 0) -> Transition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |
| `hops` | `int` | `0` |  |

Returns: `Transition`

### Method `ProtocolEngine.check_hops`

Close the conversation with ``failure(HOP_LIMIT)`` when it was opened beyond its hop limit.

`check_hops(msg: RoostMessage) -> Optional[Transition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `msg` | `RoostMessage` |  |  |

Returns: `Optional[Transition]`

### Method `ProtocolEngine.charge`

Consume LLM tokens and close if the configured budget is exhausted.

`charge(conversation_id: str, tokens: int) -> Optional[Transition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |
| `tokens` | `int` |  |  |

Returns: `Optional[Transition]`

### Method `ProtocolEngine.expire`

Close conversations past their deadline or Contract Net bid window.

`expire(*, now: Optional[datetime] = None) -> list[Transition]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `now` | `Optional[datetime]` | `None` |  |

Returns: `list[Transition]`

### Method `ProtocolEngine.award`

Score collected proposals with ``rank_bids`` (per-call *scorer* overrides the engine default).

`award(conversation_id: str, scorer: Optional[BidScorer] = None) -> Award`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |
| `scorer` | `Optional[BidScorer]` | `None` |  |

Returns: `Award`

### Method `ProtocolEngine.state`

Return state for *conversation_id*, if present.

`state(conversation_id: str) -> Optional[ConversationState]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |

Returns: `Optional[ConversationState]`

### Method `ProtocolEngine.close`

Force a terminal state, such as cancellation.

`close(conversation_id: str, terminal: TerminalState, *, reason: str = '') -> Transition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |
| `terminal` | `TerminalState` |  |  |
| `reason` | `str` | `''` |  |

Returns: `Transition`

## Class `ProtocolMachine`

State machine for one protocol. Pure: no I/O, no clock reads.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `protocol` | `InteractionProtocol` |  |

### Method `ProtocolMachine.initial_state`

Return the initial state label for *opener*.

`initial_state(opener: RoostMessage) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `opener` | `RoostMessage` |  |  |

Returns: `str`

### Method `ProtocolMachine.step`

Apply *msg* to *state* without performing I/O.

`step(state: ConversationState, msg: RoostMessage, *, now: datetime) -> Transition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `ConversationState` |  |  |
| `msg` | `RoostMessage` |  |  |
| `now` | `datetime` |  |  |

Returns: `Transition`

## Class `QueryMachine`

Query waits directly for an answer or failure.

### Method `QueryMachine.initial_state`

Return the initial query state.

`initial_state(opener: RoostMessage) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `opener` | `RoostMessage` |  |  |

Returns: `str`

### Method `QueryMachine.step`

Apply one Query reply.

`step(state: ConversationState, msg: RoostMessage, *, now: datetime) -> Transition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `ConversationState` |  |  |
| `msg` | `RoostMessage` |  |  |
| `now` | `datetime` |  |  |

Returns: `Transition`

## Class `RequestMachine`

Request transitions through agreement to an outcome.

### Method `RequestMachine.initial_state`

Return the initial request state.

`initial_state(opener: RoostMessage) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `opener` | `RoostMessage` |  |  |

Returns: `str`

### Method `RequestMachine.step`

Apply one Request reply.

`step(state: ConversationState, msg: RoostMessage, *, now: datetime) -> Transition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `ConversationState` |  |  |
| `msg` | `RoostMessage` |  |  |
| `now` | `datetime` |  |  |

Returns: `Transition`

## Alias `RoostMessage`

Re-exported from [`parrot.roost.messages.RoostMessage`](API-Reference-parrot.roost.messages).

## Class `SubscribeMachine`

Subscribe remains active while it receives notification informs.

### Method `SubscribeMachine.initial_state`

Return the active subscription state.

`initial_state(opener: RoostMessage) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `opener` | `RoostMessage` |  |  |

Returns: `str`

### Method `SubscribeMachine.step`

Accept repeated informs while the subscription is active.

`step(state: ConversationState, msg: RoostMessage, *, now: datetime) -> Transition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `ConversationState` |  |  |
| `msg` | `RoostMessage` |  |  |
| `now` | `datetime` |  |  |

Returns: `Transition`

## Class `TerminalState`

Terminal outcomes for a Roost conversation.

## Class `Transition`

One deterministic protocol transition and any required output.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['accepted', 'not_understood', 'closed']` |  |  |
| `state` | `ConversationState` |  |  |
| `obligations` | `tuple[Performative, ...]` | `()` |  |
| `emit` | `list[RoostMessage]` |  |  |

## Attribute `logger`

## Alias `rank_bids`

Re-exported from [`parrot.roost.scoring.rank_bids`](API-Reference-parrot.roost.scoring).
