# parrot.integrations.liveavatar.broadcast

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/liveavatar/broadcast/__init__.py)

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

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.AVATAR_STARTUP_DEADLINE_S`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `Admission`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.Admission`](ref:parrot.integrations.liveavatar.broadcast.registry).

## Alias `BroadcastAudioFrame`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.BroadcastAudioFrame`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `BroadcastDescriptor`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.BroadcastDescriptor`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `BroadcastError`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.BroadcastError`](ref:parrot.integrations.liveavatar.broadcast.errors).

## Alias `BroadcastNotReady`

Re-exported from [`parrot.integrations.liveavatar.broadcast.service.BroadcastNotReady`](ref:parrot.integrations.liveavatar.broadcast.service).

## Alias `BroadcastPublicState`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.BroadcastPublicState`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `BroadcastReason`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.BroadcastReason`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `BroadcastRegistry`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.BroadcastRegistry`](ref:parrot.integrations.liveavatar.broadcast.registry).

## Alias `BroadcastService`

Re-exported from [`parrot.integrations.liveavatar.broadcast.service.BroadcastService`](ref:parrot.integrations.liveavatar.broadcast.service).

## Alias `BroadcastSession`

Re-exported from [`parrot.integrations.liveavatar.broadcast.session.BroadcastSession`](ref:parrot.integrations.liveavatar.broadcast.session).

## Alias `BroadcastState`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.BroadcastState`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `BroadcastTerminal`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.BroadcastTerminal`](ref:parrot.integrations.liveavatar.broadcast.errors).

## Alias `BroadcastVoiceSession`

Re-exported from [`parrot.integrations.liveavatar.broadcast.voice_relay.BroadcastVoiceSession`](ref:parrot.integrations.liveavatar.broadcast.voice_relay).

## Alias `CONTROL_EXPIRY_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.CONTROL_EXPIRY_S`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `CONTROL_HEARTBEAT_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.CONTROL_HEARTBEAT_S`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `ExpiryEvent`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.ExpiryEvent`](ref:parrot.integrations.liveavatar.broadcast.registry).

## Alias `ExpiryKind`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.ExpiryKind`](ref:parrot.integrations.liveavatar.broadcast.registry).

## Alias `FloorCoordinator`

Re-exported from [`parrot.integrations.liveavatar.broadcast.floor.FloorCoordinator`](ref:parrot.integrations.liveavatar.broadcast.floor).

## Alias `FloorNotGranted`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.FloorNotGranted`](ref:parrot.integrations.liveavatar.broadcast.errors).

## Alias `FloorState`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.FloorState`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `HANDOFF_BARRIER_TIMEOUT_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.HANDOFF_BARRIER_TIMEOUT_S`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `HandRequest`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.HandRequest`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `HandoffResult`

Re-exported from [`parrot.integrations.liveavatar.broadcast.floor.HandoffResult`](ref:parrot.integrations.liveavatar.broadcast.floor).

## Alias `INPUT_SAMPLE_RATE`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.INPUT_SAMPLE_RATE`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `IdentityTombstoned`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.IdentityTombstoned`](ref:parrot.integrations.liveavatar.broadcast.errors).

## Alias `InMemoryBroadcastRegistry`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.InMemoryBroadcastRegistry`](ref:parrot.integrations.liveavatar.broadcast.registry).

## Alias `LeaseState`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.LeaseState`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `LocalSpeakerInput`

Re-exported from [`parrot.integrations.liveavatar.broadcast.worker_transport.LocalSpeakerInput`](ref:parrot.integrations.liveavatar.broadcast.worker_transport).

## Alias `MAX_QUEUED_PCM_BYTES`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.MAX_QUEUED_PCM_BYTES`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `MAX_VIEWERS`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.MAX_VIEWERS`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `NotModerator`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.NotModerator`](ref:parrot.integrations.liveavatar.broadcast.errors).

## Alias `NotOwner`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.NotOwner`](ref:parrot.integrations.liveavatar.broadcast.errors).

## Alias `NotSpeaker`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.NotSpeaker`](ref:parrot.integrations.liveavatar.broadcast.errors).

## Alias `OUTPUT_SAMPLE_RATE`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.OUTPUT_SAMPLE_RATE`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `OWNER_LEASE_TTL_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.OWNER_LEASE_TTL_S`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `OWNER_RENEW_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.OWNER_RENEW_S`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `PENDING_TTL_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.PENDING_TTL_S`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `ParticipantPrincipal`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.ParticipantPrincipal`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `ReconcileReport`

Re-exported from [`parrot.integrations.liveavatar.broadcast.service.ReconcileReport`](ref:parrot.integrations.liveavatar.broadcast.service).

## Alias `RedisBroadcastRegistry`

Re-exported from [`parrot.integrations.liveavatar.broadcast.redis_registry.RedisBroadcastRegistry`](ref:parrot.integrations.liveavatar.broadcast.redis_registry).

## Alias `ReleaseOutcome`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.ReleaseOutcome`](ref:parrot.integrations.liveavatar.broadcast.registry).

## Alias `RemoteSpeakerInput`

Re-exported from [`parrot.integrations.liveavatar.broadcast.worker_transport.RemoteSpeakerInput`](ref:parrot.integrations.liveavatar.broadcast.worker_transport).

## Alias `SpeakerConnectionExists`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.SpeakerConnectionExists`](ref:parrot.integrations.liveavatar.broadcast.errors).

## Alias `SpeakerInput`

Re-exported from [`parrot.integrations.liveavatar.broadcast.worker_transport.SpeakerInput`](ref:parrot.integrations.liveavatar.broadcast.worker_transport).

## Alias `StaleFloorEpoch`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.StaleFloorEpoch`](ref:parrot.integrations.liveavatar.broadcast.errors).

## Alias `StaleVersion`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.StaleVersion`](ref:parrot.integrations.liveavatar.broadcast.errors).

## Alias `TERMINAL_RETENTION_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.TERMINAL_RETENTION_S`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `VIEWER_CREDENTIAL_TTL_S`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.VIEWER_CREDENTIAL_TTL_S`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `ViewerJoinResponse`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.ViewerJoinResponse`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `ViewerLease`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.ViewerLease`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `ViewerLimitReached`

Re-exported from [`parrot.integrations.liveavatar.broadcast.errors.ViewerLimitReached`](ref:parrot.integrations.liveavatar.broadcast.errors).

## Alias `WorkerAddressRegistry`

Re-exported from [`parrot.integrations.liveavatar.broadcast.worker_transport.WorkerAddressRegistry`](ref:parrot.integrations.liveavatar.broadcast.worker_transport).

## Alias `WorkerRelayServer`

Re-exported from [`parrot.integrations.liveavatar.broadcast.worker_transport.WorkerRelayServer`](ref:parrot.integrations.liveavatar.broadcast.worker_transport).

## Alias `public_payload`

Re-exported from [`parrot.integrations.liveavatar.broadcast.models.public_payload`](ref:parrot.integrations.liveavatar.broadcast.models).

## Alias `validate_audio_authority`

Re-exported from [`parrot.integrations.liveavatar.broadcast.registry.validate_audio_authority`](ref:parrot.integrations.liveavatar.broadcast.registry).
