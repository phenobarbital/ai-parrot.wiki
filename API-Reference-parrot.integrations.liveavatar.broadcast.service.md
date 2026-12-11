# parrot.integrations.liveavatar.broadcast.service

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/broadcast/service.py)

Broadcast facade and owner reconciliation watchdog (FEAT-537 — Module 4/5).

:class:`BroadcastService` is the single object the HTTP API (TASK-2962), the
control WebSocket (TASK-2960) and the runnable example (TASK-2963) depend on.
It owns the *policy*: scope and authority checks, who starts the producer, when
a seat is released, and what a dead worker's broadcast is cleaned up into.

Two invariants shape the design:

* **Exactly one producer per broadcast, ever.**  ``reserve_viewer`` decides the
  moderator atomically and reports ``is_first`` to exactly one caller; only that
  caller races for ``claim_owner``, and only the winner starts media.  A loser
  (possible when the first admission's worker dies mid-startup) serves its
  participants through the worker relay instead of starting a second producer —
  spec §2 forbids migrating a live conversation.
* **Reconciliation fails closed.**  When Redis or LiveKit is unreachable the
  reconciler retains seats and records ``reconciliation_uncertain`` rather than
  releasing them; over-admitting a room is worse than a stuck seat, which the
  next healthy pass clears.

After an owner dies the watchdog can remove the room's participants, but it
does **not** hold the owner-only vendor token, so it cannot confirm that the
LiveAvatar session stopped.  That is reported honestly as
``orphaned_vendor_session`` instead of being assumed (spec §7).

## Class `BroadcastNotReady`

Media is still initialising; the caller should retry shortly.

Distinct from a failure: HTTP maps it to a **retryable** 409 while the
broadcast is ``starting``, which is what lets a browser poll for its room
credentials without the server pretending they exist yet (spec §2).

## Class `BroadcastService`

Authority, lifecycle and cross-worker routing for moderated broadcasts.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `BroadcastRegistry` |  | Shared state store (Redis in production). |
| `room_manager` | `LiveKitRoomManager` |  | LiveKit room and token operations. |
| `nova_bot_factory` | `Optional[Callable[[], Any]]` | `None` | Builds the single VoiceBot a broadcast uses.  Separate from the handler's general ``bot_factory`` because a broadcast fixes the provider to Nova for its lifetime (spec §2). |
| `worker_id` | `Optional[str]` | `None` | Opaque id of this worker.  Never a network address. |
| `worker_registry` | `Optional[WorkerAddressRegistry]` | `None` | Resolves other workers' relay URLs. |
| `principal_resolver` | `Optional[Callable[..., ParticipantPrincipal]]` | `None` | ``(user, agent_id) -> ParticipantPrincipal``. |
| `authorize_agent` | `Optional[Callable[[ParticipantPrincipal, str], bool]]` | `None` | ``(principal, agent_id) -> bool``.  A valid login is explicitly not sufficient (spec §2). |
| `clock` | `Optional[Callable[[], float]]` | `None` | Injected clock for deterministic watchdog tests. |
| `session_factory` | `Optional[Callable[..., Any]]` | `None` | Override for :class:`BroadcastSession` construction. |
| `voice_session_factory` | `Optional[Callable[..., Any]]` | `None` | Override for :class:`BroadcastVoiceSession`. |
| `reconcile_interval_s` | `float` | `RECONCILE_INTERVAL_S` | Watchdog period. |
| `credential_ttl_s` | `int` | `VIEWER_CREDENTIAL_TTL_S` | Admission-credential lifetime. |
| `worker_token` | `Optional[str]` | `None` |  |

### Method `BroadcastService.resolve_principal`

Resolve and authorize a caller for one agent.

`resolve_principal(user: Any, agent_id: str) -> ParticipantPrincipal`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user` | `Any` |  | The authenticated user. |
| `agent_id` | `str` |  | Agent being addressed. |

Returns: `ParticipantPrincipal` — The scoped principal.

Raises:

- `BroadcastError` — When the principal may not use this agent.  Being
logged in is necessary but never sufficient (spec §2).

### Method `BroadcastService.create_broadcast`

Create a pending broadcast.

Creation confers **no** moderator authority: the first successful
admission decides that (spec §2 step 1).

`create_broadcast(principal: ParticipantPrincipal, agent_id: str) -> BroadcastDescriptor`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ParticipantPrincipal` |  | The authorized creator. |
| `agent_id` | `str` |  | Agent the broadcast speaks for. |

Returns: `BroadcastDescriptor` — The pending descriptor.

### Method `BroadcastService.get_public_state`

Return the browser-safe projection for an in-scope participant.

`get_public_state(principal: ParticipantPrincipal, agent_id: str, broadcast_id: str) -> BroadcastPublicState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ParticipantPrincipal` |  |  |
| `agent_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |

Returns: `BroadcastPublicState`

### Method `BroadcastService.join`

Reserve a seat, starting the producer on the first admission only.

`join(principal: ParticipantPrincipal, agent_id: str, broadcast_id: str) -> Admission`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ParticipantPrincipal` |  | The admitted participant. |
| `agent_id` | `str` |  | Agent scope. |
| `broadcast_id` | `str` |  | Broadcast to join. |

Returns: `Admission` — class:`Admission` — ``(lease, is_first)``.

Raises:

- `ViewerLimitReached` — When the ten seats are taken.
- `BroadcastTerminal` — When the broadcast ended or is out of scope.

### Method `BroadcastService.start_producer`

Bring up the media session and the broadcast-owned voice session.

Guarded by a per-broadcast lock and an existence check, so concurrent
first-admissions on the same worker cannot produce two producers even
before the registry's own atomicity is considered.

`start_producer(tenant_id: str, broadcast_id: str, owner_epoch: int) -> Optional[BroadcastSession]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant scope. |
| `broadcast_id` | `str` |  | Broadcast to produce. |
| `owner_epoch` | `int` |  | Ownership generation this producer runs under. |

Returns: `Optional[BroadcastSession]` — The started session, or ``None`` when one already existed.

### Method `BroadcastService.connection`

Issue this lease's subscribe-only room credentials.

Idempotent per lease: the same identity and token are returned on every
call, so a retrying browser cannot consume a second seat.

`connection(principal: ParticipantPrincipal, broadcast_id: str, lease_id: str) -> ViewerJoinResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ParticipantPrincipal` |  | The lease owner. |
| `broadcast_id` | `str` |  | Broadcast concerned. |
| `lease_id` | `str` |  | The admitted lease. |

Returns: `ViewerJoinResponse` — The browser-safe :class:`ViewerJoinResponse`.

Raises:

- `BroadcastError` — When the lease is not owned by this principal.
- `BroadcastNotReady` — While media is still initialising (retryable).

### Method `BroadcastService.leave`

Release a seat and run whatever succession it triggers.

`leave(principal: ParticipantPrincipal, broadcast_id: str, lease_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ParticipantPrincipal` |  | The lease owner. |
| `broadcast_id` | `str` |  | Broadcast concerned. |
| `lease_id` | `str` |  | The lease being released. |

### Method `BroadcastService.stop`

Moderator-only broadcast-wide stop.

Records a **durable** desired state; the owning worker observes it
within a second, wherever it runs (spec §2 cross-worker stop).

`stop(principal: ParticipantPrincipal, broadcast_id: str) -> BroadcastDescriptor`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ParticipantPrincipal` |  | The caller. |
| `broadcast_id` | `str` |  | Broadcast to stop. |

Returns: `BroadcastDescriptor` — The updated descriptor.

Raises:

- `NotModerator` — For anyone else — including the creator.

### Method `BroadcastService.stop_producer`

Tear down the local producer, if this worker owns one.

`stop_producer(tenant_id: str, broadcast_id: str, *, final_state: BroadcastState = BroadcastState.ENDED, reason: Optional[BroadcastReason] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |
| `final_state` | `BroadcastState` | `BroadcastState.ENDED` |  |
| `reason` | `Optional[BroadcastReason]` | `None` |  |

### Method `BroadcastService.raise_hand`

Record an idempotent raise-hand.  Grants no microphone permission.

`raise_hand(principal: ParticipantPrincipal, broadcast_id: str, lease_id: str) -> BroadcastPublicState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ParticipantPrincipal` |  |  |
| `broadcast_id` | `str` |  |  |
| `lease_id` | `str` |  |  |

Returns: `BroadcastPublicState`

### Method `BroadcastService.cancel_hand`

Withdraw the caller's own hand request.

`cancel_hand(principal: ParticipantPrincipal, broadcast_id: str, lease_id: str) -> BroadcastPublicState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ParticipantPrincipal` |  |  |
| `broadcast_id` | `str` |  |  |
| `lease_id` | `str` |  |  |

Returns: `BroadcastPublicState`

### Method `BroadcastService.dismiss_hand`

Moderator-only dismissal of somebody else's request.

`dismiss_hand(principal: ParticipantPrincipal, broadcast_id: str, target_lease_id: str) -> BroadcastPublicState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ParticipantPrincipal` |  |  |
| `broadcast_id` | `str` |  |  |
| `target_lease_id` | `str` |  |  |

Returns: `BroadcastPublicState`

### Method `BroadcastService.set_floor`

Grant, revoke or reclaim the speaking floor.

`set_floor(principal: ParticipantPrincipal, broadcast_id: str, target_lease_id: Optional[str], expected_version: int) -> HandoffResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `ParticipantPrincipal` |  | Must be the current moderator. |
| `broadcast_id` | `str` |  | Broadcast concerned. |
| `target_lease_id` | `Optional[str]` |  | Lease to grant, or ``None`` to revoke. |
| `expected_version` | `int` |  | Compare-and-set guard. |

Returns: `HandoffResult` — The completed handoff.

Raises:

- `NotModerator` — If the caller is not the current moderator.
- `StaleVersion` — On a concurrent grant.
- `BroadcastError` — With ``stale_floor_epoch`` if the barrier fails.

### Method `BroadcastService.release_floor`

Finish Speaking — return the floor to the moderator via the barrier.

`release_floor(tenant_id: str, broadcast_id: str, speaker_lease_id: str) -> HandoffResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |
| `speaker_lease_id` | `str` |  |  |

Returns: `HandoffResult`

### Method `BroadcastService.get_descriptor`

Return the current descriptor, or ``None``.

`get_descriptor(tenant_id: str, broadcast_id: str) -> Optional[BroadcastDescriptor]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |

Returns: `Optional[BroadcastDescriptor]`

### Method `BroadcastService.get_lease`

Return one lease, or ``None``.

`get_lease(tenant_id: str, broadcast_id: str, lease_id: str) -> Optional[ViewerLease]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |
| `lease_id` | `str` |  |  |

Returns: `Optional[ViewerLease]`

### Method `BroadcastService.heartbeat`

Record a control heartbeat.  Never bumps the public version.

`heartbeat(tenant_id: str, broadcast_id: str, lease_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |
| `lease_id` | `str` |  |  |

### Method `BroadcastService.attach_control`

Register a control socket for in-process fan-out.

`attach_control(tenant_id: str, broadcast_id: str, lease_id: str, send: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |
| `lease_id` | `str` |  |  |
| `send` | `Any` |  |  |

### Method `BroadcastService.detach_control`

Deregister a control socket.

`detach_control(tenant_id: str, broadcast_id: str, lease_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |
| `lease_id` | `str` |  |  |

### Method `BroadcastService.subscribe`

Alias of :meth:`attach_control`.

`subscribe(tenant_id: str, broadcast_id: str, lease_id: str, send: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |
| `lease_id` | `str` |  |  |
| `send` | `Any` |  |  |

### Method `BroadcastService.unsubscribe`

Alias of :meth:`detach_control`.

`unsubscribe(tenant_id: str, broadcast_id: str, lease_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |
| `lease_id` | `str` |  |  |

### Method `BroadcastService.public_state`

Return the public projection as a JSON-safe dict.

`public_state(tenant_id: str, broadcast_id: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |

Returns: `Dict[str, Any]`

### Method `BroadcastService.bind_speaker_socket`

Bind the single microphone socket permitted to send audio.

`bind_speaker_socket(tenant_id: str, broadcast_id: str, lease_id: str, socket_id: str, floor_epoch: int) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |
| `lease_id` | `str` |  |  |
| `socket_id` | `str` |  |  |
| `floor_epoch` | `int` |  |  |

Returns: `bool`

### Method `BroadcastService.unbind_speaker_socket`

Release a microphone-socket binding.

`unbind_speaker_socket(tenant_id: str, broadcast_id: str, lease_id: str, socket_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |
| `lease_id` | `str` |  |  |
| `socket_id` | `str` |  |  |

Returns: `bool`

### Method `BroadcastService.voice_session`

Return the broadcast-owned voice session on this worker, or ``None``.

`voice_session(tenant_id: str, broadcast_id: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |

Returns: `Any`

### Method `BroadcastService.media_session`

Return the :class:`BroadcastSession` on this worker, or ``None``.

`media_session(tenant_id: str, broadcast_id: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |

Returns: `Any`

### Method `BroadcastService.owner_epoch`

Ownership generation of the local producer, or ``None``.

`owner_epoch(tenant_id: str, broadcast_id: str) -> Optional[int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `broadcast_id` | `str` |  |  |

Returns: `Optional[int]`

### Method `BroadcastService.attach_speaker_input`

Return the sink this worker should feed the speaker's audio into.

Local when this worker owns the producer; otherwise an authenticated
relay to the owner, whose address comes from the worker registry and
never from a client.

`attach_speaker_input(tenant_id: str, broadcast_id: str, lease_id: str, principal: ParticipantPrincipal, floor_epoch: int) -> SpeakerInput`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant scope. |
| `broadcast_id` | `str` |  | Broadcast concerned. |
| `lease_id` | `str` |  | The speaking lease. |
| `principal` | `ParticipantPrincipal` |  | The speaker's principal. |
| `floor_epoch` | `int` |  | Floor epoch this input was authorised under. |

Returns: `SpeakerInput` — class:`SpeakerInput`.

Raises:

- `BroadcastError` — When no producer can be reached.

### Method `BroadcastService.start_reconciler`

Start the background watchdog (idempotent).

`start_reconciler() -> None`

### Method `BroadcastService.confirm_present_participants`

Reconcile pending seats against the room's actual roster.

The backstop to the event path: LiveKit participant events can be
missed (a producer that took ownership after the join, a dropped event
during a reconnect), and an unconfirmed lease can never be granted the
floor.  Spec §2 sanctions both mechanisms — "participant events or
periodic reconciliation" — so this runs on every reconciler pass.

`confirm_present_participants(tenant_id: str, broadcast_id: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  | Tenant scope. |
| `broadcast_id` | `str` |  | Broadcast to reconcile. |

Returns: `int` — How many leases this pass confirmed.

### Method `BroadcastService.run_reconciler`

Run :meth:`reconcile_once` on a fixed period until closed.

`run_reconciler() -> None`

### Method `BroadcastService.reconcile_once`

One reconciliation pass over every broadcast this worker knows.

`reconcile_once() -> ReconcileReport`

Returns: `ReconcileReport` — What the pass observed and did.

### Method `BroadcastService.aclose`

Stop the watchdog and every producer this worker owns.

`aclose() -> None`

## Attribute `CLEANUP_TARGET_S`

Type: `float`

## Attribute `RECONCILE_INTERVAL_S`

Type: `float`

## Class `ReconcileReport`

What one reconciliation pass observed and did.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fenced_owners` | `List[str]` | `list()` |  |
| `removed_participants` | `List[Tuple[str, str]]` | `list()` |  |
| `released_leases` | `List[str]` | `list()` |  |
| `elected_moderators` | `List[Tuple[str, str]]` | `list()` |  |
| `orphaned_vendor_sessions` | `List[str]` | `list()` |  |
| `uncertain` | `List[str]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fenced_owners` | `List[str]` | `field(default_factory=list)` | Broadcast ids whose dead owner was fenced. |
| `removed_participants` | `List[Tuple[str, str]]` | `field(default_factory=list)` | ``(room, identity)`` pairs evicted from LiveKit. |
| `released_leases` | `List[str]` | `field(default_factory=list)` | Seats released after their participant was removed. |
| `elected_moderators` | `List[Tuple[str, str]]` | `field(default_factory=list)` | ``(broadcast_id, lease_id)`` successions completed. |
| `orphaned_vendor_sessions` | `List[str]` | `field(default_factory=list)` | Broadcast ids whose LiveAvatar session could not be confirmed stopped, because the owner-only vendor token died with the owner. |
| `uncertain` | `List[str]` | `field(default_factory=list)` | Broadcast ids where Redis or LiveKit was unreachable, so seats were deliberately retained. |

## Function `default_principal_resolver`

Map an authenticated user to a scoped principal.

The default takes the tenant from server configuration, never from the
request: a client-chosen tenant would defeat the whole scoping model.
Deployments with real multi-tenancy inject their own resolver.

`default_principal_resolver(user: Any, agent_id: str, *, tenant_id: str = 'default') -> ParticipantPrincipal`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user` | `Any` |  | An ``AuthenticatedUser`` or a mapping with ``user_id``. |
| `agent_id` | `str` |  | Agent being addressed. |
| `tenant_id` | `str` | `'default'` | Server-configured tenant. |

Returns: `ParticipantPrincipal` — A scoped :class:`ParticipantPrincipal`.

Raises:

- `BroadcastError` — When the caller is unauthenticated.
