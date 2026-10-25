# Server setup

## Prepare permissions in the correct place

```mermaid
flowchart TD
    A[Remote SSH account] --> B[Docker inventory permission]
    A --> C[Readable approved file sources]
    A --> D[Private repository password file]
    A --> E[Writable repository and separate restore root]
    B --> F[Test profile]
    C --> G[Configure file-only plan]
    D --> G
    E --> G
```

## Supported connection model

The implemented target is a Linux-style Docker host reachable over SSH: a Linux VPS, a Linux server, or a NAS exposing compatible SSH, Docker and filesystem tools. There are no separate Proxmox, Kubernetes, Windows Server Docker, cloud-provider API or NAS vendor API connectors. Being SSH-compatible alone does not prove backup compatibility.

For discovery, allow the selected account to read Docker inventory. Docker permissions are powerful; use your administrator's least-privilege policy instead of blindly adding sudo rules. ContainerSafe does not change server permissions, stop containers or install services.

## Linux VPS or server

1. Enable SSH for a dedicated authorized account and record its real port/fingerprint.
2. Confirm password or supported public-key authentication works.
3. Confirm the same account can run `docker version` and inspect containers, directly or through configured `sudo -n`.
4. For backups, install a compatible Linux Restic binary and record its absolute path.
5. Choose approved file sources readable by that account. Create a dedicated repository parent and separate existing restore root writable by that account.
6. Create a private nonempty repository password file outside source trees.
7. Add/test the profile and configure a file-only plan in [Getting started](https://github.com/matrixn/ContainerSafe/wiki/Getting-Started).

Illustrative read-only checks in an existing SSH session:

```sh
id
command -v docker
docker version
sudo -n docker version
command -v restic
restic version
```

Use the Docker mode that actually succeeds. To reproduce a noninteractive connection from Windows, use your own endpoint and port; `nas.example` is a placeholder:

```powershell
ssh -T -p 2222 backupuser@nas.example "sudo -n /usr/local/bin/docker version --format '{{.Server.Version}}'"
```

The external SSH client's trust/configuration is independent of ContainerSafe's saved pins.

## Synology DSM

The direct executor was designed for DSM 7.4-style POSIX/BusyBox tooling. This is an implementation target, not universal validation of every DSM model, share ACL or Restic build.

- Enable SSH through the NAS's administrative interface and use its configured port; do not assume 22.
- Docker discovery probes include `docker`, `/usr/bin/docker`, `/usr/local/bin/docker`, `/var/packages/ContainerManager/target/usr/bin/docker` and `/var/packages/Docker/target/usr/bin/docker`, with configured sudo variants.
- A home may be under `/var/services/homes/<account>` rather than `/home/<account>`. Home service must exist to use that location. Alternatively use a dedicated authorized share.
- Check both Unix permissions and DSM share/ACL rules. Membership in the administrators group or successful `sudo -n docker` is not sufficient for Restic filesystem access.
- Use a Restic binary matching the NAS CPU. The Windows executable cannot run on DSM.
- The direct script needs `sh`, `stat`, `readlink` and `id`. Export additionally needs utilities such as `mktemp`, `tar` and `sha256sum`. No ContainerSafe agent, Python or jq is required for direct execution.

## Password file and directories

Use a strong repository password, stored as one nonempty line. Do not put the password in shell arguments, a shared log or a Wiki example. For direct mode the file must be a non-symlink regular file owned by the SSH account or root, with mode **600 or 400**, readable by the execution account.

In your SSH session, create a private configuration directory without replacing an existing password file:

```sh
umask 077
mkdir -p "$HOME/.config/containersafe"
chmod 700 "$HOME/.config/containersafe"
```

Use a trusted editor to create `restic.password` inside it, enter the secret as a single line, save, then apply mode 600. Verify without displaying its contents:

```sh
chmod 600 "$HOME/.config/containersafe/restic.password"
stat -c '%a %u %s' "$HOME/.config/containersafe/restic.password"
test -s "$HOME/.config/containersafe/restic.password"
```

An empty file is not a usable repository password. Do not replace the password of an existing repository with a new value: it must match that repository. Keep an independent secure copy.

## Additional transport requirements

- **SFTP pull:** the Docker host must provide the SFTP subsystem. The PC does not need an SSH server.
- **SSH streaming:** requires the host shell/export utilities; no SFTP subsystem on the PC.
- **Reverse tunnel:** the SSH server must permit remote TCP forwarding, bound to loopback. ContainerSafe also needs read access to `/proc/net/tcp` and, when present, `/proc/net/tcp6` to verify the actual listener. Forced wildcard bindings or unavailable verification are rejected; the app does not edit sshd.
- **NAS-initiated SFTP repository:** configure the NAS account's own SSH key/alias and strict destination `known_hosts`; this is a second SSH trust relationship.

See [Backup destinations](https://github.com/matrixn/ContainerSafe/wiki/Backup-Destinations), [PC transfers](https://github.com/matrixn/ContainerSafe/wiki/PC-Transfers) and [Linux agent](https://github.com/matrixn/ContainerSafe/wiki/Linux-Agent).

---

**Source basis (reviewed snapshot):** [src/direct_backup.sh](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/direct_backup.sh), [src/servers/connection.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/servers/connection.rs), [src/transfer/export_artifact.sh](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/transfer/export_artifact.sh), [src/transfer/reverse_tunnel.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/transfer/reverse_tunnel.rs).


## Database export workflow (0.35)

See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups) for native export methods, private staging, credentials, DSM permissions, consistency boundaries and manual import. Restic file verification alone does not prove database/application recovery.
