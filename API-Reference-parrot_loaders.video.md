# parrot_loaders.video

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-loaders/src/parrot_loaders/video.py)

## Alias `BaseVideoLoader`

Re-exported from [`parrot_loaders.basevideo.BaseVideoLoader`](API-Reference-parrot_loaders.basevideo).

## Class `VideoLoader`

Generating Video transcripts from URL Videos.

### Method `VideoLoader.download_video`

Downloads a video from a URL using yt-dlp.

`download_video(url: str, path: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `path` | `str` |  |  |

Returns: `Path`

### Method `VideoLoader.load_video`

`load_video(url: str, video_title: str, transcript: str) -> list`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `video_title` | `str` |  |  |
| `transcript` | `str` |  |  |

Returns: `list`

### Method `VideoLoader.parse`

`parse(source)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` |  |  |  |
