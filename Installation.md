# Installation

## Install only the tools needed for your workflow

```mermaid
flowchart TD
    A[Windows MSI] --> B[Desktop and CLI]
    B --> C[Discovery: SSH and Docker on server]
    B --> D[Backup: Restic on server]
    D --> E[PC checks: local Restic]
    D --> F[Reverse tunnel: official PC rest-server]
```

## Windows x64

The repository's release workflow builds a Windows x64 MSI. Source availability or a pushed tag does not guarantee that a release build finished or that its draft was published. Obtain an available asset from [GitHub Releases](https://github.com/matrixn/ContainerSafe/releases); the 0.34 naming convention is `ContainerSafe-0.34-windows-x64.msi`.

1. Download the MSI and the release's `SHA256SUMS.txt` when available.
2. Compare the downloaded file's SHA-256 with that published checksum:

   ```powershell
   Get-FileHash -Algorithm SHA256 .\ContainerSafe-0.34-windows-x64.msi
   ```

3. Run the MSI using an account authorized to install software. Packaging is per-machine and requires administrator privileges.
4. Launch **ContainerSafe** from the Start Menu.

The installer places `ContainerSafeDesktop.exe`, `containersafe.exe`, README and third-party notices under Program Files. A Start Menu shortcut launches the desktop. Packaging supports upgrades and blocks downgrades. The repository does not configure code signing; do not assume the MSI or executables are signed.

The package does **not** configure Docker, SSH, sudo, remote keys or repository passwords. Restic and rest-server are **not bundled**. User profiles and credentials are stored separately from the installed binaries; uninstall is not a credential/data erasure procedure. No CLI PATH registration is declared in the MSI; use the installed executable's full path if necessary.

## Separate backup tools

| Tool | Where required | Purpose |
|---|---|---|
| Restic | Docker server | Manual backup, checks, export and server restore |
| Local Restic | Windows PC | **Verify on PC**, **Test restore on PC**, repository copy |
| Official restic/rest-server 0.14.0 | Windows PC | **This PC via SSH tunnel** only |
| ContainerSafe Linux agent | Docker server, optional | Advanced configured execution; not needed for direct mode |

Restic 0.19.1 is the exercised reference version in the repository's backup fixtures; compatibility with every other version is not demonstrated. Choose an executable for the machine's OS and CPU.

From a reviewed source checkout, PowerShell 7 can explicitly download the pinned official Windows x64 helper:

```powershell
.\scripts\get-rest-server.ps1 -Destination C:/Tools/ContainerSafeRestServer
```

Choose a new destination directory. The script verifies a pinned SHA-256, refuses an existing destination, extracts the archive, and neither installs a service nor changes PATH. Select the extracted **rest-server.exe** in the backup form; local Restic is a different executable.

## Linux desktop packages

Packaging supports an amd64 DEB and an x64 tar.gz with a `usr/` hierarchy. The build target is Ubuntu 22.04/glibc 2.35-class x86-64 systems; desktop graphics libraries and an X11/Wayland session are needed. The DEB installs launcher commands `containersafe` and `containersafe-gui`. The tar.gz is not an AppImage and does not install runtime dependencies. Remembered SSH credentials require an available/unlocked Secret Service provider.

macOS has no packaged release workflow in this version. Linux packaging/startup checks are not equivalent to full live Linux desktop transfer validation.

For compiling from source, use [Developer guide](https://github.com/matrixn/ContainerSafe/wiki/Developer-Guide). For the remote machine, use [Server setup](https://github.com/matrixn/ContainerSafe/wiki/Server-Setup).

---

**Source basis (reviewed snapshot):** [packaging/windows/ContainerSafe.wxs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/packaging/windows/ContainerSafe.wxs), [scripts/package-windows.ps1](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/scripts/package-windows.ps1), [scripts/package-linux.sh](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/scripts/package-linux.sh), [scripts/get-rest-server.ps1](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/scripts/get-rest-server.ps1), [.github/workflows/release.yml](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/.github/workflows/release.yml).
