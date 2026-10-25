# Settings

Open **File → Settings** or **Settings** in navigation. Cards group related preferences. Valid changes save automatically and show **Saved automatically** beneath the setting. Save failures keep the previous setting active. Invalid loaded preferences are preserved and editing is disabled.

![Settings cards in an isolated synthetic preview](https://raw.githubusercontent.com/wiki/matrixn/ContainerSafe/images/settings.jpg)

## Appearance & language

**Language** offers **English** and **Română** with immediate switching. **Loading animation** offers **1 · Orbit**, **2 · Breath** (default), **3 · Silk wave**, **4 · Constellation**, **5 · Horizon**, **6 · Ripple**, **7 · Pendulum**, **8 · Lotus**, **9 · Cascade**, **10 · Infinity**.

Animation is feedback, not evidence of a known byte total or backup readiness.

## Startup & workspace

- **Start page:** **Containers** or **Backup plans**.
- **Initial source filter:** **All sources**, **Storage** or **Databases**.
- **Reconnect to last server:** **Off** by default, showing saved servers or Add server when none exist. **On** attempts the last successfully opened server, not simply the starred default. Host checking remains enabled.

## New server defaults

| Setting | Choices |
|---|---|
| **Default SSH port** | 22, 2022, 2222 |
| **Default connection timeout** | 10, 30, 60, 120 seconds |
| **Default Docker access** | **Automatic (recommended)**, **Direct Docker CLI**, **Passwordless sudo -n** |

Defaults affect new profiles; existing servers keep their own settings. The server form accepts valid custom ports and timeouts from 1–120 seconds.

## Default backup destination

A valid **Default backup destination** edit saves automatically; incomplete values show a not-saved status. It affects future plans, not existing overrides. In-plan edits use **Save plan**. Helper/local Restic/password paths remain plan-specific fields, not a global tool installer. See [Backup destinations](https://github.com/matrixn/ContainerSafe/wiki/Backup-Destinations).

```mermaid
flowchart LR
    A[Edit preference] --> B{Valid and writable?}
    B -->|Yes| C[Save atomically and apply]
    B -->|No| D[Keep previous value and show error]
    E[New-server defaults] --> F[Future profiles only]
    G[Backup default] --> H[Future plans only]
```

## Splash and copying

The compact splash uses native readable text and centered-window logic. **Help → Preview splash screen** opens a preview dismissed with **Esc**. This is not backup progress. Most ordinary text is not selectable; use error/report copying where offered. The server-list clipboard icon copies host and port.

See [Getting started](https://github.com/matrixn/ContainerSafe/wiki/Getting-Started) and [Troubleshooting](https://github.com/matrixn/ContainerSafe/wiki/Troubleshooting).

---

**Source basis (reviewed snapshot):** [native/src/settings.rs](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/native/src/settings.rs), [native/ui/settings-page.slint](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/native/ui/settings-page.slint), [native/ui/main.slint](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/native/ui/main.slint), [native/ui/splash.slint](https://github.com/matrixn/ContainerSafe/blob/096a112aabfeffe23b135ec592be35f361a0de3c/native/ui/splash.slint).
