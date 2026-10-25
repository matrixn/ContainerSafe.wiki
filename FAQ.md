# Frequently asked questions

## Do I need an agent on the NAS?

Not for **Restic directly over SSH (recommended)**. Install Restic and configure its paths/password/permissions. The Linux agent is a separate advanced executor. See [Linux agent](https://github.com/matrixn/ContainerSafe/wiki/Linux-Agent).

## Why does SSH work but Docker fail?

SSH authentication and Docker daemon authorization are separate. Select the mode matching existing direct or passwordless `sudo -n` access. The app cannot answer sudo prompts or grant permission. See [Server setup](https://github.com/matrixn/ContainerSafe/wiki/Server-Setup).

## Why does Docker work but backup get access denied?

Docker sudo access is not Restic filesystem access. Restic runs with the backup execution account's read/write permissions; DSM ACLs may matter. See [Troubleshooting](https://github.com/matrixn/ContainerSafe/wiki/Troubleshooting).

## Why are some containers absent from Backup plans?

Only groups with an enabled backup selection are shown. **No backup** or **Exclude** alone does not create an active plan. Disabling the last selected operation removes the group from that view.

## Does Logical dump perform a database backup?

Yes, since 0.35: supported **Logical dump** selections prepare native exports before Restic encryption. PostgreSQL, MariaDB/MySQL, Redis/Valkey, MongoDB replica sets and explicitly labelled SQLite are available, with client/credential/topology requirements. Imports are manual; recognized live volumes remain blocked. See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups).

## Are old This computer settings now SFTP Pull?

No. **This computer (SFTP)** still means the NAS initiates SFTP to the PC. **SFTP pull (resume supported)** downloads an export from the NAS. **This PC via SSH tunnel** writes a repository through reverse forwarding. See [PC transfers](https://github.com/matrixn/ContainerSafe/wiki/PC-Transfers).

```mermaid
flowchart TD
    A[Where should data go?] --> B{Keep NAS repository and download a snapshot?}
    B -->|Yes| C[SFTP pull or SSH binary streaming]
    B -->|No, write directly to PC| D[This PC via SSH tunnel]
    A --> E[Existing PC SFTP server workflow]
    E --> F[This computer SFTP destination]
```

## Does my PC need an SSH server?

Only for the older NAS-initiated SFTP destination. Pull, streaming and reverse tunneling do not require one. Reverse tunneling needs the explicit local official rest-server helper.

## Can I resume or pause every method?

No. Explicit resume is SFTP-only for matching unchanged identity/destination. Streaming retries from zero. Reverse repository operations use Restic state/locks, not artifact offsets. Pause and multi-item queues are not implemented.

## What is inside a csbackup.tar?

A finalized isolated encrypted Restic repository, normally holding one exported snapshot. It is not a tar of plaintext application files and does not contain the password. Use Restic and the matching password for recovery.

## Can I reset the repository password by changing the file?

No. An arbitrary new file value cannot decrypt an existing repository. Keep the original matching secret in an independent secure location.

## Can I use my PuTTY key or SSH config alias directly?

Direct PPK import is disabled; export a separate encrypted OpenSSH key manually. The app does not parse OpenSSH aliases/config: enter a resolvable hostname, actual port and key path. See [Server connections](https://github.com/matrixn/ContainerSafe/wiki/Server-Connections).

## Is a successful restore enough for application recovery?

It verifies restored file content, not database consistency, credentials, Compose definitions or container recreation. Application checks and production recovery remain separately reviewed work. See [Recovery](https://github.com/matrixn/ContainerSafe/wiki/Recovery).

## Will a normal commit build installers? Are binaries auto-updated?

Only a matching pushed version tag starts the installer workflow. The repository creates a draft release after platform success. There is no implemented in-app automatic update workflow documented by the source.

## Does uninstall erase backups and credentials?

No. Installed binaries, per-user configuration, OS credentials and chosen repositories are separate. Use a deliberate data-retention/removal process; do not assume uninstall deletes them.

## Is this Wiki a new release or proof of production support?

No. It describes reviewed v0.35 source. The [documentation audit](https://github.com/matrixn/ContainerSafe/wiki/Documentation-Audit) states the evidence and checks; documentation publication follows explicit user authorization; no production backup was used for this database milestone.

---

**Source basis (reviewed snapshot):** [src/main.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/main.rs), [src/servers/model.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/servers/model.rs), [src/backup.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/backup.rs), [native/src/backup_ui.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/backup_ui.rs).
