# ContainerSafe documentation

**Discover Docker data. Make explicit backup decisions. Verify recovery.**

ContainerSafe is a Rust application with a native Slint desktop interface and a CLI. It connects to Docker hosts through verified SSH, inventories persistent storage, and runs manual encrypted file backups with Restic. This Wiki documents **Cargo version 0.35.0 / application version 0.35**, reviewed against source commit `5fe3b03`.

> **Preview release:** file backup and transfer code is implemented, with isolated integration tests. Database exports have engine-specific consistency limits; automatic full-application recovery is not implemented. Read [Security](https://github.com/matrixn/ContainerSafe/wiki/Security) and [Roadmap](https://github.com/matrixn/ContainerSafe/wiki/Roadmap) before relying on a plan.

## The workflow at a glance

```mermaid
flowchart LR
    A[Connect and verify SSH] --> B[Discover Docker data]
    B --> C[Review files and database exports]
    C --> D[Create encrypted snapshots]
    D --> E[Transfer, check and test restore]
```

## Start here

| Your goal | Guide |
|---|---|
| Install and connect your first host | [Installation](https://github.com/matrixn/ContainerSafe/wiki/Installation), [Getting started](https://github.com/matrixn/ContainerSafe/wiki/Getting-Started) |
| Configure a NAS or Linux VPS | [Server setup](https://github.com/matrixn/ContainerSafe/wiki/Server-Setup), [Server connections](https://github.com/matrixn/ContainerSafe/wiki/Server-Connections) |
| Understand discovered storage | [Docker discovery](https://github.com/matrixn/ContainerSafe/wiki/Docker-Discovery), [Backup planning](https://github.com/matrixn/ContainerSafe/wiki/Backup-Planning) |
| Choose where encrypted backups live | [Backup destinations](https://github.com/matrixn/ContainerSafe/wiki/Backup-Destinations) |
| Back up PostgreSQL, MariaDB/MySQL, Redis/Valkey, MongoDB or SQLite | [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups) |
| Run a backup and a verified test restore | [Backup and restore](https://github.com/matrixn/ContainerSafe/wiki/Backup-and-Restore) |
| Download snapshots or write directly to your PC | [PC transfers](https://github.com/matrixn/ContainerSafe/wiki/PC-Transfers) |
| Prepare for a lost server or PC | [Recovery](https://github.com/matrixn/ContainerSafe/wiki/Recovery), [Configuration and storage](https://github.com/matrixn/ContainerSafe/wiki/Configuration-and-Storage) |
| Diagnose an error | [Troubleshooting](https://github.com/matrixn/ContainerSafe/wiki/Troubleshooting), [FAQ](https://github.com/matrixn/ContainerSafe/wiki/FAQ) |
| Build, extend or test ContainerSafe | [Architecture](https://github.com/matrixn/ContainerSafe/wiki/Architecture), [Developer guide](https://github.com/matrixn/ContainerSafe/wiki/Developer-Guide), [Testing](https://github.com/matrixn/ContainerSafe/wiki/Testing-and-Validation) |

## What exists today

| Area | Current implementation |
|---|---|
| Connections | Saved UUID-based profiles; password or compatible private keys; pinned host identity; optional OS credential storage |
| Discovery | Running/stopped Docker containers, Compose grouping, bind mounts and named volumes |
| Planning | Explicit file/database-export decisions and protected live-volume policies |
| Backup execution | Restic directly over SSH; optional configured Linux stdio agent |
| Storage | Server folder, NAS-initiated SFTP, HTTPS S3, or direct PC repository through reverse SSH |
| PC downloads | Immutable encrypted export; SFTP pull with explicit resume; framed binary SSH streaming |
| Recovery checks | Full repository check, isolated file restore, supported snapshot copy into a PC repository |
| Desktop | English/Romanian, autosaved preferences, favorites, source help, progress/cancel where supported |

**Not implemented:** automatic database import, coordinated application snapshots, scheduling, retention/pruning, container recreation, automatic Compose/environment recovery, multi-item transfer queues or pause. macOS packaging is deferred. Linux packaging exists; that is not a promise of complete live desktop/NAS coverage.

## How to read this Wiki

Instructions use the actual **English UI labels**; select **English** under **Settings → Language** if needed. All hostnames, account names and paths in examples are illustrative. No real server inventory, credentials or private keys are included.

[Documentation audit](https://github.com/matrixn/ContainerSafe/wiki/Documentation-Audit) explains the evidence, version scope and validation boundaries. [Settings](https://github.com/matrixn/ContainerSafe/wiki/Settings), [CLI reference](https://github.com/matrixn/ContainerSafe/wiki/CLI-Reference) and [Linux agent](https://github.com/matrixn/ContainerSafe/wiki/Linux-Agent) cover advanced workflows.

![Containers workspace with synthetic Compose and database examples](https://raw.githubusercontent.com/wiki/matrixn/ContainerSafe/images/containers.jpg)

*Actual preview UI with synthetic fixture data; no production connection.*

---

**Source basis (reviewed snapshot):** [Cargo.toml](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/Cargo.toml), [src/lib.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/lib.rs), [native/ui/main.slint](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/ui/main.slint).
