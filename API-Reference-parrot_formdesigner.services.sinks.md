# parrot_formdesigner.services.sinks

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/parrot-formdesigner/src/parrot_formdesigner/services/sinks/__init__.py)

Submission sink family — destinations a `FormSchema` may declare.

This package is the single owner of the sink dispatch table: the four
sink backends (`postgres_table.py`, `asyncdb_store.py`, `csv_file.py`,
`gsheet.py`) each create their own module and none registers itself, so
they share no file. `SinkFactory` (`factory.py`) is the single place that
builds and caches sink instances, and enforces coordinate immutability.

Dispatch follows the string-keyed, lazy-import pattern established at
`packages/ai-parrot/src/parrot/stores/__init__.py:6` — an uninstalled
optional extra (`[gsheet]`) never breaks importing the other three sinks.

## Alias `AbstractSubmissionSink`

Re-exported from [`parrot_formdesigner.services.sinks.base.AbstractSubmissionSink`](API-Reference-parrot_formdesigner.services.sinks.base).

## Attribute `SUPPORTED_SINKS`

Type: `dict[str, str]`

## Alias `SinkError`

Re-exported from [`parrot_formdesigner.services.sinks.base.SinkError`](API-Reference-parrot_formdesigner.services.sinks.base).

## Alias `SinkFactory`

Re-exported from [`parrot_formdesigner.services.sinks.factory.SinkFactory`](API-Reference-parrot_formdesigner.services.sinks.factory).

## Alias `SinkNotCapableError`

Re-exported from [`parrot_formdesigner.services.sinks.base.SinkNotCapableError`](API-Reference-parrot_formdesigner.services.sinks.base).

## Alias `SinkTargetMismatchError`

Re-exported from [`parrot_formdesigner.services.sinks.base.SinkTargetMismatchError`](API-Reference-parrot_formdesigner.services.sinks.base).

## Alias `SinkUnavailableError`

Re-exported from [`parrot_formdesigner.services.sinks.base.SinkUnavailableError`](API-Reference-parrot_formdesigner.services.sinks.base).
