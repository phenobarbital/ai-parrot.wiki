# parrot.knowledge.contracts.temporal

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/contracts/temporal.py)

Recoverable GraphIndex temporal publication (FEAT-539 M6).

Every card revision is published to the GraphIndex Postgres plane as one
``GraphUpdate`` commit, so the graph keeps a **recorded-time** history of
what the catalog said and when. That is a different question from
contractual **effective time** (``contract_in_force`` over the embedded
``versions[]``), and both are exposed separately on purpose: an amendment
recorded in September can be effective since July.

``PostgresPersistence.apply_update`` owns its own transaction and generates
its own commit id, so it is *never* atomic with the catalog write. The
durable outbox is therefore the recovery mechanism: publication is
serialized per tenant, each revision keeps a stable ``run_id``, and a crash
between commit and receipt is recovered by looking the run up with
``list_commits`` and **validating** the commit payload before reusing it —
never by publishing a second logical version.

No global revert is exposed here: ``revert_commit`` would rewrite shared
graph history far beyond one contract.

## Class `ContractTemporalPublisher`

Drain the temporal outbox into the GraphIndex Postgres plane.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `catalog` | `ContractCatalogStore` |  | The tenant-bound catalog owning the outbox. |
| `persistence` | `Any` |  | A ``PostgresPersistence`` bound to **this tenant's** schema. Passing a ``TenantContext`` alone does not isolate temporal reads, so each tenant gets its own configured schema. |
| `agent_id` | `str` | `TEMPORAL_AGENT_ID` | Agent id stamped on commits. |
| `now` | `Any` | `None` | Injectable clock. |

### Method `ContractTemporalPublisher.drain`

Publish queued revisions, serialized per tenant.

`drain(ctx: Any, *, limit: int = 10) -> TemporalDrainReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  | The ``TenantContext`` handed to the persistence layer. |
| `limit` | `int` | `10` | Maximum outbox rows to claim. |

Returns: `TemporalDrainReport` — class:`TemporalDrainReport`; failures stay queued and observable rather than being swallowed.

### Method `ContractTemporalPublisher.recover`

Return the commit id of an already-applied revision, if any.

A crash between ``apply_update`` and the receipt write leaves a
real commit behind. Re-publishing would emit a duplicate logical
version, so the run is looked up by its stable ``run_id`` and the
stored payload is **validated** against the intended one before it
is accepted.

`recover(ctx: Any, update: GraphUpdate) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  | Tenant context. |
| `update` | `GraphUpdate` |  | The update that was about to be applied. |

Returns: `Optional[str]` — The recovered ``commit_id``, or ``None`` when this revision was never committed.

Raises:

- `RuntimeError` — When a commit exists for this run but its payload
does not match — never silently accepted.

### Method `ContractTemporalPublisher.publish_retraction`

Record a retraction tombstone as a new recorded version.

The node is *not* removed: recorded history must keep showing what
the graph said before the retraction.

`publish_retraction(ctx: Any, contract_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  | Tenant context. |
| `contract_id` | `str` |  | The retracted contract. |

Returns: `str` — The commit id of the tombstone.

Raises:

- `RuntimeError` — When the contract is unknown.

### Method `ContractTemporalPublisher.graph_as_of`

Recorded-time snapshot: what the graph said at ``when``.

This is **not** ``contract_in_force``: it answers "what had we
recorded by then", not "which wording was contractually in force".

`graph_as_of(ctx: Any, when: datetime) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `when` | `datetime` |  |  |

Returns: `Any`

### Method `ContractTemporalPublisher.contract_history`

Recorded-time version rows of one contract node.

`contract_history(ctx: Any, contract_id: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `contract_id` | `str` |  |  |

Returns: `Any`

### Method `ContractTemporalPublisher.contract_diff`

Recorded-time diff of one contract node between two instants.

`contract_diff(ctx: Any, contract_id: str, t1: datetime, t2: datetime) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `Any` |  |  |
| `contract_id` | `str` |  |  |
| `t1` | `datetime` |  |  |
| `t2` | `datetime` |  |  |

Returns: `Any`

### Method `ContractTemporalPublisher.contract_in_force`

Contractual (effective-time) version in force on ``as_of``.

Selected from the card's embedded ``versions[]`` — deliberately
independent of when the graph recorded anything.

`contract_in_force(card: ContractCard, as_of: Any) -> Optional[ContractVersion]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ContractCard` |  | The card to inspect. |
| `as_of` | `Any` |  | The contractual date to test. |

Returns: `Optional[ContractVersion]` — The version in force, or ``None`` (an unknown effective date never claims to be in force).

## Attribute `NODE_ID_PREFIX`

## Attribute `TEMPORAL_AGENT_ID`

## Class `TemporalDrainReport`

Outcome of one temporal outbox drain.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `claimed` | `int` | `0` |  |
| `published` | `list[str]` |  |  |
| `recovered` | `list[str]` |  |  |
| `failed` | `list[str]` |  |  |
| `receipts` | `dict[str, str]` |  |  |
| `errors` | `list[str]` |  |  |
| `unavailable` | `bool` | `False` |  |

## Function `build_graph_update`

Map one immutable card revision to a :class:`GraphUpdate`.

Uses the existing ``NodeKind.DOCUMENT`` — no new enum member — and
embeds the historical values (version number, revision, effective
interval, source hash, card snapshot) in the node's ``domain_tags`` so
they live in *versioned node content* rather than only in a mutable
external reference.

`build_graph_update(card: ContractCard, version: Optional[ContractVersion] = None, *, tenant_id: str, revision: Optional[int] = None, tombstone: bool = False, agent_id: str = TEMPORAL_AGENT_ID) -> GraphUpdate`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `card` | `ContractCard` |  | The card revision being published. |
| `version` | `Optional[ContractVersion]` | `None` | The contractual version row it belongs to. |
| `tenant_id` | `str` |  | Tenant this commit belongs to. |
| `revision` | `Optional[int]` | `None` | Recorded revision; defaults to the card's. |
| `tombstone` | `bool` | `False` | True when publishing a retraction. |
| `agent_id` | `str` | `TEMPORAL_AGENT_ID` | Agent id stamped on the commit. |

Returns: `GraphUpdate` — The ``GraphUpdate`` to apply.

## Function `contract_node_id`

Return the stable GraphIndex node id of a contract.

`contract_node_id(contract_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Returns: `str`

## Function `revision_run_id`

Return the stable run id of one card revision.

Stability is what makes crash recovery possible: the same revision
always looks itself up under the same ``run_id``.

`revision_run_id(contract_id: str, version_n: int, revision: int) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |
| `version_n` | `int` |  |  |
| `revision` | `int` |  |  |

Returns: `str`
