# parrot.notifications

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/notifications/__init__.py)

Notification Mixin for AI-Parrot Agents.

Provides notification capabilities to agents using the async-notify library.

## Class `FileType`

File types for smart handling.

## Class `NotificationConfig`

Configuration for sending notifications.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `NotificationProvider` | `NotificationProvider.EMAIL` |  |
| `recipients` | `Union[List[Actor], Actor, Channel, Chat]` | `None` |  |
| `subject` | `Optional[str]` | `None` |  |
| `template` | `Optional[str]` | `None` |  |
| `disable_notification` | `bool` | `False` |  |
| `with_attachments` | `bool` | `True` |  |
| `teams_config` | `Optional[Dict[str, Any]]` | `None` |  |
| `teams_card` | `Optional[Union[TeamsCard, Dict[str, Any]]]` | `None` |  |
| `provider_kwargs` | `Optional[Dict[str, Any]]` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `NotificationProvider` | `NotificationProvider.EMAIL` |  |
| `recipients` | `Union[List[Actor], Actor, Channel, Chat]` | `None` |  |
| `subject` | `Optional[str]` | `None` |  |
| `template` | `Optional[str]` | `None` |  |
| `disable_notification` | `bool` | `False` |  |
| `with_attachments` | `bool` | `True` |  |
| `teams_config` | `Optional[Dict[str, Any]]` | `None` |  |
| `teams_card` | `Optional[Union[TeamsCard, Dict[str, Any]]]` | `None` |  |
| `provider_kwargs` | `Optional[Dict[str, Any]]` | `None` |  |

## Class `NotificationMixin`

Mixin to provide notification capabilities to agents.

This mixin integrates async-notify library to send messages
through various channels (email, slack, telegram, teams) with
smart file handling.

### Method `NotificationMixin.build_teams_card`

Build a ``TeamsCard`` from simple parameters.

This is a convenience factory so callers don't need to import
``TeamsCard``/``CardAction``/``TeamsSection`` directly.

`build_teams_card(title: str, text: str = '', *, summary: Optional[str] = None, sections: Optional[List[Dict[str, Any]]] = None, actions: Optional[List[Dict[str, Any]]] = None, files: Optional[List[Path]] = None, media: Optional[List[Dict[str, Any]]] = None, version: str = '1.5') -> TeamsCard`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  | Card title (rendered as a heading). |
| `text` | `str` | `''` | Card body text. |
| `summary` | `Optional[str]` | `None` | Optional summary line (shown in notifications/toasts). |
| `sections` | `Optional[List[Dict[str, Any]]]` | `None` | Optional list of section dicts with keys matching ``TeamsSection`` fields (``activityTitle``, ``text``, ``facts``, etc.). |
| `actions` | `Optional[List[Dict[str, Any]]]` | `None` | Optional list of action dicts with keys matching ``CardAction`` fields (``type``, ``title``, ``url``, ``data``). |
| `files` | `Optional[List[Path]]` | `None` | Optional file paths to append as "View <name>" OpenUrl actions (useful when Graph-upload share links are available). |
| `media` | `Optional[List[Dict[str, Any]]]` | `None` | Optional players to embed, each ``{url, mimeType?, poster?}``. Teams renders the ``Media`` element for video only, and only from OneDrive, SharePoint, YouTube, Dailymotion or Vimeo — an audio source draws a black frame, so pass an MP4. |
| `version` | `str` | `'1.5'` | Adaptive Card schema version (default ``"1.5"``). |

Returns: `TeamsCard` — A fully populated ``TeamsCard`` ready for meth:`send_teams_card` or :meth:`send_notification`.

### Method `NotificationMixin.notification_succeeded`

Report whether a notification result describes a successful send.

``send_notification`` (and therefore every ``send_*`` convenience
method) reports provider failures as ``{"status": "error", ...}``
instead of raising, so a bare ``await`` *always* looks like it
worked. Callers that need a real success/failure signal must inspect
the returned status — this helper is that inspection, so no caller
has to re-derive the convention. It is the public counterpart to
:meth:`_notification_error`, which builds the failure payload.

`notification_succeeded(result: Optional[Dict[str, Any]]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `result` | `Optional[Dict[str, Any]]` |  | The dict returned by any ``send_*`` method. ``None`` is accepted and treated as a failure. |

Returns: `bool` — ``True`` only when the provider reported success.

### Method `NotificationMixin.send_notification`

Send notification to users through various channels.

`send_notification(message: Union[str, Any], recipients: Union[List[Actor], Actor, Channel, Chat, str, List[str]], provider: Union[str, NotificationProvider] = NotificationProvider.EMAIL, subject: Optional[str] = None, report: Optional[Any] = None, template: Optional[str] = None, with_attachments: bool = True, provider_options: Optional[Dict[str, Any]] = None, **kwargs) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Union[str, Any]` |  | Message text to send or AgentResponse/AIMessage object |
| `recipients` | `Union[List[Actor], Actor, Channel, Chat, str, List[str]]` |  | Recipients (can be Actor objects, email strings, etc.) |
| `provider` | `Union[str, NotificationProvider]` | `NotificationProvider.EMAIL` | Notification provider (email, slack, telegram, teams) |
| `subject` | `Optional[str]` | `None` | Subject line (mainly for email) |
| `report` | `Optional[Any]` | `None` | Optional AgentResponse or AIMessage containing output/files |
| `template` | `Optional[str]` | `None` | Email template name |
| `with_attachments` | `bool` | `True` | Whether to include file attachments |
| `provider_options` | `Optional[Dict[str, Any]]` | `None` | Connection-level keyword arguments forwarded to the provider's constructor (NOT the per-message ``send`` call). For Telegram this carries ``{"bot_token": "..."}`` so the notification is delivered through a specific bot rather than the global ``TELEGRAM_BOT_TOKEN`` env default — essential when several agents each run their own Telegram bot. |
| `**kwargs` |  | `{}` | Additional provider-specific arguments |

Returns: `Dict[str, Any]` — Dict with notification status and results

### Method `NotificationMixin.send_email`

Send an email notification.

Example::

    await agent.send_email(
        message="Daily report ready",
        recipients="user@example.com",
        subject="Daily Report",
    )

`send_email(message: Union[str, Any] = None, recipients: Union[List[Actor], Actor, List[str], str] = None, subject: Optional[str] = None, report: Optional[Any] = None, template: Optional[str] = None, *, with_attachments: bool = True, provider_options: Optional[Dict[str, Any]] = None, **kwargs: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Union[str, Any]` | `None` | Body text, or an ``AgentResponse``/``AIMessage`` to render. |
| `recipients` | `Union[List[Actor], Actor, List[str], str]` | `None` | One or more ``Actor`` objects or email addresses. |
| `subject` | `Optional[str]` | `None` | Subject line. |
| `report` | `Optional[Any]` | `None` | Optional ``AgentResponse``/``AIMessage`` whose attached files are sent as attachments. |
| `template` | `Optional[str]` | `None` | Optional email template name. |
| `with_attachments` | `bool` | `True` | Whether to attach the report's files. |
| `provider_options` | `Optional[Dict[str, Any]]` | `None` | Connection-level kwargs for the provider constructor. |
| `**kwargs` | `Any` | `{}` | Additional provider-specific arguments. |

Returns: `Dict[str, Any]` — Result dict — ``{"status": "success", ...}`` or ``{"status": "error", "error": ..., "provider": "email"}``. This method does not raise.

### Method `NotificationMixin.send_slack_message`

Send a Slack message.

Example::

    await agent.send_slack_message(
        message="New insights available",
        recipients=Channel(channel_id="C123456", channel_name="reports"),
    )

`send_slack_message(message: Union[str, Any] = None, recipients: Union[Channel, str, List[str], None] = None, report: Optional[Any] = None, *, channel: Union[Channel, str, None] = None, with_attachments: bool = True, provider_options: Optional[Dict[str, Any]] = None, **kwargs: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Union[str, Any]` | `None` | Message text, or an ``AgentResponse``/``AIMessage``. |
| `recipients` | `Union[Channel, str, List[str], None]` | `None` | Target ``Channel`` or channel identifier. |
| `report` | `Optional[Any]` | `None` | Optional ``AgentResponse``/``AIMessage`` whose attached files are delivered with the message. |
| `channel` | `Union[Channel, str, None]` | `None` | Legacy alias for ``recipients``. |
| `with_attachments` | `bool` | `True` | Whether to deliver the report's files. |
| `provider_options` | `Optional[Dict[str, Any]]` | `None` | Connection-level kwargs for the provider constructor. |
| `**kwargs` | `Any` | `{}` | Additional provider-specific arguments. |

Returns: `Dict[str, Any]` — Result dict — ``{"status": "success", ...}`` or ``{"status": "error", "error": ..., "provider": "slack"}``. This method does not raise.

### Method `NotificationMixin.send_telegram_message`

Send a Telegram message.

Images in ``report`` are delivered as photos and other files as
documents (see :meth:`_send_telegram`).

Example::

    await agent.send_telegram_message(
        message="Your report is ready",
        recipients="123456789",
        report=response,
    )

`send_telegram_message(message: Union[str, Any] = None, recipients: Union[Chat, str, List[str], None] = None, report: Optional[Any] = None, disable_notification: bool = False, *, chat: Union[Chat, str, None] = None, with_attachments: bool = True, provider_options: Optional[Dict[str, Any]] = None, **kwargs: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Union[str, Any]` | `None` | Message text, or an ``AgentResponse``/``AIMessage``. |
| `recipients` | `Union[Chat, str, List[str], None]` | `None` | Target ``Chat`` or chat_id. |
| `report` | `Optional[Any]` | `None` | Optional ``AgentResponse``/``AIMessage`` whose attached files are delivered with the message. |
| `disable_notification` | `bool` | `False` | Deliver silently. |
| `chat` | `Union[Chat, str, None]` | `None` | Legacy alias for ``recipients``. |
| `with_attachments` | `bool` | `True` | Whether to deliver the report's files. |
| `provider_options` | `Optional[Dict[str, Any]]` | `None` | Connection-level kwargs for the provider constructor — carries ``{"bot_token": "..."}`` to deliver through a specific bot instead of the env default. |
| `**kwargs` | `Any` | `{}` | Additional provider-specific arguments. |

Returns: `Dict[str, Any]` — Result dict — ``{"status": "success", ...}`` or ``{"status": "error", "error": ..., "provider": "telegram"}``. This method does not raise.

### Method `NotificationMixin.send_teams_message`

Send a plain-text message to Microsoft Teams.

This is the text sibling of :meth:`send_teams_card` — both deliver
through the same Teams provider and differ only in payload. A card
passed here is still detected by :meth:`_is_teams_card` and
delivered as a card, so the two are interchangeable at runtime;
prefer :meth:`send_teams_card` when the payload *is* a card, for
the payload validation it adds.

Example::

    await agent.send_teams_message(
        message="Revenue is up 5% this week.",
        recipients=TeamsChannel(team_id="...", channel_id="..."),
    )

`send_teams_message(message: Union[str, Any] = None, recipients: Union[Actor, TeamsChannel, TeamsWebhook, str, None] = None, report: Optional[Any] = None, *, recipient: Union[Actor, TeamsChannel, TeamsWebhook, str, None] = None, with_attachments: bool = True, provider_options: Optional[Dict[str, Any]] = None, **kwargs: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Union[str, Any]` | `None` | Message text, or an ``AgentResponse``/``AIMessage``. |
| `recipients` | `Union[Actor, TeamsChannel, TeamsWebhook, str, None]` | `None` | Teams recipient (``Actor``, ``TeamsChannel``, or ``TeamsWebhook``). |
| `report` | `Optional[Any]` | `None` | Optional ``AgentResponse``/``AIMessage`` whose attached files are delivered with the message. |
| `recipient` | `Union[Actor, TeamsChannel, TeamsWebhook, str, None]` | `None` | Legacy alias for ``recipients``. |
| `with_attachments` | `bool` | `True` | Whether to deliver the report's files. |
| `provider_options` | `Optional[Dict[str, Any]]` | `None` | Connection-level kwargs for the provider constructor. |
| `**kwargs` | `Any` | `{}` | Additional provider-specific arguments. |

Returns: `Dict[str, Any]` — Result dict — ``{"status": "success", ...}`` or ``{"status": "error", "error": ..., "provider": "teams"}``. This method does not raise.

### Method `NotificationMixin.send_teams_card`

Send an Adaptive Card to Microsoft Teams.

The Adaptive Card sibling of :meth:`send_teams_message` — same
provider, same delivery path, card payload instead of text. The
card is passed directly to the async-notify Teams provider, which
renders it via ``TeamsCard.to_adaptative()`` (for ``TeamsCard``
objects) or forwards the dict/JSON verbatim (for raw Adaptive Card
payloads).

Example::

    from notify.models import TeamsCard, TeamsChannel

    card = agent.build_teams_card(
        title="Daily Revenue Report",
        text="Revenue is up 5% this week.",
        sections=[
            {"activityTitle": "Summary", "text": "$1.2M total"},
        ],
        actions=[
            {"type": "Action.OpenUrl", "title": "Dashboard",
             "url": "https://dashboard.example.com"},
        ],
    )
    await agent.send_teams_card(
        card,
        recipients=TeamsChannel(team_id="...", channel_id="..."),
    )

`send_teams_card(message: Union[TeamsCard, Dict[str, Any], str, None] = None, recipients: Union[Actor, TeamsChannel, TeamsWebhook, str, None] = None, report: Optional[Any] = None, *, card: Union[TeamsCard, Dict[str, Any], str, None] = None, recipient: Union[Actor, TeamsChannel, TeamsWebhook, str, None] = None, with_attachments: bool = True, provider_options: Optional[Dict[str, Any]] = None, **kwargs: Any) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `Union[TeamsCard, Dict[str, Any], str, None]` | `None` | A ``TeamsCard`` instance, a dict with Adaptive Card schema, or a JSON string representing an Adaptive Card. |
| `recipients` | `Union[Actor, TeamsChannel, TeamsWebhook, str, None]` | `None` | Teams recipient (``Actor``, ``TeamsChannel``, or ``TeamsWebhook``). |
| `report` | `Optional[Any]` | `None` | Optional ``AgentResponse``/``AIMessage`` whose attached files are injected as ``Action.OpenUrl`` actions on the card (via Graph-upload share links when available). |
| `card` | `Union[TeamsCard, Dict[str, Any], str, None]` | `None` | Legacy alias for ``message``. |
| `recipient` | `Union[Actor, TeamsChannel, TeamsWebhook, str, None]` | `None` | Legacy alias for ``recipients``. |
| `with_attachments` | `bool` | `True` | Whether to inject the report's files. |
| `provider_options` | `Optional[Dict[str, Any]]` | `None` | Connection-level kwargs for the provider constructor. |
| `**kwargs` | `Any` | `{}` | Additional provider-specific arguments. |

Returns: `Dict[str, Any]` — Result dict — ``{"status": "success", ...}`` or ``{"status": "error", "error": ..., "provider": "teams"}``. This method does not raise.

## Class `NotificationProvider`

Supported notification providers.
