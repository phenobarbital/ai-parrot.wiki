# parrot.outputs.formats.slack

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-visualizations/src/parrot/outputs/formats/slack.py)

Slack output renderer.

Lightweight renderer that extracts plain text for Slack delivery.
Slack-specific mrkdwn formatting is handled downstream by the
SlackAgentWrapper._build_blocks() method via the ParsedResponse parser.

## Alias `BaseRenderer`

Re-exported from [`parrot.outputs.formats.base.BaseRenderer`](API-Reference-parrot.outputs.formats.base).

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Attribute `SLACK_SYSTEM_PROMPT`

## Class `SlackRenderer`

Renderer for Slack output — returns plain text / markdown.

### Method `SlackRenderer.render`

Render response as plain text for Slack.

`render(response: Any, environment: str = 'default', export_format: str = 'html', include_code: bool = False, **kwargs) -> Tuple[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |
| `environment` | `str` | `'default'` |  |
| `export_format` | `str` | `'html'` |  |
| `include_code` | `bool` | `False` |  |
| `**kwargs` |  | `{}` |  |

Returns: `Tuple[str, Any]`

## Alias `register_renderer`

Re-exported from [`parrot.outputs.formats.register_renderer`](API-Reference-parrot.outputs.formats).
