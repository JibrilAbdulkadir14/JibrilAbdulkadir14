# Hi, I'm Jibril Abdulkadir 👋

**Application Support Analyst** · Building practical, security-hardened automations that make everyday life easier

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jibril_Abdulkadir-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jibril-a-815660238)

Welcome to my GitHub! Everything here is built around a simple goal: **automate repetitive tasks, connect the tools and devices I actually use every day, lock them down with defense-in-depth security, and keep them running reliably in the background with zero babysitting.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Apple HomeKit](https://img.shields.io/badge/Apple_HomeKit-000000?style=flat-square&logo=apple&logoColor=white)
![AES-256-GCM Security](https://img.shields.io/badge/Security-AES--256--GCM_%C2%B7_Hardened-0F766E?style=flat-square)

---

## Featured Projects

### 🏠 Flagship Project: [telus-apple-home](https://github.com/JibrilAbdulkadir14/telus-apple-home)
> *It's really annoying when platforms you use every day aren't integrated, right? I wanted my TELUS SmartHome Security, cameras, computers, and home appliances inside Apple Home, and when there wasn't an official way to connect them, I built the integration myself.*

My biggest project to date—turning closed smart-home ecosystems into a native, local-first **Apple Home** experience with encrypted multi-machine sync, automatic failover, and turnkey 24/7 NAS deployment:
- **Unified Apple Home Ecosystem (Zero VMs):** Bridges **15+ TELUS / Qolsys IQ devices** (alarm panel `Stay` / `Away` / `Off`, smart locks, garage doors, door/window & motion sensors, smoke/CO detectors, and smart thermostat) alongside **Live TELUS Outdoor Cameras & Doorbell** (`ADC-V723`, `ADC-V722W`, `ADC-VDB750` native WebRTC + `ADC-VDB105` chime/snapshot fallback), **Sony Bravia TVs** (with IRCC & HDMI-CEC TELUS Optik remote controls), **Dyson** air purifiers, **Whirlpool Smart Washers & Dryers**, **Peloton Smart Bike + Entertainment**, and **MacBook Pro & Windows PC** tiles directly into iPhone, Mac & Apple TV via isolated Child Bridges.
- **Peloton Touchscreen Entertainment & Live Screen (Pure-Node Wireless ADB):** Custom pure-Node.js Android ADB-over-TCP client + `FFmpeg` HomeKit SRTP streamer inside the Peloton Child Bridge exposing **1-tap Netflix, Disney+, YouTube & Peloton Home command tiles**, iPhone Control Center Remote D-Pad/Volume controls, **Live Peloton Screen** viewing in Apple Home (zero disk writes), and `Auth0 PKCE` active ride detection with automatic Dyson post-ride cooldown hold.
- **MacBook Pro & Windows PC HomeKit Tiles:** Isolated **Computers Bridge** auto-discovering LAN IPs and MAC addresses across Standby Valve, LAN Sync & ARP to expose live Awake/Asleep switches, Occupancy Sensors, **Wake-on-LAN**, and safe Lock/Sleep controls.
- **Zero-Disk Live Camera Streaming:** Custom in-memory **Janus WebRTC (`werift`) + WebSocket media proxy + `FFmpeg` HomeKit SRTP** pipeline streams live outdoor camera and `ADC-VDB750` Doorbell Picture-in-Picture feeds directly into Apple Home using the single existing TELUS session—writing **0 bytes** to local storage while preserving TELUS Cloud motion clips.
- **Encrypted MacBook ↔ Windows ↔ NAS Sync & Standby Valve:** Bidirectional **X25519 + AES-256-GCM** LAN sync maps devices, pairings, and encrypted vaults (Whirlpool, Peloton Cloud & RSA-2048 Wireless ADB keys) across machines automatically, while the **MacBook-First Standby Valve** seamlessly fails over between **MacBook Pro** and **Windows** alongside a read-only **Python** health inspector (`status.py`).
- **Next Up (Roadmap) — 24/7 Always-On NAS & Apple Home Hub Sharing:** Migrating the active bridge onto a dedicated low-power (~10–15W) **NAS / Home Server** (`UGREEN NASync DXP2800` / `Synology DS224+` or silent `Intel N100`) via `docker-compose.yml` + `nas-startup.sh` so **both my MacBook Pro and Windows PC can stay asleep 24/7**, paired with an **Apple Home Hub** (**HomePod mini 2**, **HomePod**, or **Apple HomeView**) to unlock multi-user family/friend sharing, remote 5G access, and whole-home automations.

### 🧺 Open-Source Homebridge Plugin: [homebridge-whirlpool-laundry](https://github.com/JibrilAbdulkadir14/homebridge-whirlpool-laundry)
[![npm](https://img.shields.io/npm/v/homebridge-whirlpool-laundry?style=flat-square&logo=npm)](https://www.npmjs.com/package/homebridge-whirlpool-laundry)
[![certified-by-homebridge](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/homebridge/plugins/latest/assets/badges/homebridge-whirlpool-laundry.json&style=flat-square)](https://github.com/homebridge/plugins/issues/1569)

- Published to **npm** as a standalone, zero-configuration-boilerplate Homebridge dynamic platform plugin for **Whirlpool**, **Maytag**, and **KitchenAid** smart Wi-Fi Washers & Dryers across North America and Europe—supporting both **6th Sense Cloud** and **AWS IoT MQTT WebSockets (SigV4)**.
- Exposes live cycle **Remaining Duration** countdown timers, **Door Open/Closed** Contact Sensors, **Cycle Complete** iPhone/Apple Watch alert sensors, and **Dryer Drum Light** controls, backed by an **AES-256-GCM** local credential vault, Homebridge UI settings schema, and **48/48 passing** automated [Certified by Homebridge](https://github.com/homebridge/plugins/issues/1569) checks.

### 🎧 Serverless Podcast Playlist Automation
- **[WTJplaylistsync](https://github.com/JibrilAbdulkadir14/WTJplaylistsync)** · **[general-podcast-automation](https://github.com/JibrilAbdulkadir14/general-podcast-automation)** · **[poli-podcasts](https://github.com/JibrilAbdulkadir14/poli-podcasts)**
  - Cloud-hosted Python + GitHub Actions pipelines running on staggered schedules to add unplayed Spotify podcast episodes, clear finished episodes, remove duplicates, and keep playlists sorted **newest-first**.
  - Coordinated across repositories via a **shared, zero-secret `HTTP 429 Retry-After` cooldown gate**, backed by read-only preflight checks, post-write playlist verification, and offline `unittest` suites.

### 🔄 Automated Media Routing, Collections & Chronological Ordering
- **[movingMediaRouter](https://github.com/JibrilAbdulkadir14/movingMediaRouter)**
  - 100% cloud-hosted Python + `Telethon` GitHub Actions router running every 4 hours (`America/Edmonton`, DST-aware) to forward new photos and videos across **82 mapped Discord channels** into matching **Telegram forum topics** (up to 2 GB per file) with encrypted per-channel state cursors so historical uploads are never duplicated.
- **[youtubers-auto-saver](https://github.com/JibrilAbdulkadir14/youtubers-auto-saver)** · **[wtj-collections](https://github.com/JibrilAbdulkadir14/wtj-collections)** · **[british-and-running-collection](https://github.com/JibrilAbdulkadir14/british-and-running-collection)**
  - Coordinated Python + GitHub Actions collection pipelines with multi-tier collection discovery (GraphQL, mobile API, and pinned collection-ID fallback) that scan historical and incremental creator feeds with persistent per-page catalog caching, deduplicate collaborative posts, and save missing items oldest-first by publication timestamp for strict **newest-to-oldest** display order—protected by staggered schedules, per-run page budgets, and a unified **12-hour cross-repo `HTTP 429` cooldown**.

### 🎬 Computer Vision & Broadcast Archiving
- **[breaking-points-appearance-archive](https://github.com/JibrilAbdulkadir14/breaking-points-appearance-archive)** *(Private)*
  - Automated Python broadcast-playlist archiver combining **OpenCV YuNet + SFace ONNX** 128-D facial recognition, **`pytesseract` lower-third OCR**, and **`yt-dlp` + `FFmpeg`** partial stream sampling with strict per-broadcast-date deduplication.

---

## 🔐 Security & Defense-in-Depth Architecture

Because these projects connect real home security panels, cameras, smart locks, and personal accounts, security is built into every layer rather than bolted on afterward:

- **Authenticated Encryption at Rest (`AES-256-GCM` Vaults):** Custom credential vaults (Whirlpool `6th Sense` / `AWS IoT` sessions, Peloton `Auth0 PKCE` tokens, `RSA-2048` Android ADB keys, and `movingMediaRouter` state cursors) encrypt sensitive payloads at rest with **256-bit AES-256-GCM** (unique 96-bit random IVs + 128-bit integrity tags) written atomically via `0600` temp-file swaps—quantum-resistant symmetric key strength (`256-bit` AES + `SHA-256` / `HMAC-SHA256`) with zero plaintext secrets in repository code.
- **Forward-Secret LAN Cryptography (`X25519 + HKDF-SHA256 + AES-256-GCM`):** Cross-device synchronization (`MacBook ↔ Windows ↔ NAS`) requires mutual challenge-response authentication, ephemeral **X25519 ECDH** key exchange, **HKDF-SHA256** directional session keys, **AES-256-GCM** encrypted frames, nonce replay protection, per-IP brute-force rate limiting, and a strict data-only allowlist that blocks symlinks, path traversal, and executable/script extensions.
- **Loopback-Only Portals & CSRF / DNS-Rebinding Guards (`127.0.0.1`):** Local management dashboards and guided pairing UIs bind exclusively to `127.0.0.1` and enforce loopback `Host`, `Origin`, `Content-Security-Policy`, and `X-Frame-Options: DENY` headers—ensuring no other phone, laptop, or guest on Wi-Fi can reach local pairing or admin endpoints.
- **Least-Privilege OS ACLs, Firewall Isolation & RAM-Only Media:** Automated installers lock runtime folders with owner-only Windows NTFS ACLs (`icacls /inheritance:r`) and POSIX `umask 077` (`chmod 700/600`), restrict LAN firewall rules strictly to encrypted HomeKit HAP (`ChaCha20-Poly1305` / `SRTP`) and sync ports, and pipe live WebRTC/ADB camera streams purely in RAM over loopback UDP (`0` bytes written to disk).
- **Automated Secret Redaction, CI Privacy Gates & Supply-Chain Audits:** Runtime log sanitizers strip `Bearer`/`Basic` tokens and credentials before any log line is emitted; automated test suites scan every tracked file to prevent accidental commits of emails, IPs, MACs, or tokens; npm packages ship with **2FA + `0` dependency vulnerabilities (`npm audit`)**; and cloud pipelines isolate credentials exclusively inside **GitHub Encrypted Secrets**.

---

## How I Build

- **Set-and-Forget Reliability:** Staggered cron schedules, automatic service recovery, and cross-device handoffs so automations stay invisible once deployed.
- **Security-By-Default & Multi-Layer Hardening:** Every project is engineered assuming hostile networks and untrusted inputs—combining **256-bit AES-GCM** authenticated encryption at rest, **SHA-256 / HKDF-SHA256 / HMAC-SHA256** integrity & request signing (Grover-resistant 256-bit symmetric strength), ephemeral **X25519 ECDH** forward secrecy in transit, strict **`127.0.0.1` loopback** isolation with `Host`/`Origin`/CSRF guards, owner-only OS filesystem ACLs (`icacls` / `chmod 600`), RAM-only zero-disk media pipelines, runtime token redaction, and automated CI scanners that block any personal data, secrets, or vulnerable dependencies (`npm audit`) before code ever ships.
- **Safety, Rate-Limit & Preflight Discipline:** Dry-run previews, read-only health inspectors (`status.py`), shared cross-repo `HTTP 429 Retry-After` cooldown gates, and offline test suites before touching live APIs.
- **Cross-Platform Workflow:** Daily driver across **Windows**, **macOS**, **iOS**, and **Linux / Docker / GitHub Actions**.
