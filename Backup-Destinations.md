# Backup destinations

## Which machine initiates the storage connection?

```mermaid
flowchart TD
    R[Restic on Docker host] --> A[Folder on Docker server]
    R -->|Host initiates SFTP| B[This computer SFTP or remote SFTP]
    R -->|HTTPS| C[S3 repository]
    R -->|Verified reverse SSH forwarding| D[This PC via SSH tunnel]
    D --> E[Authenticated loopback helper and PC repository]
```

**Execution engine**, **repository destination** and **artifact download method** are different decisions. For example, Restic can back up to a NAS folder, after which the PC pulls an encrypted export through SFTP. That is different from the NAS writing its live repository directly to the PC through a reverse tunnel.

## Destination choices

| UI choice | Serialized kind | Meaning |
|---|---|---|
| **Folder on Docker server** | `server_folder` | Absolute directory on the Linux/NAS host, not on the PC |
| **This computer (SFTP)** | `this_computer` | Restic on the NAS initiates SFTP to an SSH/SFTP server on the PC |
| **Remote SFTP / S3** | `remote` | Restic accesses an SFTP target or HTTPS S3-compatible repository from the server |
| **This PC via SSH tunnel** | `local_pc_repository` | Restic reaches an authenticated PC backend through the verified SSH session |

The old `this_computer` meaning has not been migrated to pull or reverse tunneling. Existing saved destinations retain their meaning.

Illustrative locations:

```text
/var/backups/containersafe/demo
sftp:backup-host:/srv/containersafe/demo
s3:https://storage.example/bucket/demo
C:/Backups/ContainerSafe
```

The last path is a PC base directory only for **This PC via SSH tunnel**. Do not enter a Windows path for **Folder on Docker server**. Use SSH aliases on the NAS for SFTP ports/keys rather than embedding a password or nonstandard port in the SFTP URL. S3 credentials belong in the remote execution account's protected AWS credentials configuration; HTTPS verification is not disabled.

## Default and per-plan settings

Under **File → Settings**, configure **Default backup destination**. Changes save automatically when valid. New plans inherit it; existing plans retain their own destination. In **Backup…**, set **Destination for this plan** and click **Save plan**.

When a new non-PC-tunnel plan inherits a nonempty location, the app appends a server/group/UUID suffix to separate repositories. Review the resulting full location before initialization. PC tunnel plans keep the chosen base directory and use their own UUID hierarchy.

## Physical PC repository layout

```text
<PC base>/<server UUID>/<repository UUID>/
    server-binding.json
    .operation.lock
    repository/
```

The binding includes source identity; a different server/host pin or conflicting directory is rejected. The operation lock is separate from Restic's own repository locks. Do not edit binding files to force a mismatch through.

## Choosing a method

- Want the NAS to retain a repository and download selected snapshots? Use [SFTP pull or SSH streaming](https://github.com/matrixn/ContainerSafe/wiki/PC-Transfers).
- Want backup data written directly to the PC without an inbound PC SSH server? Use **This PC via SSH tunnel**.
- Already administer an SFTP server on the PC? The older **This computer (SFTP)** workflow remains available.

A destination being accepted syntactically does not test credentials, available space or provider compatibility. Same-disk backups do not protect against failure of that disk. See [Security](https://github.com/matrixn/ContainerSafe/wiki/Security) and [Backup and restore](https://github.com/matrixn/ContainerSafe/wiki/Backup-and-Restore).

---

**Source basis (reviewed snapshot):** [src/backup.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/backup.rs), [src/transfer/local_backend.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/transfer/local_backend.rs), [native/src/backup_ui.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/native/src/backup_ui.rs), [native/ui/backup-panel.slint](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/native/ui/backup-panel.slint).
