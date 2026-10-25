# Troubleshooting

The messages below come from current code paths. They are diagnostic categories, not universal root-cause guarantees. Instructions use English UI labels. Share sanitized reports only, never passwords, keys or real inventories.

```mermaid
flowchart TD
    A[Operation failed] --> B{Stage?}
    B --> C[SSH endpoint, trust or authentication]
    B --> D[Docker executable or permissions]
    B --> E[Restic paths, password or repository]
    B --> F[Transfer identity, framing or backend]
    C --> G[Correct configuration and retest without weakening trust]
    D --> G
    E --> G
    F --> G
```

## SSH and Docker

| Actual message/category | Check |
|---|---|
| `SSH: connection or handshake failed/timed out (check address, port and server algorithms)` | Real hostname, configured SSH port, network and compatible SSH server. OpenSSH config aliases are not imported. |
| `HOST KEY CHANGED — connection blocked` | Independently verify the replacement fingerprint. Do not disable host checking. |
| `Authentication: Failed` | Account password vs key passphrase, selected private key and authorized public key. Interactive MFA is not exposed. |
| `Private key is missing or inaccessible` | Existing readable local key path, not a moved file or `.pub` file. |
| `PPK integration: export an encrypted OpenSSH key manually...` | PuTTYgen encrypted OpenSSH export, then choose **OpenSSH private key**. Direct PPK parsing is disabled. |
| `Unsupported legacy PEM encryption` | Supported key/encryption format; unsupported ciphers are not converted automatically. |
| `sudo requires a password; passwordless sudo -n is not configured for this command` | Existing remote noninteractive authorization. The app will not send the SSH password to sudo. |
| `permission denied for the Docker daemon socket` | SSH account's Docker policy or intentionally configured passwordless Docker sudo. |
| `Docker or sudo executable not found at this path` | Docker/Container Manager installation and executable paths. |

**Save server** unlocks only after **Test connection** succeeds for the current form. Editing a field invalidates an earlier success. Use **Copy report** when offered for errors.

## Restic and filesystem permissions

| Actual message | Safe response |
|---|---|
| `Restic executable missing. Install Restic on the NAS or specify its absolute path` | Install a compatible server-CPU Linux binary; set **Restic executable**. |
| `Password file must be a non-symlink regular file, owned by the SSH user or root, with mode 600 or 400` | Correct ownership, regular-file type, exact mode and readability for direct execution. |
| `Restic: incorrect repository password` | Use the original matching password. A new value cannot decrypt old data. |
| `Remote path unavailable or access denied. DSM administrator/Docker sudo access does not automatically grant file permissions` | DSM share ACLs, Unix permissions, existing parents and actual SSH account access. |
| `Unsafe or unreadable source, or overlap with repository/password file` | Readable non-root sources, separate from password/repository paths. |
| `Unsafe restore directory: choose a separate existing folder outside sources and repository` | Existing writable base outside protected trees; restore creates a fresh child. |
| `Restic: repository missing; initialize it first` | Confirm the destination, then initialize only if genuinely new. |
| `Repository already contains files; do not initialize it again` | Keep existing data and use the matching password, not deletion/reinitialization. |
| `Restic: repository locked by another operation` | Inspect active writers/interruption state. The app does not unlock automatically. |
| `Restic: incomplete backup; some files were not readable. Snapshot is not a complete backup` | Resolve unreadable files and rerun; do not claim success. |
| `Required NAS utilities unavailable: sh, stat, readlink and id are required` | Compatible host utilities/execution environment. |

An empty password file is unusable. [Server setup](https://github.com/matrixn/ContainerSafe/wiki/Server-Setup) shows nonsecret checks. Avoid blanket root access or recursive share chmod/chown as a diagnostic shortcut.

## Plan, agent and restore errors

- `PostgreSQL export failed...`, `MariaDB export failed...`, `MySQL export failed...`, `Redis/Valkey export failed...`, `MongoDB export failed...` or `SQLite export failed...`: check the named in-container client, local default port, credentials, privileges and topology; raw stderr is withheld to avoid secret disclosure. See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups).
- `Database export directory already exists...`: another attempt may be running or private partial dumps remain. Confirm inactivity and inspect the exact job directory; never reuse stale exports.
- `Database staging is unsafe or inaccessible...`: use an existing SSH-owned restore folder outside ordinary sources/repository, with no group/other write permission.
- `Database staging cleanup failed...`: a snapshot can have completed while private plaintext cleanup failed. Inspect snapshot status and the exact staging directory separately.
- `Inventory changed. Refresh and review your selections.`: review refreshed source paths/policies.
- `Agent unavailable: install the Linux agent and check executable/configuration permissions`: applies to **ContainerSafe Linux agent (advanced)**. Direct mode needs Restic, not an agent.
- `Agent configuration differs from this plan...`: export/review/install the matching configuration.
- `Agent job is not authorized for this PC repository...`: install a job with the correct stable PC repository UUID.
- `List snapshots and select one first.`: choose an exact snapshot before server/PC-repository restore or export.
- `Local repository password file is unavailable`: configure the independent local file. NAS secrets are not fetched automatically.

## Transfer categories

| Message | Interpretation |
|---|---|
| `Transfer: BackendUnavailable` | Official rest-server executable/path, startup compatibility or local execution failure; it is different from Restic.exe. |
| `Transfer: ForwardingDenied` | Forwarding denied, unsafe binding, or `/proc/net/tcp{,6}` verification unavailable. |
| `Transfer: SftpUnavailable` | Host SFTP unavailable; choose streaming explicitly only if appropriate. |
| `Transfer: SourceChanged` | Artifact/server/destination identity or metadata changed; do not force resume by editing receipts. |
| `Transfer: Collision` | Existing final file or competing operation/context; files are not overwritten. |
| `Transfer: DigestMismatch` | Bytes differ from trusted SHA-256; not a verified artifact. |
| `Transfer: InvalidReceipt` / `Transfer: PathViolation` | Receipt, format, path or archive validation failed. |
| `Transfer: Incomplete` / `Transfer: RemoteFailed` | Truncation, missing completion framing or failed producer. |
| `Transfer: Io` / `Transfer: Timeout` | Local storage/permissions/I/O or timeout; check free space/connectivity. |
| `Transfer: Cancelled` | Explicit cancellation; resume only unchanged SFTP through **Resume SFTP**. |

Streaming restarts from zero. Reverse backup recovery means inspecting snapshots/repository locks, not artifact-offset resume. A timeout can leave a remote process active; exports and partial files are not automatically removed.

## Other behavior

Only enabled selections appear in **Backup plans**. **No backup** and **Exclude** alone do not create an active plan. Reconnect requires **Settings → Reconnect to last server**. Settings-load errors preserve the original file; repair carefully from a secure backup. General interface text is not all selectable; use the dedicated clipboard/report controls and error output.

See [FAQ](https://github.com/matrixn/ContainerSafe/wiki/FAQ), [Security](https://github.com/matrixn/ContainerSafe/wiki/Security) and [Recovery](https://github.com/matrixn/ContainerSafe/wiki/Recovery).

---

**Source basis (reviewed snapshot):** [src/servers/connection.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/servers/connection.rs), [src/servers/model.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/servers/model.rs), [src/servers/private_key.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/servers/private_key.rs), [src/backup.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/backup.rs), [src/transfer/model.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/transfer/model.rs), [native/src/backup_ui.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/backup_ui.rs).
