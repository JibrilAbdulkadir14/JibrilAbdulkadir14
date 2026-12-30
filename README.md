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
> *It's really annoying when platforms you use every day aren't integrated, right? I wanted my TELUS SmartHome Security, cameras, and home appliances inside Apple Home, and when there wasn't an official way to connect them, I built the integration myself.*

My biggest project to date—turning closed smart-home ecosystems into a native, local-first **Apple Home** experience with encrypted multi-machine sync, automatic failover, and turnkey 24/7 NAS deployment:
- **Unified Apple Home Ecosystem (Zero VMs):** Bridges **15+ TELUS / Qolsys IQ devices** (alarm panel `Stay` / `Away` / `Off`, smart locks, garage doors, door/window & motion sensors, smoke/CO detectors, and smart thermostat) alongside **Live TELUS Outdoor Cameras & Doorbell** (`ADC-V723`, `ADC-V722W`, `ADC-VDB105`), **Sony Bravia TVs** (with IRCC & HDMI-CEC TELUS Optik remote controls), **Dyson** air purifiers, **Whirlpool Smart Washers & Dryers**, and a **Peloton Smart Bike** directly into iPhone, Mac & Apple TV via isolated Child Bridges.
- **Zero-Disk Live Camera Streaming:** Custom in-memory **Janus WebRTC (`werift`) + WebSocket media proxy + `FFmpeg` HomeKit SRTP** pipeline streams live outdoor camera feeds and Doorbell Picture-in-Picture popups directly into Apple Home using the single existing TELUS session—writing **0 bytes** to local storage while preserving TELUS Cloud motion clips.
- **Custom Smart Appliance Child Bridges:** Bundled **Whirlpool Laundry** (`6th Sense` + `AWS IoT` SigV4 MQTT with live countdown & cycle-complete alerts), **Peloton Bike** (`Auth0 PKCE` with AES-256-GCM vault & automatic Dyson post-ride cooldown hold), and **Dyson** (1-click OTP + local MQTT IP auto-discovery), all bound strictly to `127.0.0.1` with owner-only filesystem ACLs.
- **Encrypted MacBook ↔ Windows ↔ NAS Sync & Standby Valve:** Bidirectional **X25519 + AES-256-GCM** LAN sync maps devices, pairings, and encrypted vaults across machines automatically, while the **MacBook-First Standby Valve** seamlessly fails over between **MacBook Pro** and **Windows** alongside a read-only **Python** health inspector (`status.py`).
- **Next Up (Roadmap) — 24/7 Always-On NAS & Apple Home Hub Sharing:** Migrating the active bridge onto a dedicated low-power (~10–15W) **NAS / Home Server** (`UGREEN NASync DXP2800` / `Synology DS224+` or silent `Intel N100`) via `docker-compose.yml` + `nas-startup.sh` so **both my MacBook Pro and Windows PC can stay asleep 24/7**, paired with an **Apple Home Hub** (**HomePod mini 2**, **HomePod**, or **Apple HomeView**) to unlock multi-user family/friend sharing, remote 5G access, and whole-home automations.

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
- **Safety, Security & Rate-Limit First:** Dry-run previews, read-only health checks, automatic `429` cooldown gates, and offline test suites before touching live APIs. 256 AES Encryption SHA (Post Quantum Computing Encryption) Multiple Layers of Hardening and Security
- **Cross-Platform Workflow:** Daily driver across **Windows**, **macOS**, **iOS**, and **Linux / Docker / GitHub Actions**.
