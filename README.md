# Hi, I'm Jibril Abdulkadir 👋

**Application Support Analyst** · Building practical automations that make everyday life easier

Welcome to my GitHub! Everything here is built around a simple goal: **automate repetitive tasks, connect the tools and devices I actually use every day, and keep them running reliably in the background with zero babysitting.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Apple HomeKit](https://img.shields.io/badge/Apple_HomeKit-000000?style=flat-square&logo=apple&logoColor=white)

---

## Featured Projects

### 🏠 Smart Home & Cross-Machine Failover
- **[telus-apple-home](https://github.com/JibrilAbdulkadir14/telus-apple-home)** — Integrates **TELUS SmartHome Security** (Qolsys IQ panel, smart locks, sensors, thermostat), **Sony Bravia TV**, and **Dyson** devices natively into **Apple Home** via Homebridge.
  - One-command automated setup on **macOS** (`launchd`) and **Windows** (with native Windows `dnsapi.dll` mDNS registration), plus a **Docker Compose** stack for NAS deployment.
  - Built-in **MacBook-Primary / Windows-Secondary Wi-Fi Standby Valve** that automatically hands off Homebridge when my laptop sleeps and pauses Windows within seconds when it wakes—preventing duplicate logins or QR re-pairing.

### 🎧 Serverless Podcast Playlist Automation
- **[WTJplaylistsync](https://github.com/JibrilAbdulkadir14/WTJplaylistsync)** · **[general-podcast-automation](https://github.com/JibrilAbdulkadir14/general-podcast-automation)** · **[poli-podcasts](https://github.com/JibrilAbdulkadir14/poli-podcasts)**
  - Cloud-hosted Python + GitHub Actions pipelines running on staggered schedules to add unplayed Spotify podcast episodes, clear finished episodes, remove duplicates, and keep playlists sorted **newest-first**.
  - Coordinated across repositories via a **shared, zero-secret `HTTP 429 Retry-After` cooldown gate**, backed by read-only preflight checks, post-write playlist verification, and offline `unittest` suites.

### ⚙️ Private Cloud Workflows
Alongside my public repos, I run private GitHub Actions pipelines for personal media & archive management:
- **Chronological Collection Curators:** Resumable, cache-backed sync jobs with endpoint-aware pacing, automatic rate-limit circuit breakers, and strict chronological ordering checks.
- **Cross-Platform Media Router:** Scheduled multi-channel media forwarding with encrypted state cursors and zero local runtime dependencies.

---

## How I Build

- **Set-and-Forget Reliability:** Staggered cron schedules, automatic service recovery, and cross-device handoffs so automations stay invisible once deployed.
- **Safety & Rate-Limit First:** Dry-run previews, read-only health checks, automatic `429` cooldown gates, and offline test suites before touching live APIs.
- **Cross-Platform Workflow:** Daily driver across **Windows**, **macOS**, **iOS**, and **Linux / GitHub Actions**.
