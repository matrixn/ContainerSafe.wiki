# PC transfers

All three architectures have executable implementations and dedicated isolated integration tests in v0.34. Their storage/retry semantics differ, with no silent fallback. The desktop remains a preview and executes one operation at a time.

## Compare the methods

| Method | Transferred material | PC SSH server? | Resume | Prerequisite |
|---|---|---|---|---|
| **SFTP pull (resume supported)** | Finalized encrypted artifact | No | Explicit, unchanged identity/destination | Host SFTP subsystem |
| **SSH binary streaming** | Same finalized encrypted artifact | No | No; retry from zero | Host shell/export tools |
| **This PC via SSH tunnel** | Live Restic requests/data into PC repository | No | No artifact-offset resume | Reverse forwarding and local official rest-server |

**This computer (SFTP)** is the older destination where the NAS initiates SFTP to the PC. It is not SFTP pull. See [Backup destinations](https://github.com/matrixn/ContainerSafe/wiki/Backup-Destinations).

```mermaid
flowchart LR
    NAS[NAS or Linux host] -->|Encrypted artifact over SFTP pull| P1[PC file]
    NAS -->|Framed binary artifact over SSH| P2[PC file]
    NAS -->|Restic through reverse SSH forwarding| P3[PC loopback rest-server]
    P3 --> R[Encrypted PC repository]
```

*Arrows show data flow; the PC establishes the verified SSH connection in all three methods.*

## Pull or stream an existing snapshot

1. Create a snapshot in a server/remote repository using [Backup and restore](https://github.com/matrixn/ContainerSafe/wiki/Backup-and-Restore).
2. Click **List snapshots**, select an exact snapshot with paths matching the current approved sources.
3. Click **Create encrypted export**. The app uses supported `restic copy` into a new isolated encrypted repository, checks all data and publishes `<artifact UUID>.csbackup.tar` on the host.
4. Under **Download an encrypted snapshot to this PC**, choose **SFTP pull (resume supported)** or **SSH binary streaming**.
5. Use **Choose PC folder** for an existing directory, then **Download**.
6. Wait for verified completion, then exercise **Verify on PC** and **Test restore on PC**.

![Download and local verification controls with synthetic data](https://raw.githubusercontent.com/wiki/matrixn/ContainerSafe/images/transfer-controls.jpg)

Exports are under `<server restore root>/containersafe-encrypted-exports/`. Additional host space is needed for both the isolated repository and archive. The tar contains encrypted Restic material, not restored plaintext, and excludes the password. Exports are not automatically deleted. Archiving an arbitrary live repository is not the implemented workflow.

### Integrity, cancellation and retry

- Trusted metadata binds server UUID, host pin, endpoint, artifact/snapshot IDs, path, size, mtime and SHA-256.
- Exclusive partial files, persisted receipts and bounded buffers precede final no-clobber publication. Length/digest and actual disk readback must verify.
- **Cancel transfer** retains unfinished partial data; cancellation/failure is not completion.
- SFTP resumes only the same approved artifact/method/canonical destination through **Resume SFTP**. Existing partial bytes are rehashed; changed identity/metadata is rejected.
- Streaming retries with **Download** from zero. Old partials are not automatically deleted.
- SFTP request/read and streaming idle timeouts are about 30 seconds, with a six-hour overall transfer limit. Server Restic actions have separate limits.

Binary streaming uses `CSAFE-STREAM/1`, exact length and an identity/digest-bound `CSAFE-END/1` trailer, plus successful producer exit. Missing completion never becomes success.

## Direct PC repository through reverse SSH

1. Choose **This PC via SSH tunnel** under **Destination for this plan**.
2. Select a base with **Choose PC folder** and the official PC helper with **Choose rest-server executable**.
3. Configure the server's Restic/password/restore paths. In agent mode export/install the PC-authorized job first.
4. **Save plan**, accept file-level limits, **Initialize repository** once, then **Back up now**.
5. **List snapshots**, check and test isolated recovery.

![Direct PC destination with synthetic data](https://raw.githubusercontent.com/wiki/matrixn/ContainerSafe/images/reverse-tunnel.jpg)

The helper is operation-scoped, loopback-only, authenticated by a random session credential, private-repository and append-only. The remote listener must also be loopback-only and verifiable through `/proc/net/tcp{,6}`. The app does not edit sshd or expose public HTTP.

```mermaid
sequenceDiagram
    participant UI as PC desktop
    participant SSH as Verified SSH host
    participant RS as PC loopback rest-server
    participant FS as PC repository
    UI->>RS: Start authenticated helper
    UI->>SSH: Request reverse loopback forwarding
    UI->>SSH: Verify actual listener and start Restic
    SSH->>RS: Repository requests through SSH
    RS->>FS: Append encrypted data
    SSH->>RS: Full data check
    UI->>UI: Report result and tear down session
```

Keep the PC awake/connected. Progress reports network bytes/rate/elapsed time; unknown totals do not get a fabricated ETA. Cancellation includes bounded cleanup grace but cannot prove every remote descendant exited. Inspect snapshots/locks before retrying; automatic unlock is not provided.

## Timeout boundaries

| Operation | Current code limit |
|---|---|
| Profile SSH/Docker network operations | Profile setting, 1–120 seconds |
| Direct server Restic action | 3600 seconds |
| Export copy/check/archive command | 21600 seconds |
| SFTP/stream artifact transfer | 21600 seconds overall; about 30 seconds request/read or idle timeout |
| Local PC Restic check/copy/restore worker | 21600 seconds |
| Agent execution | Configured job runtime, bounded to 86400 seconds; exported setup uses 3600 |

These are independent limits, not a guarantee that every interrupted remote descendant has stopped.

## History and repository copy

**Transfer history** lists artifact attempt receipts for the selected server; it is not a unified resumable queue for reverse operations. Reverse backup outcomes appear in **Activity**. **Open PC folder** opens the chosen download/restore base, not automatically the nested physical repository.

For exports, set **PC folder for repository copy** through **Choose repository folder**, then **Copy into PC repository**. The app extracts only a verified allowlisted Restic layout temporarily, imports exported snapshots using `restic copy`, and checks the destination. Existing snapshots remain. This is not recursive repository merging, two-way sync or deletion/retention mirroring. The UI supplies the same local repository password to the exported source and copy destination.

See [Security](https://github.com/matrixn/ContainerSafe/wiki/Security), [Recovery](https://github.com/matrixn/ContainerSafe/wiki/Recovery) and [Troubleshooting](https://github.com/matrixn/ContainerSafe/wiki/Troubleshooting).

---

**Source basis (reviewed snapshot):** [src/transfer/model.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/transfer/model.rs), [src/transfer/coordinator.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/transfer/coordinator.rs), [src/transfer/artifact.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/transfer/artifact.rs), [src/transfer/sftp_pull.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/transfer/sftp_pull.rs), [src/transfer/ssh_stream.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/transfer/ssh_stream.rs), [src/transfer/reverse_tunnel.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/transfer/reverse_tunnel.rs), [src/transfer/pc_backup.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/transfer/pc_backup.rs).
