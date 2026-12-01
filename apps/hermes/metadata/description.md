# Hermes Agent

[Hermes Agent](https://hermes-agent.nousresearch.com/) is Nous Research's
self-hosted AI agent. It keeps conversations, memory, skills, and scheduled
jobs in a local data directory, and can be reached through its web dashboard or
from messaging platforms such as Telegram.

This app runs the gateway and the web dashboard in a single container. The
dashboard listens on port 9119 and is published through your Runtipi domain;
the gateway's OpenAI-compatible API stays internal.

## Features

- **Web dashboard**: Configure providers, sessions, skills, and messaging
- **Telegram gateway**: Chat with the agent from Telegram, restricted to an allowlist
- **Persistent state**: Sessions, memories, skills, and credentials survive restarts and image updates
- **Basic auth**: The dashboard is protected by the username and password entered at install time

## Setup

1. Install the app and fill in the dashboard username, password, Telegram bot
   token, and allowed Telegram user IDs.
2. Enable **Expose app** and set the app's hostname (e.g. `hermes.example.com`).
3. Open the domain and sign in with the dashboard credentials.
4. Add a model provider API key in the dashboard (for example OpenRouter) before
   sending the agent its first message.

To create a Telegram bot, message
[@BotFather](https://t.me/BotFather), copy the token into the install form, and
put your numeric Telegram user ID in the allowlist. Leave the allowlist narrow:
any listed user can talk to the agent.

## Volumes

| Volume | Purpose |
|--------|---------|
| `/opt/data` | All Hermes state: `.env`, `config.yaml`, sessions, memories, skills, logs |

## Notes

- The image is pinned to the `v0.23.5` release; bump `version` in `config.json`
  and the image tag in the compose file together when updating.
- The container runs with `HERMES_UID`/`HERMES_GID` 1000 so the data directory
  stays owned by the normal host user.
- If dashboard login cookies misbehave behind Traefik, add the Traefik network
  to `dashboard.trusted_proxies` in `app-data/extra-store/hermes/data/config.yaml`
  (`172.18.0.0/16` on a default Runtipi install) and restart the app.
