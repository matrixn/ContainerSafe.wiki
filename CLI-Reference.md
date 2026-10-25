# CLI reference

`containersafe` shares server profiles, host pins and per-server data with the desktop. Configure/trust a server in the native app first. A server UUID identifies a profile; it is not a host fingerprint or repository ID.

## Implemented modes

| Mode | Behavior |
|---|---|
| `--version` | Print display version |
| `discover` (also default) | Read Docker inventory and print grouped containers/mounts |
| `audit` | Read inventory and print backup readiness warnings |
| `plan` | Read inventory, generate/write `backup-plan.json` and bind server identity |
| `draft` | Read bound report and print a draft selection JSON to stdout |
| `validate` | Read saved report/selection and validate decisions; no backup authorization |
| `preflight` | Read selection and fresh inventory; partial read-only checks |
| `lab-backup` | Disposable local Restic test; not a production backup command |
| `import-legacy` | Explicit legacy plan/selection import with server confirmation |

There are no general CLI `backup`, `download`, `restore`, scheduling or retention subcommands in `src/main.rs`. Those desktop/core operations must not be documented as CLI features.

## Select a profile

```powershell
containersafe discover --server SERVER_UUID
containersafe audit --server SERVER_UUID
containersafe plan --server SERVER_UUID
containersafe draft --server SERVER_UUID
containersafe validate --server SERVER_UUID
containersafe preflight --server SERVER_UUID
```

Replace `SERVER_UUID` with a saved UUID, not a friendly name. Without `--server`, the saved default is used. The CLI is not an interactive credential/trust manager: it reads a remembered OS credential when configured, otherwise uses an empty session secret. An unencrypted supported key may work without a passphrase; password/encrypted-key use normally requires an available remembered credential. It will not prompt for an unknown fingerprint or sudo password.

`draft` prints JSON; it does not save or approve selections. Prefer the desktop for review/saving. Avoid redirecting over an existing selection accidentally. `plan` writes into the chosen server's data area, so it is not a pure stdout-only mode.

## Preflight is deliberately incomplete

It first requires valid selections, refreshes Docker mounts, and checks selected mounted paths through `docker exec ... sh -c` when the container is running. A stopped container or missing shell produces a review/block condition; it does not prove host files are missing. Size, consistency, Compose/environment, external dependencies, destination space and restore verification remain pending. Its report ends **RESULT: NOT READY FOR BACKUP EXECUTION**; even successful command exit must not be described as backup authorization.

```mermaid
flowchart LR
    A[Saved profile and pinned identity] --> B[plan: discover and save report]
    B --> C[draft: print undecided JSON]
    C --> D[Explicit selection review and save]
    D --> E[validate: decision checks]
    E --> F[preflight: partial read-only checks]
    F --> G[Separate desktop backup configuration]
```

## Local lab

```powershell
containersafe lab-backup --restic C:/Tools/restic.exe
```

The lab uses disposable local data to exercise Restic; see [Testing](https://github.com/matrixn/ContainerSafe/wiki/Testing-and-Validation). It does not back up a connected Docker host.

## Explicit legacy import

```powershell
containersafe import-legacy --server SERVER_UUID --from C:/Migration/LegacyPlan --confirm-server SERVER_UUID
```

This reads `backup-plan.json` and `backup-selection.json` from the specified legacy directory and requires a fresh target server data directory plus explicit matching confirmation. It is not an automatic complete migration of credentials, repositories or all desktop state. Preserve originals and inspect identities before using it.

See [Configuration and storage](https://github.com/matrixn/ContainerSafe/wiki/Configuration-and-Storage), [Server connections](https://github.com/matrixn/ContainerSafe/wiki/Server-Connections) and [Linux agent](https://github.com/matrixn/ContainerSafe/wiki/Linux-Agent).

---

**Source basis (reviewed snapshot):** [src/main.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/main.rs), [src/preflight.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/preflight.rs), [src/restic_lab.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/restic_lab.rs), [src/servers/storage.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/servers/storage.rs).
