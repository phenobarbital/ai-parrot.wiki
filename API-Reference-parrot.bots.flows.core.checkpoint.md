# parrot.bots.flows.core.checkpoint

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/bots/flows/core/checkpoint/__init__.py)

AgentsFlow state checkpointing plane (FEAT-399).

A sibling of `core/storage/` (the results/audit plane): checkpoints are
recoverable *state* (expiring by default, opt-in durable), not audit
*results*. See `sdd/specs/agentsflow-state-checkpointing.spec.md`.

## Alias `CheckpointFingerprintMismatchError`

Re-exported from [`parrot.bots.flows.core.checkpoint.errors.CheckpointFingerprintMismatchError`](API-Reference-parrot.bots.flows.core.checkpoint.errors).

## Alias `CheckpointInputMetadata`

Re-exported from [`parrot.bots.flows.core.checkpoint.model.CheckpointInputMetadata`](API-Reference-parrot.bots.flows.core.checkpoint.model).

## Alias `CheckpointNotFoundError`

Re-exported from [`parrot.bots.flows.core.checkpoint.errors.CheckpointNotFoundError`](API-Reference-parrot.bots.flows.core.checkpoint.errors).

## Alias `CheckpointPersistenceError`

Re-exported from [`parrot.bots.flows.core.checkpoint.errors.CheckpointPersistenceError`](API-Reference-parrot.bots.flows.core.checkpoint.errors).

## Alias `CheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.CheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint.store).

## Alias `ContextSnapshot`

Re-exported from [`parrot.bots.flows.core.checkpoint.model.ContextSnapshot`](API-Reference-parrot.bots.flows.core.checkpoint.model).

## Alias `DurableCheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.DurableCheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint.store).

## Alias `FlowCheckpoint`

Re-exported from [`parrot.bots.flows.core.checkpoint.model.FlowCheckpoint`](API-Reference-parrot.bots.flows.core.checkpoint.model).

## Alias `FlowCheckpointer`

Re-exported from [`parrot.bots.flows.core.checkpoint.checkpointer.FlowCheckpointer`](API-Reference-parrot.bots.flows.core.checkpoint.checkpointer).

## Alias `FlowLockedError`

Re-exported from [`parrot.bots.flows.core.checkpoint.errors.FlowLockedError`](API-Reference-parrot.bots.flows.core.checkpoint.errors).

## Alias `FlowNotExportableError`

Re-exported from [`parrot.bots.flows.core.checkpoint.errors.FlowNotExportableError`](API-Reference-parrot.bots.flows.core.checkpoint.errors).

## Alias `FlowRecoveryService`

Re-exported from [`parrot.bots.flows.core.checkpoint.recovery.FlowRecoveryService`](API-Reference-parrot.bots.flows.core.checkpoint.recovery).

## Alias `FlowStateSerializer`

Re-exported from [`parrot.bots.flows.core.checkpoint.serializer.FlowStateSerializer`](API-Reference-parrot.bots.flows.core.checkpoint.serializer).

## Alias `MemoryRefs`

Re-exported from [`parrot.bots.flows.core.checkpoint.model.MemoryRefs`](API-Reference-parrot.bots.flows.core.checkpoint.model).

## Alias `NodeStateSnapshot`

Re-exported from [`parrot.bots.flows.core.checkpoint.model.NodeStateSnapshot`](API-Reference-parrot.bots.flows.core.checkpoint.model).

## Alias `RedisCheckpointStore`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.RedisCheckpointStore`](API-Reference-parrot.bots.flows.core.checkpoint.store).

## Alias `get_checkpoint_store`

Re-exported from [`parrot.bots.flows.core.checkpoint.store.get_checkpoint_store`](API-Reference-parrot.bots.flows.core.checkpoint.store).

## Alias `get_recovery_service`

Re-exported from [`parrot.bots.flows.core.checkpoint.recovery.get_recovery_service`](API-Reference-parrot.bots.flows.core.checkpoint.recovery).

## Alias `register_checkpoint_type`

Re-exported from [`parrot.bots.flows.core.checkpoint.serializer.register_checkpoint_type`](API-Reference-parrot.bots.flows.core.checkpoint.serializer).
