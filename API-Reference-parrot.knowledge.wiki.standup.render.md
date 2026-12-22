# parrot.knowledge.wiki.standup.render

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/standup/render.py)

Pure localized Markdown rendering for daily and period briefs.

## Alias `BriefDocument`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefDocument`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `BriefItem`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefItem`](API-Reference-parrot.knowledge.wiki.standup.models).

## Alias `BriefSection`

Re-exported from [`parrot.knowledge.wiki.standup.models.BriefSection`](API-Reference-parrot.knowledge.wiki.standup.models).

## Attribute `HEADINGS`

Type: `dict[str, dict[str, str]]`

## Alias `ProjectSlice`

Re-exported from [`parrot.knowledge.wiki.standup.models.ProjectSlice`](API-Reference-parrot.knowledge.wiki.standup.models).

## Function `render_markdown`

Render stable daily or roll-up Markdown sections and source references.

`render_markdown(doc: BriefDocument, language: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `doc` | `BriefDocument` |  | Fully collected brief data. |
| `language` | `str` |  | Heading language, either ``en`` or ``es``. |

Returns: `str` — Localized deterministic Markdown with source titles left verbatim.

Raises:

- `ValueError` — If ``language`` is not supported.
