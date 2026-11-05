# parrot.sdd.techwiki.naming

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/sdd/techwiki/naming.py)

GitHub Wiki page-naming rules and link rewriting.

## Class `PageNameError`

Raised for a title GitHub would rewrite (literal hyphen) or an empty title.

## Function `page_name`

Return the GitHub wiki page name with spaces represented by hyphens.

`page_name(section: str | None, title: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `section` | `str \| None` |  | Optional wiki section name. |
| `title` | `str` |  | Human-readable page title. |

Returns: `str` — The GitHub Wiki page name.

Raises:

- `PageNameError` — If the title is empty or the title or section has a literal hyphen.

## Function `page_title`

Extract frontmatter title, first H1, or a title-cased file stem.

`page_title(path: Path, text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | Markdown path used for the fallback stem. |
| `text` | `str` |  | Complete markdown text. |

Returns: `str` — The resolved page title.

## Function `rewrite_links`

Rewrite resolved relative Markdown and ``ref:`` links to wiki links.

`rewrite_links(text: str, resolver: Callable[[str], str | None]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Markdown content. |
| `resolver` | `Callable[[str], str \| None]` |  | Maps a relative path or ``ref:<module>`` to a wiki page name. |

Returns: `str` — Markdown content with resolved links converted to ``[[Page Name]]``.
