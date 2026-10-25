# Architecture

ContainerSafe uses a shared Rust library, a CLI, a native Slint desktop and an optional Linux agent. The repository is not a browser/WebView application. Restic supplies the backup format; official rest-server supplies the temporary PC REST backend.

```mermaid
flowchart TD
    UI[Native Slint desktop] --> SM[Server profiles and pinned russh session]
    CLI[ContainerSafe CLI] --> SM
    SM --> DD[Docker discovery]
    DD --> PL[Plan and explicit selection]
    PL --> EX[Desktop execution orchestration]
    EX --> DB[Native database exports when selected]
    DB --> ST[Exclusive private host staging]
    ST --> DR
    EX --> DR[Direct Restic shell over SSH]
    EX --> AG[Configured Linux stdio agent over SSH]
    DR --> RE[Server Restic]
    AG --> RE
    RE --> DEST[Server folder, SFTP or HTTPS S3 repository]
    RE --> RV[Reverse SSH to authenticated PC rest-server]
    RV --> PCR[Encrypted PC repository]
    DEST --> EXP[Isolated encrypted snapshot export]
    EXP --> DL[SFTP pull or framed SSH stream]
    DL --> ART[Verified PC artifact]
    ART --> LOCAL[Local check, isolated restore or Restic copy]
```

## Runtime responsibilities

| Module | Responsibility |
|---|---|
| `src/lib.rs` | Container/mount parsing, discovery, readiness/image heuristics |
| `src/servers/model.rs` | UUID profiles, authentication/access settings and validation |
| `src/servers/connection.rs` | Host pins before authentication, Docker probes, bounded command transport and forwarding |
| `src/servers/private_key.rs` | Supported key decoding and limited legacy PEM compatibility |
| `src/servers/credentials.rs` | OS credential entries and zeroizing secret wrapper |
| `src/servers/storage.rs` | Profile storage, atomic writes, per-server identity binding and explicit legacy import |
| `src/plan.rs`, `src/selection.rs` | Risk-classified reports, draft decisions and selection validation |
| `src/preflight.rs` | Partial read-only mount/readability checks, not execution authorization |
| `src/restic.rs` | Typed Restic operations, guarded processes, check/restore/copy and secret references |
| `src/direct_backup.rs`, `.sh` | Remote direct execution with Linux path/password/source guards |
| `src/database.rs`, `src/database_dump.sh` | Supported engines, explicit SQLite labels, running-ID/path binding, native export scripts and temporary-stage cleanup |
| `src/backup.rs` | Destination semantics and request-bound desktop/agent transport |
| `src/agent.rs` | Configured Linux jobs, permissions, versioned stdio protocol and PC authorization |
| `native/src/main.rs`, `server_ui.rs` | Inventory views, identity-bound UI state and server management |
| `native/src/backup_ui.rs` | Per-plan configuration, background operations and local/remote backup controls |
| `native/src/settings.rs`, `i18n.rs` | Preference validation/autosave and English/Romanian localization |
| `native/ui/` | Slint layouts, dialogs, widgets, help, loading and splash |

## Transfer core

`model.rs` defines typed IDs, states, receipts and capabilities. `coordinator.rs` owns partial files, locks, digest/readback checks and no-clobber publication. `artifact.rs`/`export_artifact.sh` create finalized encrypted exports. `sftp_pull.rs` and `ssh_stream.rs` transfer them on the verified session. `reverse_tunnel.rs` owns forwarding; `local_backend.rs` manages helper/context/auth; `pc_backup.rs` adapts direct/agent execution; `local_artifact.rs` strictly extracts verified Restic layouts.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Connecting
    Connecting --> Transferring
    Transferring --> VerifyingIntegrity
    VerifyingIntegrity --> Completed
    Connecting --> Failed
    Transferring --> Failed
    Transferring --> Cancelled
    Cancelled --> Connecting: Explicit SFTP resume with matching identity
    Completed --> [*]
```

*Illustrative operational states, not every enum value or transition. `Paused` exists in the model, but pause capability/UI is not implemented.*

## Boundaries that matter

One UI operation executes at a time; workers and timers keep the desktop responsive. Reverse transport internally handles concurrent bounded SSH channels. Discovery reports, selections, execution settings and transfer receipts are distinct records. PC repository bindings prevent accidental cross-server reuse, while Restic retains its own repository locks.

The CLI has discovery/planning/preflight/lab modes, not all desktop backup actions. The agent is invoked per request over stdin/stdout, not a scheduler or public daemon. Read [CLI reference](https://github.com/matrixn/ContainerSafe/wiki/CLI-Reference), [Linux agent](https://github.com/matrixn/ContainerSafe/wiki/Linux-Agent) and [Developer guide](https://github.com/matrixn/ContainerSafe/wiki/Developer-Guide).

---

**Source basis (reviewed snapshot):** [src/lib.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/lib.rs), [src/main.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/main.rs), [src/agent.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/agent.rs), [src/transfer/mod.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/transfer/mod.rs), [native/src/main.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/main.rs).


## Database export workflow (0.35)

See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups) for native export methods, private staging, credentials, DSM permissions, consistency boundaries and manual import. Restic file verification alone does not prove database/application recovery.
