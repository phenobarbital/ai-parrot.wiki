# parrot_loaders.videolocal

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-loaders/src/parrot_loaders/videolocal.py)

## Alias `BaseVideoLoader`

Re-exported from [`parrot_loaders.basevideo.BaseVideoLoader`](API-Reference-parrot_loaders.basevideo).

## Class `VideoLocalLoader`

Generating Video transcripts from local Videos.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `source` | `List[Union[str, PurePath]]` | `None` |  |
| `tokenizer` | `Union[str, Callable]` | `None` |  |
| `text_splitter` | `Union[str, Callable]` | `None` |  |
| `source_type` | `str` | `'video'` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `extensions` | `List[str]` |  |
| `extract_frames` | `bool` |  |
| `seconds_per_frame` | `int` |  |
| `compress_speed` | `bool` |  |
| `speed_factor` | `float` |  |

### Method `VideoLocalLoader.load_video`

`load_video(url: str, video_title: str, transcript: str) -> list`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  |  |
| `video_title` | `str` |  |  |
| `transcript` | `str` |  |  |

Returns: `list`

## Function `split_text`

Split text into chunks of a maximum length, ensuring not to break words.

`split_text(text, max_length)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` |  |  |  |
| `max_length` |  |  |  |
