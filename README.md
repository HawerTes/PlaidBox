<div align="center">

# PlaidBox

**Zero-patch, pure-Chromium in-car app store, permission bridge runtime and open developer SDK for Tesla INFOZ (AMD Ryzen) & MCU2 (Intel Atom)**

[![Version](https://img.shields.io/badge/Version-v2.9.8-3b82f6?style=flat-square)](realcar-appstore/current_version)
[![Patch](https://img.shields.io/badge/Rootfs-100%25%20Zero%20Patch-10b981?style=flat-square)](#%EF%B8%8F-core-architecture-and-zero-patch-design)
[![Security](https://img.shields.io/badge/Crypto-ECDSA%20P--256%20%2B%20TOFU-8b5cf6?style=flat-square)](SECURITY.md)
[![ABI](https://img.shields.io/badge/C11%20ABI-GLIBC%20%E2%89%A4%202.34%20%7C%20Zero%20AVX2-06b6d4?style=flat-square)](.github/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-AGPL--3.0-dc2626?style=flat-square)](LICENSE)

[Quick Install](#-one-command-install-and-recovery-after-reboot) · [Development Guide](docs/APP_DEVELOPMENT_GUIDE_CN.md) · [Host Your Own Third-Party Repo](docs/THIRD_PARTY_REPO_QUICKSTART_CN.md) · [Toolbox Custom Studio Guide](https://github.com/jiahao2333/PlaidBox-Apps/blob/main/docs/TOOLBOX_CUSTOM_STUDIO_GUIDE_CN.md) · [Official App Repository (`PlaidBox-Apps`)](https://github.com/jiahao2333/PlaidBox-Apps) · [PR & In-Car Testing Rules](CONTRIBUTING.md)

</div>

---

> [!IMPORTANT]
> ### Compliance prerequisite: make sure you hold an official authorization certificate from the Tesla Root Access Program
>
> **PlaidBox is a Zero Rootfs Patch application container, sandboxed permission bridge runtime and open-source SDK for legitimately authorized research vehicles and development benches.**
>
> - Before using or developing with it, **you must make sure you have applied through Tesla's official Tesla Root Access Program and received the access certificate issued for that specific vehicle (Researcher / Developer Root Access Certificate)**.
> - This project **does not include, provide or discuss** any jailbreak or exploit, unauthorized privilege escalation, `dm-verity` / `XPin` / AppArmor bypass, firmware cracking, or operations involving the vehicle's driving, braking, steering or powertrain control domains.
> - **100% reversible, no root partition changes**: it never writes to the read-only SquashFS root partition `/`. It uses only 2 in-memory `tmpfs` bind mounts; uninstall with one command at any time, or reboot, to return 100% to factory state.

---

## ✨ Key Features

- **🛡️ 100% zero rootfs patching & two-layer anti-brick safety valve**
  - At runtime it keeps only **2 reversible in-memory bind mounts** (`/usr/tesla/UI/assets/web-apps` and `/etc/sandbox.d/vars`). Tampering with native X11 slots has been retired entirely. Fully compatible with `dm-verity`, AppArmor and the `noexec,nosymfollow` attributes of `/opt/games/usr` on real cars.
  - Built-in **automatic circuit breaker after 2 consecutive failed starts** and a **physical emergency skip switch: `PLAIDBOX_SAFE_MODE` in the root of a USB drive**. All UI refreshes are guarded by a **Park (P) safety interlock**.
- **🧩 Pure-Chromium multi-surface ecosystem (`surfaces`) & L1–L4 permission engine**
  - Freely combine `dock` (bottom bar app icon), `statusbar` (native vector micro-capsule at the top of the screen, which uses `XComposite` to avoid the stock location arrow and privacy banner) and `switch` (the `[≡ Switches N/M]` quick control center in the top bar).
  - Headless plugins without a `dock` surface **install and uninstall in `<0.5s` without restarting `QtCar`**. Built-in `runit` subreaper supervision and automatic recovery after S3 sleep.
- **🔐 Offline ECDSA P-256 signature chain + TOFU anti-hijacking + phone QR-code LAN Drop**
  - The official repo and the store's A/B live self-upgrade (with `--self-test` precheck and 5-second watchdog rollback) are verified against the hardcoded offline public key `keys/appstore_official.pub`.
  - The open **`TeslaRepoIndex v2`** static protocol lets any person or community set up a signed third-party repo in 5 minutes. The car applies **TOFU public key pinning + Source-Pinning / Key-Pinning** and picks versions automatically by model and firmware.
- **⚡ Lightweight pure C11 daemons for AMD Ryzen (`infoz`) and Intel Atom (`ice`)**
  - No Python needed in the car: the `appstore-daemon` daemon and the `plaidbox-statusbar` top bar renderer are pure C11 builds. CI checks `max GLIBC <= 2.34` and no `AVX/AVX2` instructions.

---

## 🏗️ Core Architecture and Zero-Patch Design

```mermaid
flowchart LR
  subgraph CarUI["Tesla stock UI (read-only SquashFS / unchanged)"]
    QtCar["QtCar desktop & launcher"]
    Chrom["tesla-chromium WebApp sandbox<br/>(chromium-nointernet / chromium)"]
    WS9010["Stock vehicle bus ws://localhost:9010"]
  end

  subgraph RAM["/run/appstore (in-memory tmpfs · reboot restores factory state)"]
    M1["bind mount → /usr/tesla/UI/assets/web-apps"]
    M2["bind mount → /etc/sandbox.d/vars"]
    Daemon["appstore-daemon (C11 · :49509)<br/>setns listeners in 3 NetNS + runit subreaper"]
    StatusBar["plaidbox-statusbar (C11 · XComposite)<br/>auto-avoiding top bar capsules + quick switch center"]
    Ctl["appstore-ctl.sh (pure Bash + pipe-only jq)<br/>L1–L4 permissions / A/B live upgrade / orphan lock self-healing"]
  end

  subgraph Persist["/opt/games (encrypted persistent NVMe · survives reboot/OTA)"]
    Store["/opt/games/usr/appstore/<br/>store / installed apps / public keys / state"]
    Var["/opt/games/var/<br/>separate WebApp.* & Plugin.* user data"]
  end

  M1 --> QtCar
  M2 --> Chrom
  Chrom <-->|"L2–L4 vehicle signals"| WS9010
  Chrom <-->|"L3–L4 Host Bridge (:49509)"| Daemon
  Daemon <--> Ctl
  Ctl <--> StatusBar
  Ctl <--> Store
  Ctl <--> Var
```

### L1 to L4 Permission Model

| Level | Execution environment | Granted capabilities (`permissions[]`) | Use cases |
| :---: | :--- | :--- | :--- |
| **`L1`** | `chromium-nointernet` sandbox with no network | No host permissions (default for unsigned sources) | Fully offline tools |
| **`L2`** | Networked `chromium` sandbox | `net.internet` + `vehicle.bridge_9010` | Media/map web apps, basic vehicle status dashboards |
| **`L3`** | Same as `L2` + `TeslaAppStoreBridge` token | `vehicle.dv_read` + read-only `/media` & `/mnt/usb` + `StatusBar API` | Vehicle hardware profile, Sentry USB browser, top bar capsules |
| **`L4`** | Same as `L3` + host UID 0 bridge + background companion process | `host.root_exec` + `host.companion_service` | Engineering toolbox, CarPlay, ZeroTier/Tailscale, real terminal |

---

## 🚀 One-Command Install and Recovery After Reboot

On a Tesla INFOZ / MCU2 unit where you have a root shell legitimately authorized through the **Tesla Root Access Program** and the car is in **Park**, the same command performs a **fresh online install / smooth upgrade / 3-second recovery after reboot without downloading**:

```bash
curl -fsSL https://plaidbox.lolis.in/install.sh | bash
```

| Common option | Example command | Description |
| :--- | :--- | :--- |
| **Show progress in native popups** | `curl -fsSL https://plaidbox.lolis.in/install.sh \| bash -s -- --popup` | Uses Tesla's native on-screen popups to show download, signature check and activation progress |
| **Quick recovery after reboot** | Same as the install command | Skips the download if the local store is complete and the version matches; restores mounts and services in 3 seconds |
| **Install without refreshing the UI** | `curl -fsSL https://plaidbox.lolis.in/install.sh \| bash -s -- --no-reload` | Skips the `QtCar` refresh when not in Park or in automation |
| **Use your own server** | `curl -fsSL https://your-server/install.sh \| bash -s -- --url https://your-server` | Points to your self-hosted repo node |
| **Uninstall and restore factory state** | `curl -fsSL https://plaidbox.lolis.in/install.sh \| bash -s -- --uninstall` | Removes mounts, daemons and persistent directories; 100% factory state |

---

## 👨‍💻 Quick Start for Developers and Third-Party Repos

### 1. Develop and sign your app in 4 commands

```bash
# 1) Generate an offline ECDSA P-256 key pair (never commit the .key private key to Git!)
python3 sdk/tesla_app_sdk.py keygen -o ~/plaidbox-keys --name myrepo

# 2) Create an app scaffold (any mix of dock / statusbar / switch, levels L1–L4)
python3 sdk/tesla_app_sdk.py init-webapp mydev.tool -o ./ws --surfaces dock,switch --level L4

# 3) Pack and sign .tpkg.tar.gz offline (icon is normalized to the stock 82x82-centered-in-160x160 layout)
COPYFILE_DISABLE=1 python3 sdk/tesla_app_sdk.py pack ./ws/mydev.tool -o ./pkgs --sign-key ~/plaidbox-keys/myrepo.key

# 4) Build a signed TeslaRepoIndex v2 third-party repo for any static host
python3 sdk/tesla_app_sdk.py repo-build ./pkgs -o ./public-repo \
  --repo-id my-repo --repo-name "My Car Club Repo" \
  --base-url "https://your-user.github.io/my-repo" \
  --sign-key ~/plaidbox-keys/myrepo.key
```

### 2. Build the in-car C11 daemons

On Ubuntu 22.04 (`glibc <= 2.34`, with `libx11-dev` installed):

```bash
bash src/build_binaries.sh ./out
```

---

## 📚 Documentation and Ecosystem

| Document / repository | Contents |
| :--- | :--- |
| **[Complete In-Car App Development Guide](docs/APP_DEVELOPMENT_GUIDE_CN.md)** | Multiple `surfaces`, `tpkg.json` spec, `L1–L4` permissions, `:9010` & Host Bridge APIs, top bar/switch protocol and **four essential rules for avoiding pitfalls on real cars** |
| **[Create a Signed Third-Party Repo in 5 Minutes](docs/THIRD_PARTY_REPO_QUICKSTART_CN.md)** | `TeslaRepoIndex v2` signature chain, GitHub Pages + Actions publishing template, Cloudflare/Nginx caching and QR subscription troubleshooting |
| **[Zero-Patch Deployment and Persistence on Real Cars](docs/TESLA_REAL_CAR_APPSTORE_GUIDE_CN.md)** | `/opt/games/usr` persistence audit, S3 sleep recovery, anti-brick safety valve and official Researcher SSH startup boundaries |
| **[Permission System and Version History](docs/TESLA_APPSTORE_V2_DEV_AND_PERMISSIONS_CN.md)** | A/B live self-upgrade, per-model version selection, app log diagnostics and compatibility reports |
| **[Toolbox Custom Studio and `.tbpack.json` Guide](https://github.com/jiahao2333/PlaidBox-Apps/blob/main/docs/TOOLBOX_CUSTOM_STUDIO_GUIDE_CN.md)** | Make DataValue switches / multi-position controls / background service cards in 1 minute; supports `$TB_LIB`, phone QR workbench, link subscriptions and top bar sub-switches (v2.9.7+) |
| **[Official and Community Apps (`PlaidBox-Apps`)](https://github.com/jiahao2333/PlaidBox-Apps)** | Source of 6 separately maintained apps (engineering toolbox, native CarPlay, ZeroTier, Tailscale, Root Cockpit, top bar HUD) |
| **[Contributing and In-Car PR Testing Rules](CONTRIBUTING.md)** | **Mandatory verification on real hardware**, Tesla Root Access Program compliance statement and code review checklist |

---

## 🗂️ Repository Layout

```text
PlaidBox/
├── src/                      # Pure C11 core daemons (appstore_daemon.c / plaidbox_statusbar.c)
├── realcar-appstore/         # In-car controller (appstore-ctl.sh), A/B release slots and store frontend WebApp
├── sdk/                      # Zero-dependency developer CLI and repo tooling (tesla_app_sdk.py)
├── sdk-samples/              # 2 minimal examples (hello.vehicle L3 Dock / hello.capsule L4 headless plugin)
├── scripts/                  # In-car installer (install.sh) and reproducible release builder (build_release.py)
├── keys/                     # Public verification keys (.pub only, no private keys)
├── docs/                     # Development guide, third-party repo tutorial and architecture audits
├── CONTRIBUTING.md           # PR rules and mandatory in-car test checklist
├── SECURITY.md               # Security architecture and compliance policy
└── .github/workflows/ci.yml  # Private key / local path audit, C11 ABI audit and SDK packing smoke test
```

---

## 🤝 Contributing

Before opening a Pull Request, read [CONTRIBUTING.md](CONTRIBUTING.md) and confirm that:
1. You have verified the change on **a real car for which you hold an authorization certificate from the Tesla Root Access Program**;
2. You have filled in the PR template: model, MCU platform, firmware version, P/D safety and clean uninstall results;
3. All security, script and ABI audits pass locally.

---

## 📄 License (GNU AGPL-3.0, strong copyleft)

This project is licensed under the **[GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE)**:

- **Protection against closed-source rebranding and resale**: any derivative that modifies and redistributes PlaidBox (including preinstalled on hardware, in flash packages or one-click scripts), or offers a network service based on a modified version, **must publish the complete modified source under the same AGPL-3.0 license** and keep the original copyright and license notices.
- **Independent third-party apps**: standalone `.tpkg` apps packed with the public SDK (`sdk/tesla_app_sdk.py`) that run on top of the PlaidBox store through the standard HTTP / WebSocket interfaces (`:49509` / `:9010`) use standard system interfaces and are **not bound by the main program's AGPL-3.0** (but we warmly encourage community apps to be open source too).
