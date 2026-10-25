# Configuration and storage

Application metadata, SSH secrets and encrypted backup data live separately. Filenames below describe schemas, not publishable real configuration.

## Configuration root

The platform configuration directory plus `ContainerSafe` is used, normally `%APPDATA%/ContainerSafe` on Windows. `CONTAINERSAFE_CONFIG_DIR` can override it per process with an **absolute** directory for isolated tests. This does not automatically migrate repositories or OS credential entries.

```text
<configuration root>/
    servers.json
    settings.json
    backup-default.json
    servers/<server UUID>/
        server-identity.json
        backup-plan.json
        backup-selection.json
        backup-execution.json
        backup-activity.json
        transfers/<artifact UUID>.json
        transfers/history/<transfer UUID>.json
```

Files appear after their corresponding operations, not all at first launch.

| File | Responsibility |
|---|---|
| `servers.json` | Profiles, default UUID and host pins |
| `settings.json` | Validated desktop preferences |
| `backup-default.json` | Destination for new plans |
| `server-identity.json` | UUID/host/port/key binding for cached data |
| `backup-plan.json` | Schema-versioned discovered source/risk report |
| `backup-selection.json` | Explicit file/database decisions |
| `backup-execution.json` | Per-group engine, destination, paths, references and latest artifact descriptor |
| `backup-activity.json` | Recent result messages, capped at 50 records |
| Artifact receipt | Current artifact transfer identity/state/destination |
| History receipt | Persisted attempt outcome |

Password settings are file **paths**, not password contents. `secret_reference`, job/repository IDs and server IDs are UUIDs. Paths/fingerprints/endpoints/inventory can still be sensitive.

## Backup material

```mermaid
flowchart TD
    C[Application configuration root] --> M[Plans, bindings and receipts]
    N[Server restore root] --> X[containersafe-encrypted-exports]
    X --> A[Artifact UUID.csbackup.tar]
    P[PC download folder] --> F[Verified artifact or unfinished partial]
    B[PC repository base] --> R[Server UUID / Repository UUID / repository]
```

PC contexts also have `server-binding.json` and `.operation.lock`. Artifact format is `restic-repository-tar-v1`. `.containersafe-<transfer UUID>.part` is unfinished data; the artifact lock uses artifact UUID. Neither is a successful backup merely because it exists. Exports/partials are not automatically deleted.

Old `this_computer` destinations remain NAS-initiated SFTP. New plan fields have migration defaults; a generated PC repository UUID becomes stable when persisted. Do not copy selections across server UUIDs or remove binding metadata to force a mismatch.

## Protect and preserve state

Copy the configuration root only through a private backup process. OS credentials are separate and do not automatically travel with it. Preserve original private keys, independently recorded repository passwords, repositories and bindings. Exported setup contains no password contents but can expose paths/configuration.

Invalid loaded files are preserved and surfaced as errors rather than silently replaced. Preference editing is disabled after load failure. Legacy import requires explicit CLI server confirmation and is not a first-run automatic action. See [CLI reference](https://github.com/matrixn/ContainerSafe/wiki/CLI-Reference), [Settings](https://github.com/matrixn/ContainerSafe/wiki/Settings) and [Recovery](https://github.com/matrixn/ContainerSafe/wiki/Recovery).

---

**Source basis (reviewed snapshot):** [src/servers/storage.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/servers/storage.rs), [native/src/settings.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/settings.rs), [native/src/backup_ui.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/backup_ui.rs), [src/transfer/model.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/transfer/model.rs).


## Database metadata (0.35)

A generated SQLite database entry can contain optional `source_path`, copied from
`containersafe.sqlite.path` for display and execution binding. Older reports without
that field deserialize with an empty value. No database passwords are added to desktop
settings. A plan with a selected dump authorizes the exact temporary source
`<restore_root>/containersafe-db-<job-uuid>` in its exported agent configuration;
re-export after changing selections. See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups).
