# parrot_loaders.files.abstract

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-loaders/src/parrot_loaders/files/abstract.py)

## Class `FilePlugin`

FilePlugin is a base class for Open Files.
It provides a common interface for all opening all kind of iles.
Subclasses should implement the `open` method to define
the specific file processing logic.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `FilePlugin.read`

Return the content of the file, need to be implemented in the subclass.

`read()`
