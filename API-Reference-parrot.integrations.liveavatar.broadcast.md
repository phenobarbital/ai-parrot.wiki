# parrot.integrations.liveavatar.broadcast

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/broadcast/__init__.py)

Moderated multi-browser broadcast for the Nova VoiceBot avatar (FEAT-537).

One Nova VoiceBot conversation, one LiveAvatar LITE generation session and one
LiveKit room, fanned out to up to ten receiving browsers.  The first admitted
participant becomes moderator and can grant a single exclusive speaking floor
to another participant.

Public re-exports for ``parrot.integrations.liveavatar.broadcast``.
Implementation lives in the individual submodules.

``RedisBroadcastRegistry`` is exported **lazily** through ``__getattr__``: the
``redis`` driver is an optional dependency (the ``broadcast`` extra), and
importing this package must keep working — for the models, the in-memory
registry and every deterministic unit test — on an installation that has no
``redis`` at all.

## Alias `AVATAR_STARTUP_DEADLINE_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.AVATAR_STARTUP_DEADLINE_S`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `Admission`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.Admission`](API-Reference-parrot.integrations.liveavatar.broadcast.registry).

## Alias `BroadcastAudioFrame`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.BroadcastAudioFrame`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `BroadcastDescriptor`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.BroadcastDescriptor`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `BroadcastError`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.BroadcastError`](API-Reference-parrot.integrations.liveavatar.broadcast.errors).

## Alias `BroadcastNotReady`

Re-exported from [`parrot.integrations.liveavatar.broadcast.service.BroadcastNotReady`](API-Reference-parrot.integrations.liveavatar.broadcast.service).

## Alias `BroadcastPublicState`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.BroadcastPublicState`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `BroadcastReason`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.BroadcastReason`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `BroadcastRegistry`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.BroadcastRegistry`](API-Reference-parrot.integrations.liveavatar.broadcast.registry).

## Alias `BroadcastService`

Re-exported from [`parrot.integrations.liveavatar.broadcast.service.BroadcastService`](API-Reference-parrot.integrations.liveavatar.broadcast.service).

## Alias `BroadcastSession`

Re-exported from [`parrot.integrations.liveavatar.broadcast.session.BroadcastSession`](API-Reference-parrot.integrations.liveavatar.broadcast.session).

## Alias `BroadcastState`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.BroadcastState`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `BroadcastTerminal`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.BroadcastTerminal`](API-Reference-parrot.integrations.liveavatar.broadcast.errors).

## Alias `BroadcastVoiceSession`

Re-exported from [`parrot.integrations.liveavatar.broadcast.voice_relay.BroadcastVoiceSession`](API-Reference-parrot.integrations.liveavatar.broadcast.voice_relay).

## Alias `CONTROL_EXPIRY_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.CONTROL_EXPIRY_S`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `CONTROL_HEARTBEAT_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.CONTROL_HEARTBEAT_S`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `ExpiryEvent`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.ExpiryEvent`](API-Reference-parrot.integrations.liveavatar.broadcast.registry).

## Alias `ExpiryKind`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.ExpiryKind`](API-Reference-parrot.integrations.liveavatar.broadcast.registry).

## Alias `FloorCoordinator`

Re-exported from [`parrot.integrations.liveavatar.broadcast.floor.FloorCoordinator`](API-Reference-parrot.integrations.liveavatar.broadcast.floor).

## Alias `FloorNotGranted`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.FloorNotGranted`](API-Reference-parrot.integrations.liveavatar.broadcast.errors).

## Alias `FloorState`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.FloorState`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `HANDOFF_BARRIER_TIMEOUT_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.HANDOFF_BARRIER_TIMEOUT_S`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `HandRequest`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.HandRequest`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `HandoffResult`

Re-exported from [`parrot.integrations.liveavatar.broadcast.floor.HandoffResult`](API-Reference-parrot.integrations.liveavatar.broadcast.floor).

## Alias `INPUT_SAMPLE_RATE`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.INPUT_SAMPLE_RATE`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `IdentityTombstoned`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.IdentityTombstoned`](API-Reference-parrot.integrations.liveavatar.broadcast.errors).

## Alias `InMemoryBroadcastRegistry`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.InMemoryBroadcastRegistry`](API-Reference-parrot.integrations.liveavatar.broadcast.registry).

## Alias `LeaseState`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.LeaseState`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `LocalSpeakerInput`

Re-exported from [`parrot.integrations.liveavatar.broadcast.worker_transport.LocalSpeakerInput`](API-Reference-parrot.integrations.liveavatar.broadcast.worker_transport).

## Alias `MAX_QUEUED_PCM_BYTES`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.MAX_QUEUED_PCM_BYTES`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `MAX_VIEWERS`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.MAX_VIEWERS`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `NotModerator`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.NotModerator`](API-Reference-parrot.integrations.liveavatar.broadcast.errors).

## Alias `NotOwner`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.NotOwner`](API-Reference-parrot.integrations.liveavatar.broadcast.errors).

## Alias `NotSpeaker`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.NotSpeaker`](API-Reference-parrot.integrations.liveavatar.broadcast.errors).

## Alias `OUTPUT_SAMPLE_RATE`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.OUTPUT_SAMPLE_RATE`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `OWNER_LEASE_TTL_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.OWNER_LEASE_TTL_S`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `OWNER_RENEW_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.OWNER_RENEW_S`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `PENDING_TTL_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.PENDING_TTL_S`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `ParticipantPrincipal`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.ParticipantPrincipal`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `ReconcileReport`

Re-exported from [`parrot.integrations.liveavatar.broadcast.service.ReconcileReport`](API-Reference-parrot.integrations.liveavatar.broadcast.service).

## Alias `RedisBroadcastRegistry`

Re-exported from [`parrot.integrations.liveavatar.broadcast.redis_registry.RedisBroadcastRegistry`](API-Reference-parrot.integrations.liveavatar.broadcast.redis_registry).

## Alias `ReleaseOutcome`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.ReleaseOutcome`](API-Reference-parrot.integrations.liveavatar.broadcast.registry).

## Alias `RemoteSpeakerInput`

Re-exported from [`parrot.integrations.liveavatar.broadcast.worker_transport.RemoteSpeakerInput`](API-Reference-parrot.integrations.liveavatar.broadcast.worker_transport).

## Alias `SpeakerConnectionExists`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.SpeakerConnectionExists`](API-Reference-parrot.integrations.liveavatar.broadcast.errors).

## Alias `SpeakerInput`

Re-exported from [`parrot.integrations.liveavatar.broadcast.worker_transport.SpeakerInput`](API-Reference-parrot.integrations.liveavatar.broadcast.worker_transport).

## Alias `StaleFloorEpoch`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.StaleFloorEpoch`](API-Reference-parrot.integrations.liveavatar.broadcast.errors).

## Alias `StaleVersion`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.StaleVersion`](API-Reference-parrot.integrations.liveavatar.broadcast.errors).

## Alias `TERMINAL_RETENTION_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.TERMINAL_RETENTION_S`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `VIEWER_CREDENTIAL_TTL_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.VIEWER_CREDENTIAL_TTL_S`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `ViewerJoinResponse`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.ViewerJoinResponse`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `ViewerLease`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.ViewerLease`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `ViewerLimitReached`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.ViewerLimitReached`](API-Reference-parrot.integrations.liveavatar.broadcast.errors).

## Alias `WorkerAddressRegistry`

Re-exported from [`parrot.integrations.liveavatar.broadcast.worker_transport.WorkerAddressRegistry`](API-Reference-parrot.integrations.liveavatar.broadcast.worker_transport).

## Alias `WorkerRelayServer`

Re-exported from [`parrot.integrations.liveavatar.broadcast.worker_transport.WorkerRelayServer`](API-Reference-parrot.integrations.liveavatar.broadcast.worker_transport).

## Alias `public_payload`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.public_payload`](API-Reference-parrot.integrations.liveavatar.broadcast.models).

## Alias `validate_audio_authority`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.validate_audio_authority`](API-Reference-parrot.integrations.liveavatar.broadcast.registry).
