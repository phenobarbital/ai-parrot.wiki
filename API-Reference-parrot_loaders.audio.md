# parrot_loaders.audio

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-loaders/src/parrot_loaders/audio.py)

## Class `AudioLoader`

Generating transcripts from local Audio.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `extensions` | `List[str]` |  |

### Method `AudioLoader.load_video`

`load_video(path)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` |  |  |  |

### Method `AudioLoader.load_audio`

`load_audio(path: PurePath) -> list`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `PurePath` |  |  |

Returns: `list`

### Method `AudioLoader.extract_audio`

Extract audio transcript and summary from a local audio file.

`extract_audio(path: PurePath) -> list`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `PurePath` |  |  |

Returns: `list`

## Alias `BaseVideoLoader`

Re-exported from [`parrot_loaders.basevideo.BaseVideoLoader`](API-Reference-parrot_loaders.basevideo).
