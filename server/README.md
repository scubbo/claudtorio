# Claudtorio Server

Factorio 2.0+ headless server with RCON enabled, running in Docker.

## Setup

1. Optionally copy `.env.example` to `.env` to customize ports:
   ```bash
   cp .env.example .env
   ```

2. Optionally set a custom RCON password (auto-generated if omitted):
   ```bash
   mkdir -p data/config
   echo "your-password" > data/config/rconpw
   ```

3. Start the server:
   ```bash
   docker compose up -d
   ```

4. If you didn't set a custom password, retrieve the auto-generated one:
   ```bash
   cat data/config/rconpw
   ```

The server generates a new save on first run and loads the latest save on subsequent runs.

## Ports

| Port  | Protocol | Purpose |
|-------|----------|---------|
| 34197 | UDP      | Game    |
| 27015 | TCP      | RCON    |

## Connecting

- **As a player/spectator**: Connect your Factorio client to `<server-ip>:34197`
- **Via RCON**: Use `factorio-rcon-py` or any RCON client to connect to `<server-ip>:27015`

## Mods

The `mods/` directory is mounted into the container. Place mod folders here and restart the server.

## Data

Server data (saves, config) is stored in `data/` which is gitignored.
