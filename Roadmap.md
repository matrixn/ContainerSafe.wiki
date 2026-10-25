# Roadmap and feature status

Status reflects source version **0.34.0**, not a delivery promise. **Implemented** means executable code/UI exists. **Experimental** means present with limited isolated validation. **Planned** means absent or explicitly blocked; a model field or label alone is not a working feature.

## Implemented in the preview

- [x] UUID-based server profiles, default star, row actions and host/port copying.
- [x] Host pinning before password/private-key authentication, optional OS secret storage.
- [x] Compatible modern SSH keys without OpenSSL; explicit manual PPK export workflow.
- [x] Docker inventory, Compose/standalone tree and persistent-source classification.
- [x] Explicit selection validation and policy-blocked recognized database paths.
- [x] Manual file backup via direct SSH or optional configured Linux agent.
- [x] Server-folder, NAS-initiated SFTP, HTTPS S3 and PC reverse-tunnel destinations.
- [x] Immutable encrypted snapshot export, SFTP pull/resume and binary SSH streaming.
- [x] Authenticated loopback PC repository with source identity binding and checks.
- [x] Full data checks, isolated file restores and supported Restic snapshot copy.
- [x] English/Romanian, autosaved preferences, opt-in reconnect and ten loading animations.
- [x] Artifact receipts/history, progress/cancel for supported transport paths.
- [x] Tag-triggered Windows/Linux installer workflow; no ordinary branch-push trigger.

## Experimental / limited validation

- [ ] Broader live DSM share/ACL, CPU and utility compatibility testing.
- [ ] Live Linux desktop workflows beyond packaging/startup checks.
- [ ] Wider SFTP/S3 provider and credential-environment interoperability.
- [ ] Multi-gigabyte, disk-full, backend-crash and forced SSH-disconnect recovery coverage.
- [ ] End-to-end automation of every desktop operation.
- [ ] General offline repository-open/import UI; current local workers still need plan context.

## Planned, not implemented

- [ ] Working PostgreSQL/MySQL/MariaDB logical dump execution adapters.
- [ ] Verified Redis/Valkey persistence backup adapter.
- [ ] Application-consistent coordination and database recovery validation.
- [ ] Automatic Compose YAML/overrides/environment/dependency capture and recovery.
- [ ] Scheduling, retention, pruning and monitored unattended execution.
- [ ] Multi-item persistent transfer queue, pause and automatic crash recovery.
- [ ] Complete application/container recreation with isolated recovery drills.
- [ ] macOS packaging and full platform validation.

```mermaid
flowchart LR
    A[Discovery and explicit file decisions] --> B[Manual encrypted file backup]
    B --> C[Verified transfers and file restore]
    C --> D[Future database consistency adapters]
    D --> E[Future scheduling and full application recovery]
```

The final two stages are proposed direction, not available controls or promised dates. No automatic unlock/delete/repair is implied by this roadmap. See [Testing](https://github.com/matrixn/ContainerSafe/wiki/Testing-and-Validation), [Architecture](https://github.com/matrixn/ContainerSafe/wiki/Architecture) and [FAQ](https://github.com/matrixn/ContainerSafe/wiki/FAQ).

---

**Source basis (reviewed snapshot):** [src/plan.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/plan.rs), [src/preflight.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/preflight.rs), [native/src/backup_ui.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/native/src/backup_ui.rs), [src/transfer/model.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/transfer/model.rs).
