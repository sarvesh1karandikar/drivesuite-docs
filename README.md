# DriveSuite — Architecture & Specification

## The Uber Goal

DriveSuite is a self-hosted home media data center controlled entirely through natural language
conversation. A single chat message — "I want to watch Cowboy Bebop season 1" — triggers a full
pipeline: content discovery, organized download, and delivery to Jellyfin for instant streaming.

No command memorization. No manual folder organization. No dashboards. Just conversation.

## Architecture Layers

```
┌──────────────────────────────────────────────────────────┐
│ LAYER 4 — CHANNELS                                       │
│ Telegram bot (aiogram 3) — the only interface needed     │
├──────────────────────────────────────────────────────────┤
│ LAYER 3 — AGENT BRAIN                                    │
│ Python agent: LLM (DeepSeek Pro) + State Machine         │
│ • Plans before acting                                    │
│ • Intent Preview pattern — user confirms every download  │
│ • State machine gates all destructive actions            │
├──────────────────────────────────────────────────────────┤
│ LAYER 2 — MCP TOOL GATEWAY                               │
│ mcp-arr: 17 Docker containers exposing 290 tools          │
│ Sonarr, Radarr, Prowlarr, Jellyfin, qBittorrent, MeTube, │
│ Calibre-web, SearXNG, FlareSolverr                        │
├──────────────────────────────────────────────────────────┤
│ LAYER 1 — INFRASTRUCTURE                                 │
│ Docker + NordVPN + Tailscale + nginx + Conky              │
│ Ubuntu 26.04, PM2 process management, auto-start          │
└──────────────────────────────────────────────────────────┘
```

## Features

### Media Management
- **Movies:** natural language search, browse results with posters, add to Radarr, download
- **TV Shows:** add series, browse seasons/episodes, download specific episodes or full seasons
- **Anime:** fully supported via Nyaa torrent indexer
- **YouTube:** paste a link, get the video file locally
- **Books/Manga:** browse Calibre-web library, download EPUB/PDF/MOBI

### Download Safety (Intent Preview Pattern)
- Every download requires explicit user confirmation — tap a button or type "yes"
- Plan shown before execution: what, size estimate, Jellyfin destination
- Cancel at any point
- No auto-download-all — user selects exactly what to download

### Conversation (State Machine)
| State | Behavior |
|---|---|
| IDLE | Free chat, general questions |
| BROWSING | Searching content, showing options. Read-only tools. |
| AWAITING_CONFIRMATION | Plan shown. Waiting for user to Confirm or Cancel. |
| DOWNLOADING | Confirmed. Downloads in progress. Status updates. |
| DONE | All complete. Transitions back to IDLE. |

### Organization
- Jellyfin auto-detects new content in organized folders
- Movies: `~/media/movies/Movie Name (Year)/`
- TV: `~/media/tv/Show Name/Season XX/`
- Downloads: accessible via nginx file server at `files.sarveshk.dev/downloads`

### Access
- **Home WiFi:** `http://jellyfin.sarveshk.dev` (no port)
- **Anywhere:** Tailscale mesh VPN with MagicDNS
- **Jellyfin app:** native iOS/iPadOS client
- **Telegram bot:** `t.me/Drive_Suite_Bot`

### Monitoring
- Conky desktop widget: Docker container status, system stats, quick links
- Dozzle web dashboard: `:8084` — live container logs

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Channels | `aiogram` 3.x | Production async Telegram framework |
| LLM | DeepSeek V4 Pro via Anthropic SDK | `/anthropic` endpoint, tool use, thinking |
| Agent | Custom Python state machine | 50 lines, SQLite-backed, never breaks |
| Tools | mcp-arr (17 Docker containers) | 290 pre-built tools, zero code |
| Reverse proxy | nginx (Alpine Docker) | Serves Jellyfin + downloads on port 80 |
| VPN | NordVPN (bubuntux/nordvpn) | Kill switch, iptables-enforced |
| Mesh | Tailscale | Fixed IP, MagicDNS, HTTPS certs |
| Desktop | Conky + Dozzle | Native Linux widget + web log viewer |
| Process | PM2 + systemd | Auto-start, auto-restart, watchdog |
| Downloads | qBittorrent + MeTube (yt-dlp) | Torrents + YouTube |
| Indexers | Prowlarr → Nyaa, TPB, YTS, EZTV | Torrent search |
| Media server | Jellyfin | iOS app, web UI, direct play |
| Books | Calibre-web | EPUB/PDF/MOBI web reader |
| Search | SearXNG (self-hosted) | Private, no tracking |

## Repo Structure

```
github.com/drivesuite/
├── drivesuite-infra/
│   ├── docker-compose.yml          (all 17 services)
│   ├── nginx-fileserver.conf       (reverse proxy config)
│   ├── searxng-settings.yml        (search engine config)
│   ├── pm2.config.cjs              (process management)
│   ├── start-all.sh                (one-click startup)
│   ├── tailscale-watchdog.sh       (auto-reconnect)
│   └── conky/                      (desktop widget configs)
│
├── drivesuite-agent/
│   ├── bot/
│   │   ├── main.py                 (aiogram dispatcher)
│   │   ├── state_machine.py        (SQLite state tracker)
│   │   ├── agent.py                (LLM + tool definitions)
│   │   ├── tools.py                (MCP client for mcp-arr)
│   │   └── handlers.py             (message + callback handlers)
│   ├── requirements.txt
│   └── .env.example
│
└── drivesuite-docs/
    ├── README.md                   (this document)
    ├── ARCHITECTURE.md             (detailed architecture)
    ├── SETUP.md                    (step-by-step setup guide)
    └── API.md                      (MCP tool catalog)
```

## Key Design Principles

1. **No download without confirmation** — Intent Preview pattern gates every destructive action
2. **LLM decides, State Machine controls** — three-layer architecture prevents runaway agents
3. **MCP for tool discovery** — adding a new service is a Docker container, not a code change
4. **Self-hosted, private** — everything runs locally, encrypted via Tailscale/WireGuard
5. **One chat interface** — Telegram is the only interaction surface; no dashboards needed

## Proven Patterns Used

1. **Intent Preview** — show plan before irreversible action. User must confirm. (Smashing Magazine, 2026)
2. **State Machine** — explicit states (IDLE→BROWSING→AWAITING_CONFIRMATION→DOWNLOADING→DONE), never free-form LLM loops. (Koder, 2025)
3. **Three-Layer Architecture** — LLM decides, State Machine controls, Tools execute. (Agentic Systems Design, 2025)

## Success Metrics

- User can request any movie/show/anime via natural language
- Downloads are confirmed before starting — no disk floods
- Content auto-organizes into Jellyfin for streaming
- System auto-starts on boot and auto-recovers from failures
- Adding a new arr service requires zero code changes (just a Docker container)
