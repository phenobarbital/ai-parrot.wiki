# parrot.migrations.startup

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/migrations/startup.py)

Bounded informational schema diagnostics; never apply migrations.

## Alias `DoctorCheck`

Re-exported from [`parrot.self_.doctor.DoctorCheck`](API-Reference-parrot.self_.doctor).

## Alias `MigrationReport`

Re-exported from [`parrot.migrations.models.MigrationReport`](API-Reference-parrot.migrations.models).

## Function `migration_doctor_check`

Return a five-second informational check with explicit unconfigured state.

`migration_doctor_check(dsn: str | None) -> DoctorCheck`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str \| None` |  |  |

Returns: `DoctorCheck`

## Function `warn_pending_migrations`

Bound bots-only SELECT probes to two seconds, then warn and allow startup.

`warn_pending_migrations(dsn: str | None, *, logger: logging.Logger) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dsn` | `str \| None` |  |  |
| `logger` | `logging.Logger` |  |  |
