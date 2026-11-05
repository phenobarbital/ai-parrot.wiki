# parrot.interfaces.file.entries

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/interfaces/file/entries.py)

Backend-neutral file-manager models shared by Graph and Google Drive managers (FEAT-608 M5).

Moved verbatim from ``graph.py``; imports neither msgraph nor aiogoogle.

## Class `DriveEntry`

One child of a folder, including folders returned by ``list_entries``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  |  |
| `name` | `str` |  |  |
| `path` | `str` |  |  |
| `is_folder` | `bool` |  |  |
| `size` | `int` | `0` |  |
| `modified_at` | `Optional[datetime]` | `None` |  |
| `web_url` | `Optional[str]` | `None` |  |
| `content_type` | `Optional[str]` | `None` |  |

## Class `GuardedFileServingExtension`

FileServingExtension that refuses (413) files larger than ``max_bytes`` before buffering them (S7, AC22).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `max_bytes` | `int` |  |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `GuardedFileServingExtension.handle_file`

`handle_file(request: web.Request) -> web.StreamResponse`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

Returns: `web.StreamResponse`
