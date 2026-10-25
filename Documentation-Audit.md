# Documentation audit

## Current source basis

- Application/Cargo version: **0.35 / 0.35.0**.
- Source commit: `5fe3b036f3064fd2389523f60a70cb3c63167ce2` (all source links are pinned to this snapshot).
- Review date: **2026-10-25**.
- Evidence: Rust core/native modules, POSIX execution scripts, Cargo manifests and
  lockfiles, Slint labels, configuration structures, tests and execution of the isolated
  Docker/Restic database lab. README is updated from implementation, not used as proof.

This update implements and documents native database exports. PostgreSQL,
MariaDB/MySQL, Redis/Valkey, MongoDB replica-set and labelled SQLite strategies
are executable; automatic database import and coordinated application recovery remain
planned. The desktop prepares private plaintext exports before Restic encryption,
including for optional agent and PC destinations. Cleanup and unsupported topology
fail closed rather than silently reusing stale files or copying live volumes.

## Evidence and limits

- Root library tests, native tests, Clippy, native check/build and translation/version
  checks are run for this milestone; exact results appear under Testing and validation.
- The isolated Docker fixture exercises real native export clients and Restic
  encryption/check/restore; database clients verify recovered records. These are Linux
  Docker fixtures, not live Synology DSM, a full GUI click-through or a production recovery drill.
- Existing v0.34 SSH/PC-transfer fixtures remain historical evidence unless explicitly
  listed as rerun. Their original implementation is preserved.
- Existing eight JPEG screenshots are unchanged **v0.34 synthetic/isolated UI captures**.
  They illustrate navigation, not new 0.35 dump execution or current database status labels.
  Current text and the Database backups workflow diagram describe the changed behavior.
- Host identity verification remains enforced. No production NAS connection or secrets
  are used in this database milestone. Examples use loopback/illustrative values.
- The referenced ChatGPT conversation previously exposed user messages and opaque
  assistant content references; missing assistant prose is never implementation evidence.

## Publication scope

The owner explicitly authorized commit and push to the application and Wiki repositories
for this update. No new tag is requested. Earlier no-push limits applied to the initial
Wiki generation and were superseded by explicit publication requests. Existing images
are retained; no unrelated application or Wiki files are modified.

## Validation

Local checks resolve canonical Wiki page links, images and pinned source paths,
verify sidebar coverage and balanced Mermaid/code fences, and inspect changes for
private paths, keys and credentials. Structural checks do not prove browser rendering
of every Mermaid diagram or external HTTP availability. The final local counts are
recorded after validation below.

See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups),
[Testing and validation](https://github.com/matrixn/ContainerSafe/wiki/Testing-and-Validation),
and [Roadmap](https://github.com/matrixn/ContainerSafe/wiki/Roadmap).

Final local validation: **26 Markdown pages**, **140 Wiki links**, **11 image references**, **103 pinned source references** and **25 Mermaid blocks** checked locally, with no missing targets. Existing eight JPEG assets are unchanged.
