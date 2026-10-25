# Getting started

## Your first verified file backup

```mermaid
flowchart LR
    A[Install and prepare server] --> B[Add, test and save profile]
    B --> C[Include eligible file sources]
    C --> D[Configure and initialize repository]
    D --> E[Back up, check and restore]
```

This walkthrough creates a small **file-only** backup plan, not an application-consistent database backup.

## Before opening the application

- Install ContainerSafe on Windows using [Installation](https://github.com/matrixn/ContainerSafe/wiki/Installation).
- Prepare an SSH-accessible Docker server using [Server setup](https://github.com/matrixn/ContainerSafe/wiki/Server-Setup).
- Know its real hostname, SSH port and username; verify its host-key fingerprint independently.
- For backup execution, install Restic on that server, create a nonempty private password file, and choose a writable repository and a separate restore directory.

Discovery alone does not require Restic, a repository password or a ContainerSafe agent.

## 1. Add and test a server

1. Start **ContainerSafe** from the Start Menu.
2. With no profiles, the Add server form opens. Otherwise open **File → New Server...** or **Servers → New**.
3. In **1   Connection**, enter **Server name**, **Hostname or IP address**, **SSH port**.
4. Continue to **2   Sign-in**, enter **SSH username**, then choose **Account password** or **OpenSSH private key**. A private key stays on the PC.
5. Continue to **3   Docker & test**. Start with **Automatic (recommended)** unless your server needs another access mode.
6. Click **Test connection**. Review and independently verify any **Trust SSH host identity?** prompt before trusting it.
7. Click **Save server** after the test succeeds. An edited form must be tested again.

A successful connection test includes Docker inventory access. It does not test Restic filesystem permissions or create a backup. See [Server connections](https://github.com/matrixn/ContainerSafe/wiki/Server-Connections).

![First connection step using a fictitious hostname](https://raw.githubusercontent.com/wiki/matrixn/ContainerSafe/images/server-connection.jpg)

## 2. Review data

1. Open **Containers** and select a Compose stack or standalone container.
2. Review **All sources**, **Storage** or **Databases**.
3. For a small ordinary persistent file source, change **No backup** to **Include**.
4. Use **Exclude** for deliberately omitted items. **No backup** still means unreviewed, not an explicit exclusion.
5. Read the information icons. Do not try to include raw live database directories.
6. Click **Save selections**. **Validate** checks decisions; it does not authorize execution or prove recoverability.

## 3. Create the first snapshot

1. Open **Backup plans**. Only groups with an enabled selection appear.
2. Click **Backup…** for your file-only plan.
3. Set **Destination for this plan** to **Folder on Docker server** and enter the dedicated repository path.
4. Keep **Restic directly over SSH (recommended)** under **Backup execution**.
5. Enter absolute Linux paths for **Restic executable**, **Password file on server** and **Isolated restore folder**.
6. Check **I accept a file-level backup; application consistency and full recovery are not guaranteed.**
7. Click **Save plan**, then **Initialize repository** once for a new empty repository, and **Back up now**.
8. Click **List snapshots**, **Check all data**, select an exact snapshot and **Test restore**.

**Success means a verified file operation, not a working restored application.** Inspect restored files and run application-specific recovery checks separately. Initialization must not be repeated against an existing repository.

For direct PC storage or downloads, continue with [Backup destinations](https://github.com/matrixn/ContainerSafe/wiki/Backup-Destinations) and [PC transfers](https://github.com/matrixn/ContainerSafe/wiki/PC-Transfers).

---

**Source basis (reviewed snapshot):** [native/ui/dialogs/server-form.slint](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/ui/dialogs/server-form.slint), [native/ui/backup-panel.slint](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/ui/backup-panel.slint), [native/src/backup_ui.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/backup_ui.rs).


## Database export workflow (0.35)

See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups) for native export methods, private staging, credentials, DSM permissions, consistency boundaries and manual import. Restic file verification alone does not prove database/application recovery.
