# parrot.tools.compression.codecs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/tools/compression/codecs/__init__.py)

Codec implementations for the tool-result compression pipeline.

Individual codec modules (e.g. ``json_compact``, ``columnar``) register
themselves against :func:`parrot.tools.compression.register_codec` as an
import side effect. Importing this package imports all built-in codecs.

## Submodules

- [`parrot.tools.compression.codecs.columnar`](API-Reference-parrot.tools.compression.codecs.columnar)
- [`parrot.tools.compression.codecs.json_compact`](API-Reference-parrot.tools.compression.codecs.json_compact)
