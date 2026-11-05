# parrot_tools.textfile

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/textfile.py)

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Class `FileManagementArgs`

Arguments for file management operations.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `operation` | `Literal['create', 'edit', 'delete', 'retrieve']` |  | Operation to perform: create, edit, delete, or retrieve |
| `filename` | `str` |  | Target filename or path |
| `content` | `Optional[str]` | `None` | Content for create/edit operations |
| `edit_mode` | `Optional[Literal['replace', 'append', 'prepend']]` | `'replace'` | Edit mode: replace (overwrite), append (add to end), prepend (add to beginning) |
| `extension` | `Optional[str]` | `'txt'` | File extension for create operation |
| `output_dir` | `Optional[str]` | `None` | Output directory (relative or absolute) |
| `retrieve_metadata` | `Optional[bool]` | `False` | For retrieve: return metadata only (no content) |
| `max_lines` | `Optional[int]` | `None` | For retrieve: limit number of lines to return |

### Method `FileManagementArgs.validate_operation`

Validate operation type.

`validate_operation(v)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |

### Method `FileManagementArgs.validate_content`

Ensure content is provided for create/edit operations.

`validate_content(v, info)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |
| `info` |  |  |  |

## Class `TextFileTool`

Comprehensive file management tool supporting CRUD operations.
