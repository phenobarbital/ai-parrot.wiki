# parrot.integrations.slack.files

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/slack/files.py)

File handling for Slack integration.

Provides functions for downloading and uploading files using
Slack's authenticated API, including the v2 async upload flow.

Part of FEAT-010: Slack Wrapper Integration Enhancements.

## Attribute `PROCESSABLE_MIME_TYPES`

## Function `download_slack_file`

Download a file from Slack using bot token authentication.

Slack files require authentication via the bot token in the
Authorization header. This function downloads supported file
types to a local directory.

Example::

    file_info = event["files"][0]
    path = await download_slack_file(file_info, bot_token)
    if path:
        content = await process_file(path)

`download_slack_file(file_info: Dict[str, Any], bot_token: str, download_dir: Optional[str] = None, allowed_types: Optional[set] = None) -> Optional[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_info` | `Dict[str, Any]` |  | File metadata from Slack event containing url_private_download or url_private, mimetype, name. |
| `bot_token` | `str` |  | Slack bot OAuth token (xoxb-...). |
| `download_dir` | `Optional[str]` | `None` | Directory to save file. If None, uses temp dir. |
| `allowed_types` | `Optional[set]` | `None` | Set of allowed MIME types. Defaults to PROCESSABLE_MIME_TYPES if None. |

Returns: `Optional[Path]` — Path to downloaded file, or None if download failed or MIME type is not supported.

## Function `extract_files_from_event`

Extract file information from a Slack event.

`extract_files_from_event(event: Dict[str, Any]) -> List[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `event` | `Dict[str, Any]` |  | The Slack event dictionary. |

Returns: `List[Dict[str, Any]]` — List of file info dictionaries from the event.

## Function `get_file_extension`

Get file extension from file info.

`get_file_extension(file_info: Dict[str, Any]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_info` | `Dict[str, Any]` |  | File metadata from Slack event. |

Returns: `str` — File extension including the dot (e.g., ".pdf").

## Function `is_processable_file`

Check if a file can be processed by AI-Parrot loaders.

`is_processable_file(file_info: Dict[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `file_info` | `Dict[str, Any]` |  | File metadata from Slack event. |

Returns: `bool` — True if the file's MIME type is supported.

## Attribute `logger`

## Function `upload_file_to_slack`

Upload file to Slack using v2 async upload flow.

The v2 upload flow is a 3-step process:
1. Get upload URL via files.getUploadURLExternal
2. Upload file content to the provided URL
3. Complete upload via files.completeUploadExternal

This method is preferred over the deprecated files.upload API.

Example::

    success = await upload_file_to_slack(
        bot_token="xoxb-...",
        channel="C123456",
        file_path=Path("report.pdf"),
        title="Monthly Report",
        initial_comment="Here's the report you requested!",
    )

`upload_file_to_slack(bot_token: str, channel: str, file_path: Path, title: Optional[str] = None, thread_ts: Optional[str] = None, initial_comment: Optional[str] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_token` | `str` |  | Slack bot OAuth token (xoxb-...). |
| `channel` | `str` |  | Channel ID to share the file in. |
| `file_path` | `Path` |  | Path to the file to upload. |
| `title` | `Optional[str]` | `None` | Optional title for the file. |
| `thread_ts` | `Optional[str]` | `None` | Optional thread timestamp to reply to. |
| `initial_comment` | `Optional[str]` | `None` | Optional comment to add with the file. |

Returns: `bool` — True if upload succeeded, False otherwise.
