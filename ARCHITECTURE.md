# DriveSuite Architecture

## Overview

DriveSuite uses a 4-layer architecture. Each layer is independent — layers below provide
interfaces, layers above consume them. No layer depends on implementation details of
another.

## Layer 1: Infrastructure

### Components
| Component | Purpose | Technology |
|---|---|---|
| Docker Engine | Container runtime | Docker 29+ |
| NordVPN | Torrent privacy (kill switch) | bubuntux/nordvpn |
| Tailscale | Mesh VPN, fixed IP, HTTPS | Tailscale (free tier) |
| nginx | Reverse proxy, static file server | nginx:alpine |
| PM2 | Process management | pm2 (global) |
| systemd | Boot auto-start | Built-in |
| Conky | Desktop monitoring widget | conky-all |
| Dozzle | Docker log viewer | amir20/dozzle |
| Ubuntu | Host OS | Ubuntu 26.04 LTS |

### Networking
```
Internet → nginx:80 → Jellyfin:8096, Calibre:8083, Downloads
         → qBittorrent → NordVPN container (all torrent traffic)
         → Tailscale → mesh VPN → iPhone/iPad
         → SearXNG:8888 (internal only)
```

### Storage
```
~/media/
├── downloads/     ← qBittorrent + MeTube output
├── movies/        ← Radarr organized
├── tv/            ← Sonarr organized
├── books/         ← Calibre-web library
├── music/         ← Lidarr (future)
└── chroma-data/   ← ChromaDB (future)
```

## Layer 2: MCP Tool Gateway

### Concept
Model Context Protocol (MCP) standardizes how LLMs discover and call tools. Each Docker
service exposes its API via an MCP server. The agent discovers tools automatically —
no manual schema writing.

### Tool Servers (mcp-arr)
| MCP Server | Service | Tools |
|---|---|---|
| mcp-sonarr | Sonarr (TV) | 28 |
| mcp-radarr | Radarr (Movies) | 24 |
| mcp-prowlarr | Prowlarr (Indexers) | 22 |
| mcp-jellyfin | Jellyfin (Media) | 14 |
| mcp-qbittorrent | qBittorrent | 9 |
| mcp-tmdb | TMDB + SearXNG | 27 |
| mcp-mal | MyAnimeList | 14 |
| **Total** | | **~138 tools** |

### Adding a New Service
```yaml
# docker-compose.yml — add one service block
mcp-readarr:
  image: marcosviniciusi/mcp-readarr:latest
  environment:
    - READARR_URL=http://readarr:8787
    - READARR_API_KEY=${READARR_API_KEY}
```

Zero agent code changes. The MCP client auto-discovers the new tools.

## Layer 3: Agent Brain

### Components
```
agent.py ───────── LLM interface, tool definitions, system prompt
state_machine.py ── SQLite-backed per-user conversation state
tools.py ────────── MCP client for mcp-arr servers
handlers.py ─────── Telegram message + callback handlers
```

### Conversation Flow
```
User: "I want Cowboy Bebop season 1 first 5 episodes"

State: IDLE → LLM decides to search → BROWSING
  → mcp-sonarr: search "Cowboy Bebop"
  → Returns 26 episodes in 1 season
  → LLM asks: "All 26, or specific ones?"

User: "First 5"

State: BROWSING → LLM proposes plan → AWAITING_CONFIRMATION
  → Shows plan: S01E01-E05, ~12GB, to Jellyfin → TV → Cowboy Bebop
  → [✅ Confirm] [❌ Cancel]

User: [✅ Confirm]

State: AWAITING_CONFIRMATION → DOWNLOADING
  → mcp-sonarr: trigger episode search for each episode
  → qBittorrent picks up torrents via Nyaa/Prowlarr

State: DOWNLOADING → DONE → IDLE
  → Notify user as each episode completes
```

### State Machine Rules
```
canExecute(tool, state):
  READ-ONLY tools (search, list, browse) → allowed in any state
  DESTRUCTIVE tools (download, delete)   → allowed ONLY in DOWNLOADING state
  CONFIRMATION tools (plan, confirm)      → allowed ONLY in AWAITING_CONFIRMATION state
```

### LLM System Prompt
```
You are DriveSuite, a personal media assistant. You help find and download
movies, TV shows, anime, and videos.

RULES:
1. Before downloading ANYTHING, show the user a plan and wait for confirmation.
2. Include size estimates and the Jellyfin destination path in every plan.
3. Ask clarifying questions when the request is ambiguous.
4. Never assume — if the user says "Cowboy Bebop", ask which season/episodes.
5. After confirmation, execute downloads one at a time and notify on each completion.
```

## Layer 4: Channels

### Telegram Bot (aiogram 3)
- Long-polling (no webhook needed)
- Inline keyboards for Confirm/Cancel, episode selection
- Rich text with Markdown formatting
- File links for completed downloads

### Future Channels (via OpenClaw)
- Discord
- WhatsApp
- Web UI

## Cross-Cutting Concerns

### Security
- NordVPN kill switch: iptables drops all qBittorrent traffic if VPN disconnects
- Tailscale mesh: all inter-device traffic encrypted via WireGuard
- API keys: stored in .env (gitignored), never in code
- MCP servers: internal Docker network only, no exposed ports

### Reliability
- PM2 auto-restarts bot on crash
- systemd auto-starts PM2 on boot
- Tailscale watchdog cron reconnects every 5 minutes if dropped
- Docker `restart: unless-stopped` on all containers

### Monitoring
- Conky desktop widget: live container status, CPU/RAM/disk, network
- Dozzle: live Docker logs via web UI
- PM2 logs: `pm2 logs drivesuite-agent`
