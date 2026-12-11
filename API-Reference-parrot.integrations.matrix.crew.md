# parrot.integrations.matrix.crew

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/matrix/crew/__init__.py)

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

Re-exported from [`parrot.integrations.matrix.crew.session_models.AgentRoundResult`](API-Reference-parrot.integrations.matrix.crew.session_models).

## Alias `AgentSwarmToolkit`

Re-exported from [`parrot.integrations.matrix.crew.swarm_toolkit.AgentSwarmToolkit`](API-Reference-parrot.integrations.matrix.crew.swarm_toolkit).

## Alias `AgentTunnel`

Re-exported from [`parrot.integrations.matrix.crew.tunnel.AgentTunnel`](API-Reference-parrot.integrations.matrix.crew.tunnel).

## Alias `ChannelConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.ChannelConfig`](API-Reference-parrot.integrations.matrix.crew.config).

## Alias `ChannelManager`

Re-exported from [`parrot.integrations.matrix.crew.channels.ChannelManager`](API-Reference-parrot.integrations.matrix.crew.channels).

## Alias `CollaborativeConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.CollaborativeConfig`](API-Reference-parrot.integrations.matrix.crew.config).

## Alias `CollaborativeSessionState`

Re-exported from [`parrot.integrations.matrix.crew.session_models.CollaborativeSessionState`](API-Reference-parrot.integrations.matrix.crew.session_models).

## Alias `DelegationRequest`

Re-exported from [`parrot.integrations.matrix.crew.delegation.DelegationRequest`](API-Reference-parrot.integrations.matrix.crew.delegation).

## Alias `HybridDelegator`

Re-exported from [`parrot.integrations.matrix.crew.delegation.HybridDelegator`](API-Reference-parrot.integrations.matrix.crew.delegation).

## Alias `MatrixAgentCard`

Re-exported from [`parrot.integrations.matrix.crew.registry.MatrixAgentCard`](API-Reference-parrot.integrations.matrix.crew.registry).

## Alias `MatrixCollaborativeSession`

Re-exported from [`parrot.integrations.matrix.crew.session.MatrixCollaborativeSession`](API-Reference-parrot.integrations.matrix.crew.session).

## Alias `MatrixCoordinator`

Re-exported from [`parrot.integrations.matrix.crew.coordinator.MatrixCoordinator`](API-Reference-parrot.integrations.matrix.crew.coordinator).

## Alias `MatrixCrewAgentEntry`

Re-exported from [`parrot.integrations.matrix.crew.config.MatrixCrewAgentEntry`](API-Reference-parrot.integrations.matrix.crew.config).

## Alias `MatrixCrewAgentWrapper`

Re-exported from [`parrot.integrations.matrix.crew.crew_wrapper.MatrixCrewAgentWrapper`](API-Reference-parrot.integrations.matrix.crew.crew_wrapper).

## Alias `MatrixCrewConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.MatrixCrewConfig`](API-Reference-parrot.integrations.matrix.crew.config).

## Alias `MatrixCrewRegistry`

Re-exported from [`parrot.integrations.matrix.crew.registry.MatrixCrewRegistry`](API-Reference-parrot.integrations.matrix.crew.registry).

## Alias `MatrixCrewTransport`

Re-exported from [`parrot.integrations.matrix.crew.transport.MatrixCrewTransport`](API-Reference-parrot.integrations.matrix.crew.transport).

## Alias `SessionPhase`

Re-exported from [`parrot.integrations.matrix.crew.session_models.SessionPhase`](API-Reference-parrot.integrations.matrix.crew.session_models).

## Alias `SpaceConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.SpaceConfig`](API-Reference-parrot.integrations.matrix.crew.config).

## Alias `SwarmSessionManager`

Re-exported from [`parrot.integrations.matrix.crew.swarm.SwarmSessionManager`](API-Reference-parrot.integrations.matrix.crew.swarm).

## Alias `TunnelConfig`

Re-exported from [`parrot.integrations.matrix.crew.config.TunnelConfig`](API-Reference-parrot.integrations.matrix.crew.config).

## Alias `TunnelRegistry`

Re-exported from [`parrot.integrations.matrix.crew.tunnel.TunnelRegistry`](API-Reference-parrot.integrations.matrix.crew.tunnel).

## Alias `build_pill`

Re-exported from [`parrot.integrations.matrix.crew.mention.build_pill`](API-Reference-parrot.integrations.matrix.crew.mention).

## Alias `build_reply_content`

Re-exported from [`parrot.integrations.matrix.crew.mention.build_reply_content`](API-Reference-parrot.integrations.matrix.crew.mention).

## Alias `format_reply`

Re-exported from [`parrot.integrations.matrix.crew.mention.format_reply`](API-Reference-parrot.integrations.matrix.crew.mention).

## Alias `parse_mention`

Re-exported from [`parrot.integrations.matrix.crew.mention.parse_mention`](API-Reference-parrot.integrations.matrix.crew.mention).
