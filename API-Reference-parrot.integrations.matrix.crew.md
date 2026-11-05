# parrot.integrations.matrix.crew

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/__init__.py)

Matrix multi-agent crew integration package.

Provides all components needed to run a crew of AI agents on a Matrix
homeserver via the Application Service protocol.

Public API::

    from parrot.integrations.matrix.crew import (
        MatrixCrewConfig,
        MatrixCrewAgentEntry,
        MatrixCrewRegistry,
        MatrixAgentCard,
        MatrixCoordinator,
        MatrixCrewAgentWrapper,
        MatrixCrewTransport,
        parse_mention,
        format_reply,
        build_pill,
    )

## Alias `AgentRoundResult`

Re-exported from [`parrot.integrations.matrix.crew.session_models.AgentRoundResult`](ref:parrot.integrations.matrix.crew.session_models).

## Alias `AgentSwarmToolkit`

Re-exported from [`parrot.integrations.matrix.crew.swarm_toolkit.AgentSwarmToolkit`](ref:parrot.integrations.matrix.crew.swarm_toolkit).

## Alias `AgentTunnel`

Re-exported from [`parrot.integrations.matrix.crew.tunnel.AgentTunnel`](ref:parrot.integrations.matrix.crew.tunnel).

## Alias `ChannelConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.ChannelConfig`](ref:parrot.integrations.matrix.crew.config).

## Alias `ChannelManager`

Re-exported from [`parrot.integrations.matrix.crew.channels.ChannelManager`](ref:parrot.integrations.matrix.crew.channels).

## Alias `CollaborativeConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.CollaborativeConfig`](ref:parrot.integrations.matrix.crew.config).

## Alias `CollaborativeSessionState`

Re-exported from [`parrot.integrations.matrix.crew.session_models.CollaborativeSessionState`](ref:parrot.integrations.matrix.crew.session_models).

## Alias `DelegationRequest`

Re-exported from [`parrot.integrations.matrix.crew.delegation.DelegationRequest`](ref:parrot.integrations.matrix.crew.delegation).

## Alias `HybridDelegator`

Re-exported from [`parrot.integrations.matrix.crew.delegation.HybridDelegator`](ref:parrot.integrations.matrix.crew.delegation).

## Alias `MatrixAgentCard`

Re-exported from [`parrot.integrations.matrix.crew.registry.MatrixAgentCard`](ref:parrot.integrations.matrix.crew.registry).

## Alias `MatrixCollaborativeSession`

Re-exported from [`parrot.integrations.matrix.crew.session.MatrixCollaborativeSession`](ref:parrot.integrations.matrix.crew.session).

## Alias `MatrixCoordinator`

Re-exported from [`parrot.integrations.matrix.crew.coordinator.MatrixCoordinator`](ref:parrot.integrations.matrix.crew.coordinator).

## Alias `MatrixCrewAgentEntry`

Re-exported from [`parrot.integrations.matrix.crew.config.MatrixCrewAgentEntry`](ref:parrot.integrations.matrix.crew.config).

## Alias `MatrixCrewAgentWrapper`

Re-exported from [`parrot.integrations.matrix.crew.crew_wrapper.MatrixCrewAgentWrapper`](ref:parrot.integrations.matrix.crew.crew_wrapper).

## Alias `MatrixCrewConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.MatrixCrewConfig`](ref:parrot.integrations.matrix.crew.config).

## Alias `MatrixCrewRegistry`

Re-exported from [`parrot.integrations.matrix.crew.registry.MatrixCrewRegistry`](ref:parrot.integrations.matrix.crew.registry).

## Alias `MatrixCrewTransport`

Re-exported from [`parrot.integrations.matrix.crew.transport.MatrixCrewTransport`](ref:parrot.integrations.matrix.crew.transport).

## Alias `SessionPhase`

Re-exported from [`parrot.integrations.matrix.crew.session_models.SessionPhase`](ref:parrot.integrations.matrix.crew.session_models).

## Alias `SpaceConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.SpaceConfig`](ref:parrot.integrations.matrix.crew.config).

## Alias `SwarmSessionManager`

Re-exported from [`parrot.integrations.matrix.crew.swarm.SwarmSessionManager`](ref:parrot.integrations.matrix.crew.swarm).

## Alias `TunnelConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.TunnelConfig`](ref:parrot.integrations.matrix.crew.config).

## Alias `TunnelRegistry`

Re-exported from [`parrot.integrations.matrix.crew.tunnel.TunnelRegistry`](ref:parrot.integrations.matrix.crew.tunnel).

## Alias `build_pill`

Re-exported from [`parrot.integrations.matrix.crew.mention.build_pill`](ref:parrot.integrations.matrix.crew.mention).

## Alias `build_reply_content`

Re-exported from [`parrot.integrations.matrix.crew.mention.build_reply_content`](ref:parrot.integrations.matrix.crew.mention).

## Alias `format_reply`

Re-exported from [`parrot.integrations.matrix.crew.mention.format_reply`](ref:parrot.integrations.matrix.crew.mention).

## Alias `parse_mention`

Re-exported from [`parrot.integrations.matrix.crew.mention.parse_mention`](ref:parrot.integrations.matrix.crew.mention).
