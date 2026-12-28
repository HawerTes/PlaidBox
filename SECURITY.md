# Security Policy · Security and Compliance

## 1. Authorization Boundary (Tesla Root Access Program)

**PlaidBox is a Zero Rootfs Patch, pure-Chromium app store runtime and developer SDK for legitimately authorized research vehicles.**

- Users and developers **must make sure they hold the access certificate for their vehicle from Tesla's official Tesla Root Access Program (Researcher / Developer Root Access Certificate)**, or run it only on their own legitimate offline development bench.
- This project **does not provide, bundle or help discuss** any jailbreak or exploit, privilege escalation, `dm-verity` / `XPin` / AppArmor bypass, firmware cracking, or intrusion into vehicle dynamics or driving control domains.

## 2. Built-in Security Architecture

| Protection layer | Mechanism |
| :--- | :--- |
| **No system partition tampering** | Only 2 in-memory `tmpfs` bind mounts, on `/usr/tesla/UI/assets/web-apps` and `/etc/sandbox.d/vars`; never writes to the read-only SquashFS `/`. Rebooting or running `disable` restores factory state instantly |
| **Offline signature chain** | The official repo and self-upgrade packages are verified against the hardcoded ECDSA P-256 public key `keys/appstore_official.pub`. Third-party repos use **TOFU key pinning + Source-Pinning + Key-Pinning** to prevent cross-source overwrites |
| **Five-layer LAN-Drop protection** | Phone QR transfer uses a one-time 120-second temporary port, 128-bit random token, first-packet IP lock, 6-digit SAS code checked by a human, and offline in-package signature verification |
| **Two-layer anti-brick valve** | Autostart has a circuit breaker after 2 consecutive crashes and a physical skip switch: `PLAIDBOX_SAFE_MODE` in the root of a USB drive |
| **Park safety interlock** | Every operation that refreshes the `QtCar` UI checks that the car is in `P` |

## 3. Reporting Vulnerabilities

If you find a security vulnerability in `appstore-daemon`, `plaidbox-statusbar`, `appstore-ctl.sh` or `tesla_app_sdk.py` (such as a signature bypass, command injection, sandbox escape or deadlock risk):

1. **Do not post exploitable details in a public Issue**;
2. Submit reproduction steps, affected versions and a suggested fix through GitHub **Security Advisories (private vulnerability reporting)**;
3. Never include real vehicle VINs, `.key` private keys, plaintext Wi-Fi passwords or personal credentials.
