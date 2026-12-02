# parrot_loaders.mobiloader

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-loaders/src/parrot_loaders/mobiloader.py)

MOBI/KF8 adapter for the shared structured ebook loader.

## Alias `EpubLoader`

Re-exported from [`parrot_loaders.epubloader.EpubLoader`](API-Reference-parrot_loaders.epubloader).

## Class `MobiLoader`

Load unencrypted MOBI using the same section contract as EPUB.

KF8 output is parsed as EPUB. Legacy MOBI7 output uses its NCX navigation
and HTML anchors; explicit HTML navigation or headings provide fallbacks.
Source provenance always refers to the original MOBI, never temporary files.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `str \| PurePath \| list[PurePath] \| None` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `extensions` | `list[str]` |  |

## Class `MobiLoaderError`

A MOBI source cannot be decoded into a structured text ebook.

## Alias `normalize_href`

Re-exported from [`parrot_loaders.epubloader.normalize_href`](API-Reference-parrot_loaders.epubloader).
