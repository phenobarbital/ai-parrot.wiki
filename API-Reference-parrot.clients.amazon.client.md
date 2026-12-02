# parrot.clients.amazon.client

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-client-amazon/src/parrot/clients/amazon/client.py)

Amazon provider aggregator module (FEAT-523 folder convention, TASK-2845).

``amazon/`` is a multi-client provider folder (spec §2: "one package per
provider, several clients per package," like ``google/``, ``anthropic/`` and
``openai/``): Bedrock Converse, Nova and Bedrock Mantle share
:mod:`parrot.clients.amazon.models`. The real client implementations stay in
their own modules — ``bedrock.py`` (:class:`BedrockConverseBase`,
:class:`BedrockConverseClient`) and ``nova/`` (:class:`NovaClient`,
:class:`BedrockMantleClient`) — this module only re-exports them so the
folder satisfies the three-canonical-files convention
(``__init__.py``/``client.py``/``models.py``).

## Alias `BedrockConverseBase`

Re-exported from [`parrot.clients.amazon.bedrock.BedrockConverseBase`](API-Reference-parrot.clients.amazon.bedrock).

## Alias `BedrockConverseClient`

Re-exported from [`parrot.clients.amazon.bedrock.BedrockConverseClient`](API-Reference-parrot.clients.amazon.bedrock).

## Alias `BedrockMantleClient`

Re-exported from [`parrot.clients.amazon.nova.BedrockMantleClient`](API-Reference-parrot.clients.amazon.nova).

## Alias `NovaClient`

Re-exported from [`parrot.clients.amazon.nova.NovaClient`](API-Reference-parrot.clients.amazon.nova).
