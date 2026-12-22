# parrot_tools.google.places

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-tools/src/parrot_tools/google/places.py)

Google Business Profile Tools.

## Alias `GoogleBaseTool`

Re-exported from [`parrot_tools.google.base.GoogleBaseTool`](API-Reference-parrot_tools.google.base).

## Class `GoogleBusinessTool`

Tool for interacting with Google Business Profile API.

Capabilities:
- List Accounts and Locations
- Read Reviews
- Reply to Reviews
- Sentiment Analysis of Reviews

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

## Class `GoogleBusinessToolArgs`

Arguments schema for Google Business Tool.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  | Command to execute: 'list_accounts', 'list_locations', 'get_reviews', 'reply_review', 'delete_reply' |
| `account_id` | `Optional[str]` | `None` | Account ID (required for list_locations if multiple accounts exist) |
| `location_id` | `Optional[str]` | `None` | Location ID (required for reviews operations) |
| `review_id` | `Optional[str]` | `None` | Review ID (required for reply_review) |
| `reply_text` | `Optional[str]` | `None` | Text content for the reply |
| `language` | `Optional[str]` | `'en'` | Language code for sentiment analysis and responses |
