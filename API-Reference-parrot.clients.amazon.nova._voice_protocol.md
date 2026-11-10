# parrot.clients.amazon.nova._voice_protocol

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-client-amazon/src/parrot/clients/amazon/nova/_voice_protocol.py)

Compatibility for Bedrock gateway errors in the optional voice SDK.

Import only on the voice path: the Smithy SDK requires Python 3.12+.
SDK 0.7.0 ignores the capitalized ``Message`` sent by the Bedrock gateway,
losing the IAM denial reason. Normalize just this error field before using
the SDK's usual modeled-error deserializer.

## Class `NovaVoiceProtocol`

Preserve gateway error messages without changing successful streams.
