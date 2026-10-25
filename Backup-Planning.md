# Backup planning

## A selection is not an executed backup

```mermaid
flowchart TD
    A[Discovered item starts as No backup] --> B{Eligible file source?}
    B -->|Yes| C[Choose Include or Exclude]
    B -->|Database| D[Select a supported database export]
    C --> E[Save selections and validate]
    D --> E
    E --> F[Separate executable file-only plan]
```

A discovery report describes candidate data; a selection records deliberate decisions. These are separate from executable repository settings and from transfer receipts.

## Selection meanings

| English label | Persisted decision | Effect |
|---|---|---|
| **No backup** | `pending` | No method chosen; review still required |
| **Include** | `include` | Approve an eligible file source; does not start a backup |
| **Exclude** | `exclude` | Deliberately omit an item |
| **Logical dump** | `logical_dump` | Execute a supported engine export before Restic encrypts it; see Database backups |

Information icons beside selections explain the available choices and blocked database operations. Sources classified by the recognized PostgreSQL/MySQL/MariaDB and Redis/Valkey policies cannot be added through generic file backup. Detection is heuristic; a custom image or embedded database can need consistency handling even when no database warning appears. Unsupported database entries show explanation rather than a working dump action.

**Logical dump** now runs for PostgreSQL, MariaDB/MySQL, Redis/Valkey, MongoDB replica sets and explicitly labelled SQLite. Database-only plans work. Read [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups) for required tools, credential conventions, global read-lock behavior, topology limits and manual import. A dump failure aborts backup; raw live volumes remain prohibited.

## From Containers to Backup plans

1. Select a stack or standalone container in **Containers**.
2. Review each storage/database entry and choose a permitted decision.
3. Click **Save selections**.
4. Use **Validate** to identify pending, missing, duplicated or unsupported decisions.
5. Open **Backup plans**, then **Review** or **Backup…** for the required group.

**Backup plans** includes only groups with at least one enabled file or logical-dump selection. If all enabled selections are removed, the group disappears. A group appearing there is not a claim that its selected strategy is executable.

The validator checks the schema, application/source identities and decisions and requires something selected. A success message explicitly says **Backup execution NOT authorized**. The backup executor separately requires eligible current file sources and the file-backup acknowledgement. Before an actual backup, it rebuilds inventory and checks the approved source paths/policies.

## Planning boundaries

Plan JSON uses schema version 1 and is stored per server UUID. Existing plans do not inherit later default-destination changes retroactively. The UI operates on a selected group; Compose grouping does not provide database coordination, automatic container shutdown, scheduling or a complete application restore plan.

See [Backup destinations](https://github.com/matrixn/ContainerSafe/wiki/Backup-Destinations), [Backup and restore](https://github.com/matrixn/ContainerSafe/wiki/Backup-and-Restore), and [Configuration and storage](https://github.com/matrixn/ContainerSafe/wiki/Configuration-and-Storage).

![Containers workspace with synthetic Compose and database examples](https://raw.githubusercontent.com/wiki/matrixn/ContainerSafe/images/containers.jpg)

*Actual preview UI with synthetic fixture data; no production connection.*

---

**Source basis (reviewed snapshot):** [src/plan.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/plan.rs), [src/selection.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/selection.rs), [native/src/backup_ui.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/backup_ui.rs), [native/src/main.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/main.rs).
