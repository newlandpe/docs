# Discord Linked Roles Bot (`discord-xauth-integration`)

Node.js bot that connects **Discord Linked Roles** to `xauthd`, displaying a player's Minecraft username in their Discord profile Connections section.

- **Repository:** [newlandpe/discord-xauth-integration](https://github.com/newlandpe/discord-xauth-integration)

## Features & Prerequisites

- Node.js `>= 18`
- PostgreSQL database
- Discord Application (OAuth2, Bot Token, Interactions Public Key)
- Running `xauthd` instance with a registered OAuth2 client
- Public HTTPS URL (or Cloudflare Tunnel) for Discord's Interactions endpoint and OAuth2 callback

## Exposed HTTP Routes

| Route | Purpose |
| --- | --- |
| `GET /` | Main status page (`?status=success\|error\|access_denied`) |
| `GET /start` | Initiates Discord OAuth2 linking flow |
| `POST /discord/interactions` | Discord slash command interactions endpoint |
| `GET /discord/callback` | Discord OAuth2 redirect URI |
| `GET /xauth/callback` | `xauthd` OAuth2 redirect URI |

## Setup

```bash
git clone https://github.com/newlandpe/discord-xauth-integration.git
cd discord-xauth-integration
npm install
```

Configure `.env` (based on `.env.example`):

```dotenv
REDIRECT_URI=https://your-bot-domain.com/discord/callback
PORT=3000
DB_HOST=localhost
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_DATABASE=your_db_name
```

Configure `config.json` (based on `config.json.example`) with your Discord credentials and `xauthd` OAuth2 client credentials (`authorizationUrl`, `tokenUrl`, `userinfoUrl`, `redirectUri`, `scopes`).

!!! tip "Cloudflare Tunnel for HTTPS"
    If you do not want to manage reverse-proxy TLS certificates, expose `http://localhost:3000` with `cloudflared tunnel`, then set Discord's **Interaction Endpoint URL** to `https://your-bot-domain.com/discord/interactions` and update `REDIRECT_URI`.

## Maintenance Features

- Built-in interactive CLI for bot management.
- Automated pruning of linked users who leave the Discord guild (`discord.guildId`).
- Metadata refresh across all linked users.
- Retry handling for Discord API rate limits and localized command descriptions (English, Ukrainian).
