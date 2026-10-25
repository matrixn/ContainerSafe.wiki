# Testing and validation

This page separates **tests present in source**, **prior recorded execution**, and **checks performed for this Wiki**. Test existence is not proof of production coverage.

## Default checks

```powershell
cargo test --locked
cargo test --locked --manifest-path native/Cargo.toml
cargo clippy --locked --all-targets -- -D warnings
cargo clippy --locked --manifest-path native/Cargo.toml --all-targets -- -D warnings
python scripts/update-translations.py --check
```

Root tests cover planning/selection, profiles, trust decisions, key parsing, request binding, agent policy, process limits, Restic guards, transfer coordinator integrity and binary framing. Native tests cover settings/migration, favorites, selection/tree behavior and plan/export isolation.

Tests marked ignored require explicit dependencies or interact with isolated OS tooling; they are not automatically exercised by `cargo test`.

## Real-tool integration tests

| File | What it exercises | Requirements |
|---|---|---|
| `tests/ssh_integration.rs` | Password/modern key authentication, supported PPK workflow, pinned identity, Docker checks and error paths | Python with Paramiko; loopback fixture |
| `tests/restic_integration.rs` | Real encrypted repository, two snapshots, checks, guarded restores/password failures | `CONTAINERSAFE_RESTIC` pointing to real Restic |
| `tests/pc_transfers.rs` | Encrypted export/pull/resume, stream equality/faults, direct/agent PC repositories, interrupted upload/retry and restores | Linux/WSL fixture, Python/Paramiko, Linux agent/Restic, Windows Restic and official rest-server |

```powershell
$env:CONTAINERSAFE_TEST_PYTHON = 'C:/TestTools/venv/Scripts/python.exe'
cargo test --locked --test ssh_integration -- --ignored --nocapture
$env:CONTAINERSAFE_RESTIC = 'C:/Tools/restic.exe'
cargo test --locked --test restic_integration -- --ignored --nocapture
$env:CONTAINERSAFE_REST_SERVER = 'C:/Tools/rest-server.exe'
cargo test --locked --test pc_transfers -- --ignored --nocapture
```

Examples require real tool setup; they do not install prerequisites. The Windows PC fixture launcher currently expects WSL **Ubuntu-22.04**, Python/Paramiko under `$HOME/.cache/containersafe-transfer-fixture/bin/python`, and Linux tools under checkout `target/linux-agent/restic` and `target/linux-agent/containersafe-agent`. On Linux the launcher supports `CONTAINERSAFE_FIXTURE_PYTHON`, but the agent-mode fixture setup and default tool paths remain development-environment-specific; do not claim the suite runs unmodified on every platform.

Fixtures use disposable loopback SSH data, synthetic credentials and host keys. The Windows launcher serializes fixture instances and uses low test ports/startup-only retries against the same pin to avoid WSL relay races. Tests do not target the production NAS. The isolated 16 MiB cancellation case checks failure, repository check and retry without automatic unlock.

## Prior implementation evidence

The v0.34 implementation work recorded passing root/native tests, Clippy and Windows native compilation, plus separate real SSH, Restic and four PC-transfer tests. The transfer tests include both direct/agent two-snapshot PC backups, byte-checked isolated Windows restores, encrypted export SFTP/stream equality, cancellation/resume, corruption/framing failures and supported copy of two exports preserving both snapshots.

Those are recorded isolated results, not a new full test run performed merely to write this Wiki. The documentation task inspects tests/code, captures synthetic UI and validates documentation links/assets; it does not execute a production backup or rerun all integration tests.

```mermaid
flowchart LR
    U[Unit and policy tests] --> I[Disposable real-tool integration]
    I --> V[Synthetic UI inspection]
    V --> P[Platform-specific validation still needed]
    P --> A[Separately authorized application recovery drill]
```

## Coverage boundaries

Real OS disk-full, multi-gigabyte transfers, all forced SSH/backend disconnect recovery, every native desktop action, live Linux desktop coverage and broad NAS/provider compatibility are not exhaustively demonstrated. Linux packaging/Xvfb startup tests are not production-server tests. Database consistency and full application recovery are unimplemented, not just missing test cases.

The release workflow runs its declared checks on tags; it does not install all PC transfer lab prerequisites automatically. Refer to [Documentation audit](https://github.com/matrixn/ContainerSafe/wiki/Documentation-Audit) for this task's actual validation results and [Roadmap](https://github.com/matrixn/ContainerSafe/wiki/Roadmap) for outstanding work.

---

**Source basis (reviewed snapshot):** [tests/ssh_integration.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/tests/ssh_integration.rs), [tests/restic_integration.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/tests/restic_integration.rs), [tests/pc_transfers.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/tests/pc_transfers.rs), [scripts/pc_transfer_fixture.py](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/scripts/pc_transfer_fixture.py), [scripts/smoke_gui.py](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/scripts/smoke_gui.py), [.github/workflows/release.yml](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/.github/workflows/release.yml).


## Database export workflow (0.35)

See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups) for native export methods, private staging, credentials, DSM permissions, consistency boundaries and manual import. Restic file verification alone does not prove database/application recovery.


## Checks run for 0.35

- Root library: **44 passed**, two explicitly ignored fixture/OS-credential tests.
- Native UI/state/export tests: **21 passed**.
- Root/native Clippy with warnings denied; native Windows build; agent check without
  default features; formatting, release metadata and **430-entry** translation validation.
- New opt-in Linux Docker/Restic lab: native PostgreSQL 17, MariaDB 11.4, MySQL 8.4,
  Redis 7, MongoDB 8 and SQLite exports, encrypted snapshot, full read-data check,
  byte-identical isolated file restores, and native-client record/import checks.
- The database fixture checks authenticated client conventions, non-reuse of existing
  stages, missing-client failure, insecure-parent and overlap rejection. MongoDB standalone and Redis Cluster are explicitly rejected in the completed fixture run.
- These tests do not establish production DSM compatibility, GUI click-through,
  cross-service consistency, broad Valkey-version coverage, custom ports or automated
  desktop database import. Existing v0.34 SSH/PC-transfer results above are historical;
  those optional suites were not rerun as part of this database milestone.
