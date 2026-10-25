# Docker discovery

## From inventory to reviewable groups

```mermaid
flowchart LR
    A[Docker ps all container IDs] --> B[Validate IDs and inspect]
    B --> C[Compose labels or standalone group]
    C --> D[Deduplicate persistent mount sources]
    D --> E[Classify file and database risks]
    E --> F[User review, not automatic approval]
```

Discovery uses the selected verified SSH session to run `docker ps -a -q`, validates returned IDs as hexadecimal container identifiers, then requests `docker inspect --type container` for those IDs. Both running and stopped containers are included; discovery does not start stopped containers.

## Containers workspace

The **Container explorer** organizes Compose projects and standalone containers as a tree. Compose project/service labels supply grouping; selecting a stack exposes project-wide storage. **Find a stack or container…** filters the tree. The underlying plan keys remain `compose/<project>` and `standalone/<container>`; a label is not proof that the Compose definition is recoverable.

For each selection, inspect **SOURCE & RECOVERY METHOD** and **BACKUP SELECTION**. **All sources**, **Storage** and **Databases** change the visible source type. Counters summarize discovered containers/groups/storage/databases, not completed backups.

## What is classified

Bind mounts and named-volume host paths are candidate persistent data. Known system mounts such as the Docker socket, time/hostname/resolver files are excluded. The Docker socket is explicitly flagged as privileged and excluded from backup candidates.

Database detection uses image-name patterns: PostgreSQL, MariaDB, MySQL, Redis/Valkey and MongoDB. SQLite is opt-in through `containersafe.database=sqlite` and `containersafe.sqlite.path` labels; it is not guessed from an image name. This is heuristic recognition, not an exhaustive service detector or a connection to a database. Storage sources shared by several members of a group are deduplicated by path, retaining the strongest risk classification.

Regular file storage requires review. Some built-in large-data path patterns get explicit opt-in policy; this is not a general size estimator. Sources classified as database volumes require logical dumps or persistence review rather than generic file copying.

Detection is heuristic. Custom image names, embedded SQLite databases and external state may not be recognized. An unflagged source is not proof that generic live-file copying is safe.

## Boundaries

Discovery does not locate or validate Compose YAML, overrides, `.env`, external databases, application dependencies, credentials or complete recreation instructions. No mount is automatically approved merely because it exists. A container without visible persistent mounts may still have internal or external state.

Use **Refresh** after server changes. The backup worker re-discovers current sources before starting a file backup and rejects changed approved selections. The CLI [preflight](https://github.com/matrixn/ContainerSafe/wiki/CLI-Reference) is a separate partial read-only workflow; it does not prove backup readiness.

Continue with [Backup planning](https://github.com/matrixn/ContainerSafe/wiki/Backup-Planning) or [Troubleshooting](https://github.com/matrixn/ContainerSafe/wiki/Troubleshooting).

![Containers workspace with synthetic Compose and database examples](https://raw.githubusercontent.com/wiki/matrixn/ContainerSafe/images/containers.jpg)

*Actual preview UI with synthetic fixture data; no production connection.*

---

**Source basis (reviewed snapshot):** [src/lib.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/lib.rs), [src/plan.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/plan.rs), [native/src/main.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/main.rs).
