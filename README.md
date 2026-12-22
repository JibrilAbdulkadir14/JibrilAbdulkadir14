# Hi, I'm Jibril Abdulkadir 👋

**Application Support Analyst** · Building practical automations that make everyday life easier

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jibril_Abdulkadir-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://ca.linkedin.com/in/jibril-abdulkadir-815660238)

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

### 🏠 Flagship Project: [telus-apple-home](https://github.com/JibrilAbdulkadir14/telus-apple-home)
> *It's really annoying when platforms you use every day aren't integrated, right? I wanted my TELUS SmartHome Security inside Apple Home, and when there wasn't an official way to connect them, I built the integration myself.*

My biggest project to date—turning a closed security ecosystem into a native, local-first **Apple Home** experience with automatic multi-machine failover:
- **Unified Apple Home Control (Zero VMs):** Bridges **15+ TELUS / Qolsys IQ devices** (alarm panel `Stay` / `Away` / `Off`, smart door locks, door/window & motion sensors, smoke/CO detectors, smart thermostat, and doorbell/camera motion alerts) alongside **Sony Bravia TV** and **Dyson** devices directly into iPhone & Mac Apple Home via Homebridge.
- **One-Command macOS & Windows Setup:** Single-command bootstrap scripts for **macOS** (`launchd` auto-start) and **Windows**—including a custom native Windows OS mDNS bridge (`dnsapi.dll` P/Invoke) so HomeKit discovery stays rock-solid without Linux VMs or flaky third-party responders.
- **Automatic MacBook ↔ Windows Wi-Fi Standby Valve:** Automatically pulls HomeKit pairing over home Wi-Fi (zero manual backup copying or QR re-scanning) and coordinates both computers in real time—my **MacBook Pro** runs as primary when open (pausing Windows within ~10s so there are never double logins), and my **Windows PC** automatically takes over ~30s after the MacBook sleeps.
- **NAS-Ready Architecture:** Includes a one-step **Docker Compose** stack (`Homebridge` + optional `Scrypted` camera profile) for seamless migration to an always-on NAS.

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
