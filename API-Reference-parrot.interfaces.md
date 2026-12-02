# parrot.interfaces

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/interfaces/__init__.py)

Interfaces package - Mixins for bot functionality.

This package contains interface classes that provide specific functionality
to bot implementations through multiple inheritance.

Heavy interfaces (ToolInterface, VectorInterface) are lazy-loaded to avoid
pulling in all LLM client dependencies at import time.

## Alias `FileManagerInterface`

Re-exported from [`parrot.interfaces.file.FileManagerInterface`](API-Reference-parrot.interfaces.file).

## Alias `FileMetadata`

Re-exported from [`parrot.interfaces.file.FileMetadata`](API-Reference-parrot.interfaces.file).
