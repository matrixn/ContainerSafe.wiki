# Developer guide

## Version and toolchain

The root and native manifests declare `0.35.0`; `src/lib.rs` exposes display version `0.35`. `rust-toolchain.toml` pins **Rust 1.99.1** with rustfmt/Clippy. The UI uses Slint **1.18.1**. Keep both lockfiles and the display version consistent; avoid unrelated dependency upgrades.

Windows needs Rust/MSVC, Visual Studio C++ Build Tools and a Windows SDK. SSH uses `russh`/`ring`, not OpenSSL, WinCNG-only libssh2, Perl or a system OpenSSL install. A transitive/build-tool prerequisite in old prose is not evidence that the current SSH backend uses OpenSSL.

## Build on Windows

From a source checkout, use one target directory so root/native executables are easy to locate:

```powershell
$env:CARGO_TARGET_DIR = Join-Path $PWD 'target'
cargo check --locked
cargo check --locked --manifest-path native/Cargo.toml
cargo build --locked
cargo build --locked --manifest-path native/Cargo.toml
cargo run --locked --manifest-path native/Cargo.toml
```

The desktop build is `containersafe-native.exe`; Windows MSI staging renames it to `ContainerSafeDesktop.exe`. Close a running build executable before replacing it on Windows. `cargo clean` is not required for ordinary development.

## Isolated synthetic UI preview

Debug builds support synthetic report previews:

```powershell
cargo run --locked --manifest-path native/Cargo.toml -- --preview-report native/tests/fixtures/ui-report.json
cargo run --locked --manifest-path native/Cargo.toml -- --preview-backup native/tests/fixtures/ui-report.json
```

These use an isolated temporary configuration and no production server. They are for layout inspection, not proof that clicking a backup button executes a real backup in preview mode. Wiki screenshots were captured from this path.

For startup/packaging smoke tests, set an absolute `CONTAINERSAFE_CONFIG_DIR` to a dedicated empty test directory. Do not reuse real profiles or expect APPDATA substitution alone to isolate Windows known-folder lookup.

## Linux and agent

Desktop Linux compilation needs the development libraries listed in `.github/workflows/release.yml`, including graphics/font/input and D-Bus dependencies. Use a real Linux toolchain/environment; a Windows binary is not a Linux agent.

```sh
cargo build --locked --no-default-features --bin containersafe-agent
```

That disables optional server-management/desktop-side SSH dependencies for the remote executor. The agent enforces Linux file ownership/mode checks; build for the target architecture/ABI rather than assuming any Linux binary runs on a NAS.

## Quality checks

```powershell
cargo fmt --check
cargo fmt --manifest-path native/Cargo.toml --check
cargo test --locked
cargo test --locked --manifest-path native/Cargo.toml
cargo clippy --locked --all-targets -- -D warnings
cargo clippy --locked --manifest-path native/Cargo.toml --all-targets -- -D warnings
python scripts/update-translations.py --check
```

Python 3.11+ is needed by the release metadata helper's TOML parsing. Update `native/translations/ro.json` and regenerate the bundled `.po` with `python scripts/update-translations.py` when adding localized text. Optional real-tool integration tests need extra setup; see [Testing](https://github.com/matrixn/ContainerSafe/wiki/Testing-and-Validation).

## Packaging and release behavior

`scripts/release_metadata.py` verifies display/Cargo/lockfile versions. `scripts/bump-version.ps1` advances display versions by **0.01** and both Cargo manifests; refresh both lockfiles afterward and review the changelog. Version bumping itself does not create a tag.

The release workflow starts only on pushed `v*` tags, validates the version, builds Windows/Linux installers and prepares a **draft** release after both platform jobs succeed. Ordinary branch commits/pushes and publishing a prepared release do not start it. macOS is omitted. Do not move an existing published tag.

Windows packaging uses WiX 5.0.2 and `packaging/windows/ContainerSafe.wxs`; Linux packaging uses `scripts/package-linux.sh`. Third-party notices are generated from resolved dependencies. The repository's own license is not selected; do not describe it as MIT merely because dependencies use that license.

```mermaid
flowchart LR
    A[Review source changes] --> B[Format, tests and Clippy]
    B --> C[Validate version and translations]
    C --> D[Review authorized release changes]
    D --> E[Push a new matching version tag]
    E --> F[Windows and Linux builds]
    F --> G[Draft release for review]
```

This Wiki task does not authorize a release or modify application sources. For modules see [Architecture](https://github.com/matrixn/ContainerSafe/wiki/Architecture); for CLI/agent contracts see [CLI reference](https://github.com/matrixn/ContainerSafe/wiki/CLI-Reference) and [Linux agent](https://github.com/matrixn/ContainerSafe/wiki/Linux-Agent).

---

**Source basis (reviewed snapshot):** [rust-toolchain.toml](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/rust-toolchain.toml), [Cargo.toml](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/Cargo.toml), [native/Cargo.toml](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/Cargo.toml), [native/src/main.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/main.rs), [scripts/update-translations.py](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/scripts/update-translations.py), [.github/workflows/release.yml](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/.github/workflows/release.yml).


The new adapter boundary is `src/database.rs` plus the exact POSIX script
`src/database_dump.sh`. `native/src/backup_ui.rs` binds reviewed database engines
and SQLite paths against refreshed inventory, prepares exports, invokes the existing
Restic transport and then explicitly finishes the cleanup guard. `plan.rs` protects
live mounts and adds optional `source_path` metadata for labelled SQLite. No OpenSSL
or new Cargo dependency is introduced.

Run the opt-in Linux Docker/Restic lab separately from default Cargo tests:

```sh
python3 scripts/database_lab.py --restic /absolute/path/to/restic
```

It uses only disposable UUID-named containers, publishes no ports and removes only
its own containers/anonymous volumes. Initial image pulls and SQLite package installation
need network access; no production NAS data is used.
