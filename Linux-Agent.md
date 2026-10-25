# Optional Linux agent

The agent is an **advanced optional executor**, not required for ordinary direct Restic-over-SSH backups. It is invoked through an authenticated SSH session for one request per process. It is not a public HTTP service, resident scheduler or automatic NAS installer.

## Install through reviewed setup

1. Configure a file-only plan and choose **ContainerSafe Linux agent (advanced)**.
2. Set absolute server paths for **Agent executable**, **Agent config file**, **Restic executable**, **Password file on server** and **Isolated restore folder**.
3. Click **Save plan → Export setup** and select a local directory.
4. Inspect the newly created `agent.json` and `SETUP.md`. PC-tunnel exports also contain `PC_BACKUP.md` and explicit PC authorization.
5. Build/install the agent for the server's Linux CPU/ABI and install compatible Restic separately.
6. Install the reviewed JSON at the configured server path; protect its directory and file. Grant only the needed source reads and repository/restore writes.
7. Create the matching nonempty private password file, initialize once, back up, check all data and test an isolated restore.

No real credential value is embedded in this guide. Use **Export setup** rather than copying another server's job IDs or paths.

```mermaid
sequenceDiagram
    participant D as Desktop
    participant H as Verified SSH host
    participant A as One-request Linux agent
    participant R as Restic
    D->>H: Authenticate and execute configured agent
    D->>A: Versioned JSON request on stdin
    A->>A: Validate job, operation, files and paths
    A->>R: Execute authorized operation
    R-->>A: Typed result or failure
    A-->>D: Request-bound JSON response
```

## Configuration contract

`AgentConfig` contains `restic_executable`, `timeout_seconds` (default 300; allowed 1–86400) and `jobs`. Desktop-exported setups use a configured timeout of 3600 seconds. Each `JobConfig` has an ID, repository path/secret reference, server secret-file path, approved sources, restore root and explicit allowed operations. Missing operation permissions do not imply allow-all.

The agent requires Linux ownership/mode checks. Config must be a regular non-symlink file owned by the account or root, not writable by others. Secret-file checks reject other-user permissions; exported instructions use mode 600. The agent's policy is not identical to the direct shell's exact 600/400 check. Secret contents are bounded and must be valid nonempty password text. Protected configuration/secrets must not lie inside approved backup sources.

PC jobs additionally authorize `pc_repository` by UUID. `pc_only` prevents normal repository operations from treating a descriptive Windows path as a Linux destination. Old jobs omit these optional fields. Use a matching current agent for new PC features; old binaries are not guaranteed to understand them.

## Protocol

The version is **1**. Requests are bounded to **64 KiB** and bind `protocol_version`, `request_id`, `job_id` and a tagged `action`. The desktop verifies response protocol/request identity and exposes typed errors rather than arbitrary remote text.

Implemented action names include `describe`, `init`, `backup`, `backup_selected`, `snapshots`, `check`, `restore` and the explicitly authorized `pc_repository` wrapper. The desktop uses plan-bound selected-source execution. Permissions and configured paths remain authoritative; this is not a general remote shell API.

```sh
containersafe-agent --version
containersafe-agent --capabilities
containersafe-agent --config /home/backupuser/.config/containersafe/agent.json < request.json
```

The final example describes the stdio protocol for developers; do not save transient PC session credentials in a request file. Prefer the desktop's in-memory protected transport for PC operations.

## Limits

Unsupported platforms fail protected-file access. The desktop prepares approved database exports before invoking the agent. Re-export/install the setup after enabling a database selection so the exact temporary source is authorized. Standalone agent invocation is not a database scheduler. Container recreation, scheduling, retention and automatic privilege elevation remain absent. See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups). PC backup success includes full read-data check; interruptions still require snapshot/lock inspection. See [Security](https://github.com/matrixn/ContainerSafe/wiki/Security), [Troubleshooting](https://github.com/matrixn/ContainerSafe/wiki/Troubleshooting) and [Developer guide](https://github.com/matrixn/ContainerSafe/wiki/Developer-Guide).

---

**Source basis (reviewed snapshot):** [src/agent.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/agent.rs), [src/bin/containersafe-agent.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/bin/containersafe-agent.rs), [src/backup.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/backup.rs), [native/src/backup_ui.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/native/src/backup_ui.rs).
