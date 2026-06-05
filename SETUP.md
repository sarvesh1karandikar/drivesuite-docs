# DriveSuite Setup Guide

## Prerequisites
- Ubuntu 26.04 (or any modern Linux)
- Docker Engine 29+
- Tailscale account (free)
- Telegram account
- DeepSeek API key
- NordVPN account (for torrent privacy)

## Quick Start

```bash
# 1. Clone the repos
git clone https://github.com/drivesuite/drivesuite-infra.git
git clone https://github.com/drivesuite/drivesuite-agent.git

# 2. Configure environment
cd drivesuite-infra
cp .env.example .env
# Edit .env with your API keys

# 3. Start infrastructure
./start-all.sh

# 4. Start the agent
cd ../drivesuite-agent
pip install -r requirements.txt
python -m bot.main
```

## What gets installed
- 17 Docker containers (Sonarr, Radarr, Jellyfin, etc.)
- Python agent (aiogram + MCP client)
- nginx reverse proxy
- NordVPN tunnel for torrents
- Tailscale mesh VPN
- Conky desktop monitor
