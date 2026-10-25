# Server connections

## Connection checks are separate gates

```mermaid
flowchart LR
    A[Host and port] --> B[Verify pinned host key]
    B --> C[Password or supported key]
    C --> D[Probe chosen Docker access]
    D --> E[Read inventory and enable Save server]
```

ContainerSafe uses its Rust `russh` transport with `ring` cryptography. It does not require system or vendored OpenSSL. Historical WinCNG/RSA-only build descriptions do not describe the current Cargo configuration.

## Connection form

| Field | Meaning |
|---|---|
| **Server name** | Friendly local label; the profile has a separate stable UUID |
| **Hostname or IP address** | Reachable host only; no URL scheme, SSH command or embedded port |
| **SSH port** | Remote listening port, 1–65535; default 22 |
| **SSH username** | The remote account, not automatically your Windows account |
| **Connection timeout (seconds)** | Profile SSH network timeout, 1–120; default 10 |

The application connects to the entered host and port itself. It does not import your OpenSSH `Host` aliases, `IdentityFile`, ProxyJump settings or agent configuration. An alias works as a hostname only if normal name resolution resolves it. Enter the actual endpoint and browse to the private key explicitly.

![Connection endpoint step with fictitious example values](https://raw.githubusercontent.com/wiki/matrixn/ContainerSafe/images/server-connection.jpg)

*The username is entered in the next Sign-in step. No connection was attempted for this capture.*

## Sign-in choices

- **Account password:** enter the SSH account password.
- **OpenSSH private key:** select a private key and enter **Key passphrase (optional)** if encrypted. Install the corresponding public key in the server account's `authorized_keys` using your normal server administration procedure.
- **PuTTY key (.ppk) - export guide:** guidance only. Direct PPK parsing is disabled. Open the key in PuTTYgen, keep passphrase protection, choose **Conversions → Export OpenSSH key**, save a separate file, then choose **Use my exported OpenSSH key** and browse to it. ContainerSafe never converts or modifies the original key.

Compatible Ed25519, ECDSA and RSA keys in OpenSSH/PEM/PKCS#8 formats are supported, including supported encrypted variants. The compatibility layer supports AES-128-CBC/AES-256-CBC legacy PEM encryption; other legacy ciphers fail explicitly. Private-key input is limited to 1 MiB. Do not select a `.pub` file. Host certificates and hardware security-key workflows are not supported by this interface. Interactive keyboard-authentication/MFA and automatic SSH-agent/ProxyJump workflows are not exposed.

**Remember on this computer** stores only the SSH password/passphrase in the operating-system credential store, keyed by server UUID. With it disabled, the secret is session-only. The profile stores a key path, not private-key contents or an inline password.

![Sign-in step with an empty password field](https://raw.githubusercontent.com/wiki/matrixn/ContainerSafe/images/server-sign-in.jpg)

*No password or private key is entered in this example.*

## Trust and Docker access

Host keys are pinned before authentication. Verify a new fingerprint through an independent trusted channel; **Trust this host** saves that decision. **HOST KEY CHANGED — connection blocked** requires investigation, not blind acceptance. **Approve reviewed replacement** is an explicit replacement after review. ContainerSafe's pins are separate from OpenSSH `known_hosts`.

| **Docker access** | Actual behavior |
|---|---|
| **Automatic (recommended)** | Try known direct Docker executable paths, then existing passwordless `sudo -n` variants |
| **Direct Docker CLI** | Run as the SSH account; do not attempt sudo |
| **Passwordless sudo -n** | Use already configured noninteractive sudo access |

The app never uses the SSH password as a sudo password or grants permissions. Docker sudo access does not grant Restic source/repository access. **Test connection** tests SSH, trust, authentication, Docker and container discovery; **Save server** requires a successful test for the current form revision.

![Docker access and test controls before any connection attempt](https://raw.githubusercontent.com/wiki/matrixn/ContainerSafe/images/server-docker-test.jpg)

*This capture illustrates controls only; it does not claim a successful connection.*

## Saved server list

Use row icons to **Edit**, **Remove** or set the default via the star. The selected default appears first without changing profile identities. The clipboard icon copies host and port. Removal asks for confirmation and removes the profile/credential; do not assume it deletes backup repositories or all stored artifacts.

Startup reconnect is off by default. [Settings](https://github.com/matrixn/ContainerSafe/wiki/Settings) explains the explicit reconnect option. [Troubleshooting](https://github.com/matrixn/ContainerSafe/wiki/Troubleshooting) covers authentication and Docker errors.

---

**Source basis (reviewed snapshot):** [src/servers/model.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/servers/model.rs), [src/servers/connection.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/servers/connection.rs), [src/servers/private_key.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/servers/private_key.rs), [src/servers/credentials.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/src/servers/credentials.rs), [native/src/server_ui.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/native/src/server_ui.rs).
