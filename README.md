# Hi, I'm Jibril Abdulkadir 👋

**Application Support Analyst** · Building practical automations that make everyday life easier

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jibril_Abdulkadir-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jibril-a-815660238)

Welcome to my GitHub! Everything here is built around a simple goal: **automate repetitive tasks, connect the tools and devices I actually use every day, and keep them running reliably in the background with zero babysitting.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Apple HomeKit](https://img.shields.io/badge/Apple_HomeKit-000000?style=flat-square&logo=apple&logoColor=white)

---

## Featured Projects

### 🏠 Flagship Project: [telus-apple-home](https://github.com/JibrilAbdulkadir14/telus-apple-home)
> *It's really annoying when platforms you use every day aren't integrated, right? I wanted my TELUS SmartHome Security inside Apple Home, and when there wasn't an official way to connect them, I built the integration myself.*

My biggest project to date—turning closed smart-home ecosystems into a native, local-first **Apple Home** experience with encrypted multi-machine sync and automatic failover:
- **Unified Apple Home Control (Zero VMs):** Bridges **15+ TELUS / Qolsys IQ devices** (alarm panel `Stay` / `Away` / `Off`, smart door locks, door/window & motion sensors, smoke/CO detectors, smart thermostat, and doorbell/camera motion alerts) alongside **Sony Bravia TVs** (with custom IRCC remote function tiles), **Dyson** air purifiers, and **Whirlpool Smart Washers & Dryers** directly into iPhone & Mac Apple Home via isolated Child Bridges.
- **One-Command macOS & Windows Setup:** Single-command bootstrap scripts for **macOS** (`launchd` auto-start) and **Windows**—including a custom native Windows OS mDNS bridge (`dnsapi.dll` P/Invoke), `127.0.0.1` localhost-hardened pairing portals, and owner-only filesystem ACLs.
- **Encrypted MacBook ↔ Windows Sync & Standby Valve:** Bidirectional **X25519 + AES-256-GCM** LAN sync keeps devices, pairings, and encrypted vaults mapped across both computers automatically, while the **MacBook-First Standby Valve** runs my **MacBook Pro** as primary when open and seamlessly fails over to my **Windows PC** ~30s after the MacBook sleeps.
- **24/7 Docker Ready:** Includes a one-step **Docker Compose** stack (`Homebridge` + optional `Scrypted` camera profile) and read-only **Python** health & status inspector (`status.py`).

### 🎧 Serverless Podcast Playlist Automation
- **[WTJplaylistsync](https://github.com/JibrilAbdulkadir14/WTJplaylistsync)** · **[general-podcast-automation](https://github.com/JibrilAbdulkadir14/general-podcast-automation)** · **[poli-podcasts](https://github.com/JibrilAbdulkadir14/poli-podcasts)**
  - Cloud-hosted Python + GitHub Actions pipelines running on staggered schedules to add unplayed Spotify podcast episodes, clear finished episodes, remove duplicates, and keep playlists sorted **newest-first**.
  - Coordinated across repositories via a **shared, zero-secret `HTTP 429 Retry-After` cooldown gate**, backed by read-only preflight checks, post-write playlist verification, and offline `unittest` suites.

### 🔄 Automated Media Routing, Collections & Chronological Ordering
- **[movingMediaRouter](https://github.com/JibrilAbdulkadir14/movingMediaRouter)**
  - 100% cloud-hosted Python + `Telethon` GitHub Actions router running every 4 hours (`America/Edmonton`, DST-aware) to forward new photos and videos across **82 mapped Discord channels** into matching **Telegram forum topics** (up to 2 GB per file) with encrypted per-channel state cursors so historical uploads are never duplicated.
- **[youtubers-auto-saver](https://github.com/JibrilAbdulkadir14/youtubers-auto-saver)** · **[wtj-collections](https://github.com/JibrilAbdulkadir14/wtj-collections)** · **[british-and-running-collection](https://github.com/JibrilAbdulkadir14/british-and-running-collection)**
  - Coordinated Python + GitHub Actions collection pipelines that scan historical and incremental creator feeds with persistent per-page catalog caching, deduplicate collaborative posts, and save missing items oldest-first by publication timestamp for strict **newest-to-oldest** display order—protected by staggered schedules, per-run page budgets, and a unified **12-hour cross-repo `HTTP 429` cooldown**.

### 🎬 Computer Vision & Broadcast Archiving
- **[breaking-points-appearance-archive](https://github.com/JibrilAbdulkadir14/breaking-points-appearance-archive)** *(Private)*
  - Automated Python broadcast-playlist archiver combining **OpenCV YuNet + SFace ONNX** 128-D facial recognition, **`pytesseract` lower-third OCR**, and **`yt-dlp` + `FFmpeg`** partial stream sampling with strict per-broadcast-date deduplication.

---

## How I Build

- **Set-and-Forget Reliability:** Staggered cron schedules, automatic service recovery, and cross-device handoffs so automations stay invisible once deployed.
- **Safety & Rate-Limit First:** Dry-run previews, read-only health checks, automatic `429` cooldown gates, and offline test suites before touching live APIs.
- **Cross-Platform Workflow:** Daily driver across **Windows**, **macOS**, **iOS**, and **Linux / GitHub Actions**.
