# Backup and restore

## Choose the executor

**Restic directly over SSH (recommended)** runs the server's Restic binary through a reviewed POSIX shell script over verified SSH. It is the desktop default, including older plans without an execution choice. It installs no agent and does not automatically invoke sudo for filesystem access.

**ContainerSafe Linux agent (advanced)** invokes an explicitly installed Linux executable with a protected job configuration. **Agent executable**, **Agent config file** and **Job identifier** appear only here. Export and install the matching job first. See [Linux agent](https://github.com/matrixn/ContainerSafe/wiki/Linux-Agent).

## Configure the plan

1. In **Backup plans**, click **Backup…** for your file-only group.
2. Review the approved paths at the top of **Manual backup**.
3. Choose the [destination](https://github.com/matrixn/ContainerSafe/wiki/Backup-Destinations) and executor.
4. Enter **Restic executable**, **Password file on server** and **Isolated restore folder** as absolute Linux paths, even on a Windows desktop.
5. For PC tunneling, also choose the PC base directory and official rest-server helper.
6. Click **Save plan**. **Export setup** creates a new local setup directory with instructions and nonsecret plan/agent configuration. It does not install anything remotely.
7. Review **I accept a file-level backup; application consistency and full recovery are not guaranteed.** before enabling write/restore actions.

![Manual backup configuration with synthetic data](https://raw.githubusercontent.com/wiki/matrixn/ContainerSafe/images/backup-plan.jpg)

*Preview capture: synthetic data, not a production connection or completed backup.*

## Initialize, back up and check

**Initialize repository** creates a new encrypted repository once. Its server-folder parent must exist and be writable. Nonempty repositories are refused; initialization is not a password/lock repair action.

**Back up now** re-discovers current Docker inventory and compares approved source paths/policies. It refuses raw storage classified by protected database policies and stale selections. Selected supported database exports run first in an exclusive private directory; an empty file selection is allowed when database exports are selected. Detection is heuristic; users must also review custom or embedded databases. Restic uses the execution account's permissions. Database tools run inside the selected running containers through the already verified Docker access method. MySQL/MariaDB holds a global read lock during export; no cross-service consistency is promised. See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups).

A successful result includes the snapshot ID and file/byte/duration summary. Direct PC backups additionally run a full read-data check before success. Other destinations expose a separate **Check all data** operation; do not assume every remote backup already ran it.

```mermaid
flowchart TD
    A[Saved file-only selection] --> B[Refresh inventory and approved paths]
    B --> C{Eligible and unchanged?}
    C -->|No| X[Block and review]
    C -->|Yes| D[Run Restic through chosen executor]
    D --> E{Complete successful result?}
    E -->|No| F[Show failure or incomplete backup]
    E -->|Yes| G[Record snapshot result]
    G --> H[Data check and isolated restore drill]
```

**List snapshots** fetches repository snapshots. **Check all data** runs `check --read-data` and requires an error-free result. **Activity** records recent per-server operation messages; it is not a scheduler or immutable audit service. A snapshot ID does not prove a restored application will work.

## Restore on the server

1. Click **List snapshots** and select an exact snapshot.
2. Use an existing writable **Isolated restore folder** outside sources/repository.
3. Accept the file-level acknowledgement and click **Test restore**.
4. Inspect the returned new `test-<UUID>` directory.

Restic uses `--overwrite never --verify`. Existing targets, unsafe names and overlaps are refused. The app does not replace live application data or recreate containers. Failed restores may leave partial files; those are not verified successes.

## Verify and restore on the PC

For an artifact or PC repository, set **Restic on this PC**, **Password file on this PC** and a separate existing PC restore base. Supply the matching repository password independently: the app never downloads the NAS password file.

**Verify on PC** reads all data. **Test restore on PC** creates `containersafe-test-restore-<UUID>`. For a PC repository, choose an exact snapshot first. An artifact normally contains one exported snapshot; its copied Restic ID can differ from the original ID, and the desktop uses the first snapshot in that isolated repository.

Local worker operations use the saved pinned identity/binding without a new SSH connection. The UI still requires the plan's server/inventory/selection context; there is no general offline repository-open/import screen. See [Recovery](https://github.com/matrixn/ContainerSafe/wiki/Recovery) for server-loss recovery, and [PC transfers](https://github.com/matrixn/ContainerSafe/wiki/PC-Transfers) for downloads.

---

**Source basis (reviewed snapshot):** [src/direct_backup.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/direct_backup.rs), [src/direct_backup.sh](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/direct_backup.sh), [src/restic.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/restic.rs), [native/src/backup_ui.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/backup_ui.rs).
