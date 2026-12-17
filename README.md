<h1 align="center">Amirhossein Zarei (امیرحسین زارعی) — A-z-exe 🛡️</h1>
<p align="center">🐍 Python security tooling • 🤖 Android (Kotlin &amp; Jetpack Compose) • 🔐 VPN / OSINT / card tech</p>
<p align="center">🇩🇪 <strong>Open to work in Germany</strong> — remote OK, visa sponsorship welcome</p>
<p align="center">👋 I'm Amirhossein Zarei — I build security &amp; privacy tooling (Python automation, Kotlin for Android/mobile). Hiring for security tooling, Android, or network/privacy products? Let's talk: <a href="https://a-z-exe.github.io/">a-z-exe.github.io</a> • ✉️ <a href="mailto:Amirhosseinzarei.org@gmail.com">Email</a> • ✈️ <a href="https://t.me/A_Z_exe">Telegram @A_Z_exe</a></p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=A-z-exe&theme=tokyonight&hide_border=true" alt="Streak">
</p>

---

## 💼 Experience &amp; Résumé

**Head of Programming** — [ART OF TODAY / شرکت هنر امروز](https://artoftoday.top/), Darab, Fars, Iran · since Dec 2026
Leading the programming unit: software products, IT infrastructure, and network &amp; cybersecurity for the studio and its clients. Public profile: [artoftoday.top/bio.php?u=a-z-exe](https://artoftoday.top/bio.php?u=a-z-exe)

**Studio projects — [DARAB.TOP](https://darab.top/)** (precious-metals technology)
[SA Silver](https://sasilver.ir) · a gold-trading accounting system · a live gold &amp; currency price board

**Background:** 7+ years in IT, networking, Linux, Active Directory, cybersecurity, bug bounty and reverse engineering.

🇩🇪 [Full CV and portfolio in German](https://a-z-exe.github.io/de/) · 🇬🇧 [English](https://a-z-exe.github.io/) · 🇮🇷 [فارسی](https://a-z-exe.github.io/fa/)

---

## ⚡ Featured project — SchnellVPN

<p align="center">
  <a href="https://github.com/A-z-exe/SchnellVPN/releases/latest"><img src="https://img.shields.io/github/v/release/A-z-exe/SchnellVPN?label=latest%20release" alt="Latest release"></a>
  <a href="https://github.com/A-z-exe/SchnellVPN/actions/workflows/build.yml"><img src="https://github.com/A-z-exe/SchnellVPN/actions/workflows/build.yml/badge.svg" alt="Build"></a>
  <img src="https://img.shields.io/badge/platform-Android-green" alt="Android">
  <img src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF" alt="Kotlin">
  <img src="https://img.shields.io/github/stars/A-z-exe/SchnellVPN?label=stars" alt="Stars">
  <img src="https://img.shields.io/github/forks/A-z-exe/SchnellVPN?label=forks" alt="Forks">
</p>

**SchnellVPN** is a **triple-platform VPN client** (Android · Windows · Linux) sharing one Xray-core engine — VLESS (Reality / WS / gRPC / XHTTP), VMess, Trojan &amp; Shadowsocks, **real data-flow probing** (no fake "connected"), smart server selection, automatic failover by the "Mr. Network" assistant, multiple profiles, QR import, split tunneling / system proxy, hotspot sharing (Android), **Persian / English / German** UI and in-app updates.

**[⬇️ Download the latest release](https://github.com/A-z-exe/SchnellVPN/releases/latest)** • **[💻 Source code](https://github.com/A-z-exe/SchnellVPN)** • **[📄 Docs](https://a-z-exe.github.io/SchnellVPN/)** • **[🇩🇪 Für Auftraggeber in Deutschland](https://a-z-exe.github.io/SchnellVPN/de/)**

### ⚙️ Key features

1. **Protocols:** VLESS (Reality / WS / gRPC / HTTPUpgrade / XHTTP), VMess, Trojan, Shadowsocks
2. **Multi-language UI:** فارسی / English / Deutsch with automatic RTL/LTR layout
3. **Multiple profiles:** each subscription keeps its own servers and selected server
4. **QR import, direct links & sharing:** add configs by QR or link, share profiles via QR
5. **Split tunneling & per-app auto-connect:** choose apps that bypass the VPN or auto-connect it
6. **Automation:** auto-connect on boot and disconnect on screen lock
7. **Real tunnel checks & accurate ping:** data-flow probe every 20s, no fake "connected", ping always outside the VPN
8. **Hotspot sharing & in-app updates:** local proxy for hotspot clients and one-tap updates from GitHub

### 🧰 Tech stack

`Kotlin` • `Jetpack Compose` • `Xray-core` • `hev-socks5-tunnel` • `GitHub Actions` • `Material 3`

---

## 🐞 Featured project — BBT OS

<p align="center">
  <a href="https://github.com/A-z-exe/bbt-os/releases/latest"><img src="https://img.shields.io/github/v/release/A-z-exe/bbt-os?label=latest%20release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Kali_Linux-darkred" alt="Kali Linux">
  <img src="https://img.shields.io/badge/languages-shell+python-orange" alt="Shell / Python">
</p>

**BBT OS** (Bug Bounty Toolkit Edition) is an installable overlay that turns a stock Kali Linux system into a scope-gated bug bounty workstation — ready to hunt on the first boot. Not a forked ISO: it patches your existing Kali, keeps `ID=kali` intact, and restores cleanly on demand.

**[⬇️ Get the installer](https://github.com/A-z-exe/bbt-os)** • **[📄 Full docs](https://a-z-exe.github.io/bbt-os/)** • **[📱 Android (Termux) install](https://github.com/A-z-exe/bbt-os#install-on-android-termux)**

### 🔭 What hunters get

| Phase | Toolchain | Output |
|-------|-----------|--------|
| **Recon** | subfinder → httpx → katana → nuclei → amass → dnsx → naabu → gobuster → ffuf | attack-surface map & directory tree |
| **Probe** | dalfox → sqlmap → commix → nikto → wafw00f → arjun → whatweb | vulnerability triage report (CVSS v3.1) |
| **Exploit** | bbt-exploit — template-driven safe PoC verification, never destructive by default | evidence under `exploit/evidence/<host>-<template>/` |
| **Report** | bbt-report.py — merges all stages into `report/findings.md` | publication-ready markdown findings |

### 🎯 Scope-first philosophy

Every phase in the pipeline gates execution against `scope.txt`. Scan nothing outside authorization — the script exits before running if the target isn't scoped. No exceptions, no silent failures.

### 🗺️ Workstation areas

- **Web / recon:** full subdomain enumeration, content discovery, injection probing
- **Wireless:** PMKID / SAE handshake capture, WPS attacks, hashcat rockyou integration
- **Android:** adb, apktool, jadx, frida, MobSF — device-resident tooling
- **Windows / AD:** Impacket, NetExec, Evil-WinRM, Responder, BloodHound.py

### 🧰 Tech stack

`Shell` • `Python` • `GTK` launcher • `nuclei` • `dalfox` • `sqlmap` • `commix` • `httprobe` • `hydra` • `hashcat` • `john` • `wireshark/tshark` • `metasploit`

---

## 🪪 Featured project — SmartCardToolkit

<p align="center">
  <a href="https://github.com/A-z-exe/SmartCardToolkit/releases/latest"><img src="https://img.shields.io/github/v/release/A-z-exe/SmartCardToolkit?label=latest%20release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Windows-blue" alt="Windows">
  <img src="https://img.shields.io/badge/python-3.10%2B-3776AB" alt="Python">
</p>

**SmartCardToolkit** is a professional smart-card PC/SC toolkit: a Tkinter **card inspector/simulator** for USB readers (e.g. the ACS **ACR38**), a **data-driven card-identification library of 1000+ models**, and a **production spec-sheet generator** for ordering a card batch from a cardhouse or integrator. Pure-Python, stdlib-only core with a single-file Windows exe.

**[⬇️ Download the Windows exe](https://github.com/A-z-exe/SmartCardToolkit/releases/latest)** • **[💻 Source code](https://github.com/A-z-exe/SmartCardToolkit)**

### 🔍 What it does

| Area | What it does |
|---|---|
| **Reader / card events** | Live PC/SC monitoring (pyscard `CardMonitor`), hot-plug of ACR38-class USB readers |
| **Chip analysis** | ATR decoding, PBOC/PSE application discovery (SELECT + READ RECORD, FCI/TLV), blocked-card detection via `93xx` / `94xx` status words |
| **Card library (1000+)** | MIFARE / DESFire / Ultralight, JCOP / JavaCard, SIM / eUICC operator SKUs, PBOC / EMV applets, eID / transit — scored with honest confidence labels (`exact` / `family` / `prefix`) |
| **Terminal simulators** | Phone / SIM / Fuel / NFC / Auto canvas simulators with PIN-gated flows (incl. PBOC PIN entry) |
| **Write / format** | ISO 7816 writes, MIFARE LoadKey/Auth, zero-fill / SLE reset / PBOC e-purse init — double-confirmed, for your own blank cards |
| **Production order** | One-click professional specification sheet (Markdown + print-ready HTML): chip/OS, AID plan, personalization, key management, test plan |

> ⚠️ **Authorized use only** — inspect cards you own or have written permission to test; issuer-protected data is never bypassed.

---

## 📦 All repositories — categorized (most important first)

All 13 repositories under [@A-z-exe](https://github.com/A-z-exe). 🔒 marks private projects (source or demo on request).

### 🔐 VPN, Security &amp; Networking

| # | Project | What it does | Stack | Version / Status |
|---|---------|--------------|-------|------------------|
| 1 | [**SchnellVPN**](https://github.com/A-z-exe/SchnellVPN) | Triple-platform Xray-core VPN client (Android · Windows · Linux) with real data-flow checks, smart selection, failover and in-app updates — details above | `Kotlin` `Python` | ![v1.7.20](https://img.shields.io/badge/v1.7.20-blue) |
| 2 | **itsentry — Sentinel** 🔒 | Integrated enterprise security platform: EDR + SIEM + Honeypot for small/medium networks — Python agents, FastAPI/PostgreSQL/Redis backend, React dashboard (RTL), Telegram alert engine | `Python` `FastAPI` `React` | 🔒 private · MVP |
| 3 | [**BBT OS**](https://github.com/A-z-exe/bbt-os) | Installable Kali Linux overlay turning a stock system into a scope-gated bug bounty workstation — details above | `Shell` `Python` | — |
| 4 | [**SmartCardToolkit**](https://github.com/A-z-exe/SmartCardToolkit) | PC/SC smart-card inspector/simulator, 1000+ card-model library and spec-sheet generator — details above | `Python` | — |
| 5 | [**BugBountyToolkit**](https://github.com/A-z-exe/BugBountyToolkit) | Automated security-assessment toolkit: parallel recon, endpoint discovery, SSRF & rate-limit testing — zero dependencies | `Python` | ![v2.6.0](https://img.shields.io/badge/v2.6.0-orange) |
| 6 | [**dns-intel**](https://github.com/A-z-exe/dns-intel) | DNS reconnaissance and asset discovery with CT logs, ASN lookup and real-time monitoring | `Python` | ![v0.3.0](https://img.shields.io/badge/v0.3.0-orange) |
| 7 | [**AndroidPermissionChecker**](https://github.com/A-z-exe/AndroidPermissionChecker) | Analyzes AndroidManifest.xml permissions and calculates a risk score | `Python` | ![v1.0.0](https://img.shields.io/badge/v1.0.0-orange) |

### 🖥️ Desktop &amp; Privacy Utilities

| # | Project | What it does | Stack | Version |
|---|---------|--------------|-------|---------|
| 8 | [**UnhideTool**](https://github.com/A-z-exe/UnhideTool) | Reveals hidden files and folders on Windows USB drives without deleting anything; RTL فارسی / English / Deutsch UI, no admin needed | `C#` / `WinForms` | ![v2.0.0](https://img.shields.io/badge/v2.0.0-orange) |
| 9 | [**temp-mail-generator**](https://github.com/A-z-exe/temp-mail-generator) | Disposable email with smart verification-code extraction and real-time monitoring | `Python` | ![v1.0.0](https://img.shields.io/badge/v1.0.0-orange) |
| 10 | [**bitcoin-key-educational-tool**](https://github.com/A-z-exe/bitcoin-key-educational-tool) | Learn private-key concepts, blockchain APIs, and crypto fundamentals | `Python` | ![v1.0.0](https://img.shields.io/badge/v1.0.0-orange) |

### 📱 Mobile Apps (Android / Kotlin)

| # | Project | What it does | Stack | Status |
|---|---------|--------------|-------|--------|
| 11 | **fuseboxguide** 🔒 | Offline Persian RTL Android app for heavy-vehicle fuse &amp; relay boxes: graphical diagrams, vehicle picker, amp search, modular JSON data | `Kotlin` | 🔒 private |

### 🌐 Web &amp; Profile

| # | Project | What it does | Stack | Link |
|---|---------|--------------|-------|------|
| 12 | [**a-z-exe.github.io**](https://github.com/A-z-exe/a-z-exe.github.io) | Personal site and digital business card (English / Persian / German), static HTML, no trackers | `HTML` | [Live](https://a-z-exe.github.io/) |
| 13 | [**A-z-exe**](https://github.com/A-z-exe/A-z-exe) | This GitHub profile README | `Markdown` | — |

---

## 🛠️ What I work on

- Security tooling: bug bounty, OSINT, card/smart-card testing, VPN clients
- Android apps with Kotlin & Jetpack Compose
- Automation, clean UI and privacy-focused features (فارسی / EN / DE)

## 💼 Open to work

> **Currently looking for opportunities in Germany** — remote OK, visa sponsorship welcome. Strongest areas: **security / privacy tooling**, **Android (Kotlin & Jetpack Compose)**, **Python automation**, **backend utilities**.
>
> The projects above are live demonstrations of that work — shipped apps with releases, CI builds, and docs. Reach me via [my website](https://a-z-exe.github.io/), [Telegram @A_Z_exe](https://t.me/A_Z_exe), [email](mailto:Amirhosseinzarei.org@gmail.com), [LinkedIn](https://www.linkedin.com/in/amirhossein-zarei-7a401385), or a GitHub issue on any repo.

## 📊 GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=A-z-exe&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" width="48%">
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=A-z-exe&theme=tokyonight&hide_border=true&langs_count=6" alt="Top languages" width="48%">
</p>

## 🔗 Connect

- Website: [a-z-exe.github.io](https://a-z-exe.github.io/) · [Deutsch](https://a-z-exe.github.io/de/) · [فارسی](https://a-z-exe.github.io/fa/)
- GitHub: [@A-z-exe](https://github.com/A-z-exe)
- SchnellVPN Releases: [Download for Android / Windows / Linux](https://github.com/A-z-exe/SchnellVPN/releases)
- Telegram: [@A_Z_exe](https://t.me/A_Z_exe) (direct) • [@SchnellVPN](https://t.me/SchnellVPN) (channel)
- Email: [Amirhosseinzarei.org@gmail.com](mailto:Amirhosseinzarei.org@gmail.com)
- LinkedIn: [AmirHossein Zarei](https://www.linkedin.com/in/amirhossein-zarei-7a401385)

---

## ⭐ Support My Work

If you find my open source work helpful, consider supporting me!

<p align="center">
  <a href="https://github.com/sponsors/A-z-exe">
    <img src="https://img.shields.io/badge/Sponsor-A-z-exe-ff69b4?logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub" height="34">
  </a>
</p>

<p align="center">
  <sub>❤️ If any of these projects help you, consider starring them — it helps others find them.</sub>
</p>
