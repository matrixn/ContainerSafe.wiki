# Security model and limitations

## Separate trust boundaries

```mermaid
flowchart LR
    U[Independent fingerprint verification] --> P[Pinned SSH host identity]
    P --> A[SSH authentication]
    A --> D[Docker inventory permissions]
    A --> F[Separate filesystem permissions]
    F --> E[Encrypted Restic repository]
    F --> T[Optional destination SFTP or HTTPS trust]
```

A trusted host key, authenticated account, Docker access and readable file source are different checks. Successful Docker discovery does not grant Restic access or prove application consistency.

## SSH security

Pins are checked before authentication. New hosts require explicit trust; changed keys block pending reviewed replacement. Native pins are separate from OpenSSH `known_hosts`; NAS-initiated destination SFTP has another trust relationship.

Current Cargo uses `russh` with `ring` and RSA support, without OpenSSL. Passwords and supported modern key formats work. Direct PPK parsing, host certificates and hardware security-key workflows are unsupported. No automatic plaintext key conversion occurs. See [Server connections](https://github.com/matrixn/ContainerSafe/wiki/Server-Connections).

Remembered SSH passwords/passphrases use OS credential storage per server UUID. Profile JSON holds metadata/key paths, not private-key contents or inline passwords. Private-key files remain under their own filesystem permissions. Secret buffers are zeroized where implemented; this does not protect a compromised OS, debugger or administrator.

## Encryption and credential roles

Restic provides encryption and its repository format. The tar wrapper contains encrypted Restic material, not ordinary plaintext file backups. The wrapper and application metadata still reveal information such as filenames, sizes and identities; protect them accordingly.

| Credential | Role | Boundary |
|---|---|---|
| SSH password/passphrase | Authenticate or unlock the host key file | Session memory or optional OS credential entry |
| Restic repository password | Encrypt/decrypt backup data | User-created server file and independently supplied PC file |
| Destination SFTP key / S3 credentials | Reach storage from server | Remote execution account's protected configuration |
| Temporary REST credential | Authenticate PC reverse backend | Session memory and temporary bcrypt hash file |

The app never fetches the NAS password file to populate local settings. Password contents are not plan fields, transfer receipts or URL credentials. Keep a secure independent password copy; losing it can make backup data unrecoverable.

## Implemented controls

- Direct execution validates absolute paths, private regular password files, eligible sources, overlaps and new restore directories. It uses no automatic filesystem sudo.
- The Linux agent authorizes explicit configured operations/job identity and checks protected files and source matching. PC requests require an approved repository UUID.
- Transfers bind source identity/digest, use exclusive partial files and no-clobber publication, then verify actual disk bytes.
- Extraction allowlists Restic paths; traversal, absolute/ADS paths, links, duplicate files and special entries are refused.
- Reverse listeners are authenticated and loopback-only; private append-only repository handling and actual remote binding checks apply.
- Typed errors and bounded outputs avoid exposing arbitrary remote diagnostic text as trusted application output.

Application advisory locks and Restic repository locks are different. There is no automatic unlock/prune/repair. Cancellation cannot guarantee every remote descendant exited.

## Limits

This preview provides native database exports with engine-specific limits, not full application recovery or validation of every NAS ACL/provider. Private plaintext exports exist temporarily before Restic encryption, and interrupted cleanup can leave files requiring inspection. Database plans hide cancellation because dump cancellation is not guaranteed. See [Database backups](https://github.com/matrixn/ContainerSafe/wiki/Database-Backups). Docker permissions can confer powerful host access. A same-disk backup does not protect against disk loss. Independent storage/access controls are needed for ransomware or administrator compromise. The app does not automatically elevate permissions to make a backup succeed.

See [Recovery](https://github.com/matrixn/ContainerSafe/wiki/Recovery) and [Troubleshooting](https://github.com/matrixn/ContainerSafe/wiki/Troubleshooting).

---

**Source basis (reviewed snapshot):** [Cargo.toml](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/Cargo.toml), [src/servers/connection.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/servers/connection.rs), [src/servers/credentials.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/servers/credentials.rs), [src/agent.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/agent.rs), [src/transfer/local_backend.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/transfer/local_backend.rs), [src/transfer/local_artifact.rs](https://github.com/matrixn/ContainerSafe/blob/5fe3b036f3064fd2389523f60a70cb3c63167ce2/src/transfer/local_artifact.rs).
