# Density Systems MCP connector

Public setup for the Density Systems MCP connector. An AI client points at the hub, presents an Account Centre API key, and can call the hub tools, including Brain.

The working URL is `https://mcp.densitylabs.tech/mcp`. `mcp.densitysystems.tech` does not resolve yet. Use the densitylabs URL.

The connector checks the username. `densify`, or the email of an active Authentik user, is accepted. The user pastes an accepted Account Centre API key. The door accepts that key's hash. `chat` then talks to Brain. Qwen is up. A short chat returned text on 2026-12-22.

## Tools

| Tool | What it does |
|---|---|
| `hub.ping` | Liveness. Returns ok, the hub name, the time, and the spine. |
| `brain.status` | Whether Brain answers, and whether the single chat slot is busy. |
| `chat` | Sends one user message to Brain. The reply includes the text and an `output_id`. |
| `brain.chat` | Same call as `chat`. |
| `generate` | `kind` is `code`, `image`, or `video`, plus a prompt. Code runs on Brain. The reply includes an `output_id`. |
| `fetch` | Reads a stored output by `output_id`. Text includes the stored reply. |

`GET /outputs/{output_id}` returns the stored bytes. That path requires the same key as `/mcp`.

The human pages on the host (`/`, `/chat`, `/settings`) explain the door. They do not take a key, and they are not a second chat.

## Key

Sign in at [densitysystems.tech](https://densitysystems.tech), open Account Centre, then Connections, and create an API key. Paste the whole key. A stored secret on that page is not the key.

The door checks the key and does not store it. An OAuth connection then keeps its own access token.

## Grok and Claude

Add a custom connector (remote MCP).

| Field | Value |
|---|---|
| Server URL | `https://mcp.densitylabs.tech/mcp` |
| Client ID | `densify`, or the email of an active Authentik user |
| Client secret | Leave empty |
| Authorization endpoint | `https://mcp.densitylabs.tech/authorize` |
| Token endpoint | `https://mcp.densitylabs.tech/token` |
| Scope | `mcp` |
| Token auth method | none (PKCE only) |

The app opens the authorize page. Paste the Account Centre API key there. There is no second factor.

Claude returns to `https://claude.ai/api/mcp/auth_callback`. Grok returns to `https://grok.com/connectors-oauth-exchange-code`.

Clients that read discovery can use `https://mcp.densitylabs.tech/.well-known/oauth-authorization-server`.

## API clients

Cursor, Claude Code, and other clients that send a header can use the API key directly.

```json
{
  "mcpServers": {
    "density-systems": {
      "url": "https://mcp.densitylabs.tech/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_ACCOUNT_CENTRE_API_KEY>"
      }
    }
  }
}
```

## CLI

Copy `cli/density-brain` onto your PATH. Config is `~/.config/density-brain/config`, mode `0600`:

```
url=https://mcp.densitylabs.tech/mcp
key=
```

Paste the Account Centre key on the `key=` line. Then:

```
density-brain ping
density-brain chat notes.txt
```

`chat` writes `notes.txt.reply` beside the file. Run it from a directory on the volume you have already opened. The CLI does not unlock a disk.

## Try it

Ask the client to call `hub.ping`, then `chat` with a short message. `hub.ping` returns the hub name and spine `r7.6`. `chat` returns the reply text and an `output_id`. `fetch` reads that id back.

A missing or rejected key is 401. If the hub path is down, the call is 502.

## Status

- Door: `https://mcp.densitylabs.tech/mcp`
- Auth: Account Centre API key, or OAuth with PKCE, client id `densify`, no second factor
- Tools: `hub.ping`, `brain.status`, `chat`, `brain.chat`, `generate`, `fetch`
- Brain: Qwen is answering `chat`
- `mcp.densitysystems.tech`: not in DNS yet

---

*Density Systems — Density or bust.*
