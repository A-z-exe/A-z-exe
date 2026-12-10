<h1 align="center">Amirhossein Zarei (امیرحسین زارعی) — A-z-exe 👋</h1>
<p align="center">Android developer · Kotlin &amp; Jetpack Compose · security &amp; network tooling (Python)</p>
<p align="center">📍 Open to opportunities in Germany · <a href="https://a-z-exe.github.io/">a-z-exe.github.io</a></p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=A-z-exe&theme=tokyonight&hide_border=true" alt="Streak">
</p>

---

## 🚀 Featured project — SchnellVPN

<p align="center">
  <a href="https://github.com/A-z-exe/SchnellVPN/releases/latest"><img src="https://img.shields.io/github/v/release/A-z-exe/SchnellVPN?label=latest%20release" alt="Latest release"></a>
  <a href="https://github.com/A-z-exe/SchnellVPN/actions/workflows/build.yml"><img src="https://github.com/A-z-exe/SchnellVPN/actions/workflows/build.yml/badge.svg" alt="Build"></a>
  <img src="https://img.shields.io/badge/platform-Android-green" alt="Android">
  <img src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF" alt="Kotlin">
</p>

**SchnellVPN** is an Android VPN client built with **Kotlin**, **Jetpack Compose** and **Xray-core**. It supports VLESS (Reality / WS / gRPC / XHTTP), VMess, Trojan and Shadowsocks, with multiple subscription profiles, QR import, direct config links, split tunneling, per-app auto-connect, hotspot sharing, multi-language UI and in-app updates.

**⭐ 4 Stars · 1 Fork** · **[⬇️ Download the latest APK](https://github.com/A-z-exe/SchnellVPN/releases/latest)** · **[📦 Source code](https://github.com/A-z-exe/SchnellVPN)**

### ✨ Key features

1. **Protocols:** VLESS (Reality / WS / gRPC / HTTPUpgrade / XHTTP), VMess, Trojan, Shadowsocks
2. **Multi-language UI:** فارسی / English / Deutsch with automatic RTL/LTR layout
3. **Multiple profiles:** each subscription keeps its own servers and selected server
4. **QR import, direct links & sharing:** add configs by QR or link, share profiles via QR
5. **Split tunneling & per-app auto-connect:** choose apps that bypass the VPN or auto-connect it
6. **Automation:** auto-connect on boot and disconnect on screen lock
7. **Real tunnel checks & accurate ping:** data-flow probe every 20s, no fake "connected", ping always outside the VPN
8. **Hotspot sharing & in-app updates:** local proxy for hotspot clients and one-tap updates from GitHub

### 🧱 Tech stack

`Kotlin` · `Jetpack Compose` · `Xray-core` · `hev-socks5-tunnel` · `GitHub Actions` · `Material 3`

---

## 🔪 Featured project — BBT OS

<p align="center">
  <a href="https://github.com/A-z-exe/bbt-os/releases/latest"><img src="https://img.shields.io/github/v/release/A-z-exe/bbt-os?label=latest%20release" alt="Latest release"></a>
  <img src="https://img.shields.io/github/actions/workflow/status/A-z-exe/bbt-os/dynamic/pages/pages-build-deployment?label=docs" alt="Docs build">
  <img src="https://img.shields.io/github/v/release/A-z-exe/bbt-os?label=version" alt="Version">
  <img src="https://img.shields.io/badge/platform-Kali_Linux-darkred" alt="Kali Linux">
  <img src="https://img.shields.io/badge/languages-shell+python-orange" alt="Shell / Python">
</p>

**BBT OS** (Bug Bounty Toolkit Edition) is an installable overlay that turns a stock Kali Linux system into a scope-gated bug bounty workstation — ready to hunt on the first boot. Not a forked ISO: it patches your existing Kali, keeps `ID=kali` intact, and restores cleanly on demand.

**📥 [Get the installer](https://github.com/A-z-exe/bbt-os)** · **[📖 Full docs](https://github.com/A-z-exe/bbt-os#readme)** · **📱 [Android (Termux) install](https://github.com/A-z-exe/bbt-os#install-on-android-termux)**

### 🎯 What hunters get

| Phase | Toolchain | Output |
|-------|-----------|--------|
| **Recon** | subfinder · httpx · katana · nuclei · amass · dnsx · naabu · gobuster · ffuf | attack-surface map & directory tree |
| **Probe** | dalfox · sqlmap · commix · nikto · wafw00f · arjun · whatweb | vulnerability triage report (CVSS v3.1) |
| **Exploit** | bbt-exploit — template-driven safe PoC verification, never destructive by default | evidence under `exploit/evidence/<host>-<template>/` |
| **Report** | bbt-report.py — merges all stages into `report/findings.md` | publication-ready markdown findings |

### 🛡️ Scope-first philosophy

Every phase in the pipeline gates execution against `scope.txt`. Scan nothing outside authorization — the script exits before running if the target isn't scoped. No exceptions, no silent failures.

### 🐧 Workstation areas

- **Web / recon:** full subdomain enumeration, content discovery, injection probing
- **Wireless:** PMKID / SAE handshake capture, WPS attacks, hashcat rockyou integration
- **Android:** adb, apktool, jadx, frida, MobSF — device-resident tooling
- **Windows / AD:** Impacket, NetExec, Evil-WinRM, Responder, BloodHound.py

### 🧱 Tech stack

`Shell` · `Python` · `GTK` launcher · `nuclei` · `dalfox` · `sqlmap` · `commix` · `httprobe` · `hydra` · `hashcat` · `john` · `wireshark/tshark` · `metasploit`

---

## 🛠 Other tools

| Project | What it does | Stack | Version |
|---------|--------------|-------|---------|
| [**BugBountyToolkit**](https://github.com/A-z-exe/BugBountyToolkit) | Automated security-assessment toolkit for bug bounty hunters & pentesters | `Python` | ![v2.6.0](https://img.shields.io/badge/v2.6.0-orange) |
| [**dns-intel**](https://github.com/A-z-exe/dns-intel) | DNS reconnaissance and asset-discovery with change monitoring | `Python` | ![v0.3.0](https://img.shields.io/badge/v0.3.0-orange) |
| [**AndroidPermissionChecker**](https://github.com/A-z-exe/AndroidPermissionChecker) | Analyzes AndroidManifest.xml permissions and calculates a risk score | `Python` | ![v1.0.0](https://img.shields.io/github/v/release/A-z-exe/AndroidPermissionChecker?label=v1.0.0) |
| [**temp-mail-generator**](https://github.com/A-z-exe/temp-mail-generator) | Disposable email with smart verification-code extraction | `Python` | ![v1.0.0](https://img.shields.io/github/v/release/A-z-exe/temp-mail-generator?label=v1.0.0) |
| [**bitcoin-key-educational-tool**](https://github.com/A-z-exe/bitcoin-key-educational-tool) | Learn private-key concepts, blockchain APIs, and crypto fundamentals | `Python` | ![v1.0.0](https://img.shields.io/github/v/release/A-z-exe/bitcoin-key-educational-tool?label=v1.0.0) |
| [**Unhide Tool**](https://github.com/A-z-exe/UnhideTool) | Reveals hidden files and folders on Windows USB drives without deleting anything; RTL Persian, English and German UI | `C#` / `WinForms` | ![v2.0.0](https://img.shields.io/badge/v2.0.0-orange) |

---

## 📌 What I work on

- Android apps with Kotlin & Jetpack Compose
- VPN / proxy clients and network tooling
- Security reconnaissance, OSINT and automation scripts
- Clean UI, automation and privacy-focused features

## 📊 GitHub Activity

| Metric | Value |
|--------|-------|
| ⭐ Total Stars | 8 across all repos |
| 🍴 Total Forks | 1 |
| 📦 Public Repos | 11 |
| 🐙 Profile | [@A-z-exe](https://github.com/A-z-exe) |

## 📫 Connect

- Website: [a-z-exe.github.io](https://a-z-exe.github.io/)
- GitHub: [@A-z-exe](https://github.com/A-z-exe)
- SchnellVPN Releases: [Download APK](https://github.com/A-z-exe/SchnellVPN/releases)
- Telegram: [@SchnellVPN](https://t.me/SchnellVPN) · [@A_z_exe](https://t.me/A_z_exe)
- LinkedIn: [AmirHossein Zarei](https://www.linkedin.com/in/amirhossein-zarei-7a401385)

---

## 💛 Support My Work

If you find my open source work helpful, consider supporting me!

<p align="center">
  <a href="https://github.com/sponsors/A-z-exe">
    <img src="https://img.shields.io/badge/Sponsor-A-z-exe-ff69b4?logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub" height="34">
  </a>
</p>

<p align="center">
  <sub>⭐ If any of these projects help you, consider starring them — it helps others find them.</sub>
</p>