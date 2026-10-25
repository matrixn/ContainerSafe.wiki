# Recovery

Recovery needs **surviving encrypted data**, the **matching repository password**, and enough independent configuration to locate/use it. An SSH password is not the Restic repository password.

## Keep independently

- A complete repository or verified artifact outside the source failure domain.
- A secure separate repository-password copy.
- Storage location/provider credentials where needed.
- Profile/plan bindings and transfer receipts if the desktop must recognize its original context.
- Your own Compose files, environment/secrets and application recovery procedures. Automatic collection is not implemented.

Do not publish the application data root, keys, passwords or real inventory in this Wiki.

```mermaid
flowchart TD
    A[Encrypted backup survives] --> B{Matching password available?}
    B -->|No| X[ContainerSafe cannot decrypt it]
    B -->|Yes| C[Inspect snapshots and check repository]
    C --> D[Restore exact snapshot into new directory]
    D --> E[Compare files and validate application dependencies]
    E --> F[Separately reviewed production recovery]
```

## Routine restore drill

Use **List snapshots → Check all data → Test restore**, or **Verify on PC → Test restore on PC** for local data. Keep targets isolated and inspect content. Restic file verification does not establish database/application consistency.

PC repositories normally live at `<PC base>/<server UUID>/<repository UUID>/repository`. Preserve the surrounding binding metadata. Artifact-based desktop recovery also depends on the saved artifact descriptor/receipt.

## Lost server or unavailable desktop context

The local worker does not open SSH, but the current desktop needs a selected plan/server/inventory/selection context. There is no general standalone offline repository-open wizard. If the plan cannot be opened, use independently installed Restic against surviving repository data.

Illustrative PowerShell with your own existing repository and private password file:

```powershell
$restic = 'C:/Tools/restic.exe'
$repository = 'C:/Recovery/ExistingResticRepository'
$passwordFile = 'C:/Private/restic.password'
& $restic --repo $repository --password-file $passwordFile snapshots
& $restic --repo $repository --password-file $passwordFile check --read-data
```

After inspecting results, replace the placeholder with the exact snapshot ID and choose a new target beneath an existing parent:

```powershell
$snapshot = 'REPLACE_WITH_EXACT_SNAPSHOT_ID'
$target = 'C:/Recovery/NewIsolatedRestore'
& $restic --repo $repository --password-file $passwordFile restore --target $target --overwrite never --verify $snapshot
```

These are external Restic commands, not additional ContainerSafe CLI modes. Check exit results before continuing. Never use live container data or an existing target.

An exported `.csbackup.tar` contains a repository under `repository/`, not readable restored application files. Prefer the desktop's receipt-checked extraction when context is available. Manual recovery requires safely inspecting/extracting your trusted artifact into a new isolated directory before using Restic with its password. Do not extract an untrusted archive into a live tree.

## Password loss and interruptions

There is no repository-password recovery feature. A replacement password with a different value cannot decrypt old data. Authorized SSH key replacement does not recover a missing Restic secret. Changed server host keys/bindings need review; do not remove metadata to force acceptance.

After interruption, inspect snapshots and active writers/locks. The app does not automatically unlock, repair or prune. Confirm no writer is active before separately administered lock recovery. Failed restore directories may contain partial files; keep them isolated.

See [Configuration and storage](https://github.com/matrixn/ContainerSafe/wiki/Configuration-and-Storage), [Security](https://github.com/matrixn/ContainerSafe/wiki/Security) and [Troubleshooting](https://github.com/matrixn/ContainerSafe/wiki/Troubleshooting).

---

**Source basis (reviewed snapshot):** [src/restic.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/restic.rs), [src/transfer/local_artifact.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/transfer/local_artifact.rs), [native/src/backup_ui.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/backup_ui.rs).


## Database export workflow (0.35)

See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups) for native export methods, private staging, credentials, DSM permissions, consistency boundaries and manual import. Restic file verification alone does not prove database/application recovery.
