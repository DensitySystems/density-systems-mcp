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

Copy `cli/density-brain` and `cli/density-files` onto your PATH.

Brain config is `~/.config/density-brain/config`, mode `0600`:

```
url=https://mcp.densitylabs.tech/mcp
key=
```

Paste the Account Centre key on the `key=` line. Any other mode is refused.

```
density-brain ping
density-brain chat notes.txt
density-brain edit notes.txt "Say what to change"
density-brain ask notes.txt "Summarize this"
```

`chat` and `ask` write `notes.txt.reply`. They do not change `notes.txt`. Run them from a directory on the volume you have already opened.

Files config is `~/.config/density-brain/files`, mode `0600`, with `token=` and `library=`. The host stays `https://files.densitylabs.tech`.

```
density-files check /path/to/open/volume
density-files pull /path/to/open/volume
```

`check` prints `open` only when that path is a mount. `pull` copies that one library onto it through the library API. It does not unlock a disk and it does not make a public share link.

## Try it

Ask the client to call `hub.ping`, then `chat` with a short message. `hub.ping` returns the hub name and spine `r7.6`. `chat` returns the reply text and an `output_id`. `fetch` reads that id back.

A missing or rejected key is 401. If the hub path is down, the call is 502.

## Operating the hub

This part is for the agents that repair and extend the hub (Grok first). It names roles, units, paths and ports. It holds no secret and no internal address. Secrets are named by their Account Centre entry. Lab docs on ws0 carry the full detail: `~/agentic/lab/density-labs/nodes/mcp.md`, `services/mcp-hub.md`, `services/mcp-edge.md`, and `work/mcp-brain-down.md`.

Every restart, deploy or edit on a lab host needs Jonathan's yes first. Read-only checks do not.

### Box

| Item | Value |
|---|---|
| Hardware | HP desktop, Intel i5-3470, 16 GB RAM, 1 TB HDD |
| OS | Debian 13 (trixie), kernel 6.12 |
| Hostname | `mcp`. ws0 SSH alias `mcp-hub`, user `densify` (in `sudo` and `docker`) |
| Sudo | Password in Account Centre entry `densify` |
| Network | Switch port tagged for VLANs 10, 20 and 42. The hub binds only its static VLAN 42 address (NetworkManager connection `vlan42`, `eno1.42`, no gateway). The address lives in the lab IP scheme (§13). Read it live: `ssh mcp-hub 'ip -4 -o addr show eno1.42'` |

Nothing routes VLAN 42 yet, so the hub answers only on the box itself. ws0 reaches it through an SSH forward.

### Call path and ports

```
client
  → https://mcp.densitylabs.tech (Cloudflare tunnel)
  → Public: nginx site "mcp", port 80
  → Public: mcp-edge (the door), loopback 8870
  → Public loopback 18770  ← ws0 mcp-hub-publish (ssh -R)
  → ws0 loopback 18771     ← ws0 mcp-hub-forward (ssh -L)
  → mcp box: mcp-hub, VLAN 42 address, port 8770
  → mcp box loopback 18081 ← mcp-hub-brain-forward (ssh -L)
  → Core-C loopback 8081: llama-server, model brain-qwen36-35b-a3b-q4km
```

| Port | Where | What |
|---|---|---|
| 8770 | mcp box, VLAN 42 address only | Hub |
| 443 | `mcp.densitylabs.tech` via the tunnel | Public door |
| 8870 | Public loopback | `mcp-edge` |
| 18770 / 18771 | Public / ws0 loopback | Hub hop through ws0 |
| 8871 | Public, ws0 and Core-A loopback | Key-check hop to Core-A |
| 18081 → 8081 | mcp box → Core-C loopback | Brain |
| 18188 → 8188 | mcp box → Core-C loopback | ComfyUI, for `generate kind=image` |
| 6379 | mcp box loopback | Valkey cache, no persistence |

ws0 is in the path. If ws0 is down, the door returns 502.

### Units and restarts

| Host | Unit | Restart |
|---|---|---|
| mcp box | `mcp-hub.service` (system) | `ssh mcp-hub 'sudo systemctl restart mcp-hub'` |
| mcp box | `mcp-hub-brain-forward.service` (system, runs as `densify`) | `ssh mcp-hub 'sudo systemctl restart mcp-hub-brain-forward'` |
| Public | `mcp-edge.service` (system) | `ssh public-vlan 'sudo systemctl restart mcp-edge'` |
| ws0 | user units `mcp-hub-forward`, `mcp-hub-publish`, `mcp-verify-forward`, `mcp-verify-publish`, `mcp-verify-hub` | `systemctl --user restart mcp-hub-forward mcp-hub-publish` |
| Core-C | user unit `brain-engine` (`Restart=no`; it does not start itself after a reboot) | `ssh core-c 'systemctl --user start brain-engine'` |

`lab-mcp.service` on ws0 also uses port 8770, on ws0 loopback. It is a different service.

### Files on the mcp box

```
/opt/mcp/
  compose.yml              same layout as Compose; systemd runs the hub, not Compose
  hub/
    server.py              the live hub (Python stdlib HTTP server)
    image-workflow.json    ComfyUI workflow for generate kind=image
    server.py.bak-YYYYMMDD backup taken before an edit; keep doing this
/etc/systemd/system/mcp-hub.service
/etc/systemd/system/mcp-hub.service.d/10-vlan42-bind.conf   HUB_BIND, Restart=always
/etc/systemd/system/mcp-hub.service.d/20-image-timeout.conf IMAGE_TIMEOUT_S=600
/etc/systemd/system/mcp-hub-brain-forward.service
/etc/ssh/ssh_config.d/brain.conf   the core-c alias the forward uses (root, 0644)
/var/lib/mcp-hub/outputs/          out_<16 hex>.bin and .json per output
```

Hub settings come from the environment: `HUB_BIND`, `HUB_PORT` (8770), `BRAIN_URL` or `MCP_HUB_BRAIN_URL` (default loopback 18081; a non-loopback URL is refused), `BRAIN_MODEL`, `BRAIN_TIMEOUT_S` (140), `BRAIN_QUEUE_WAIT_S` (30), `COMFY_URL`, `IMAGE_WORKFLOW`, `IMAGE_TIMEOUT_S`, `MCP_HUB_OUTPUT_DIR`.

The door on Public is `/opt/mcp-edge/edge.py` and `/opt/mcp-edge/mcp_oauth.py`. Its environment file is `/etc/mcp-edge/edge.env` (root, 0600; key names `MCP_VERIFY_URL`, `MCP_HUB_URL`, `MCP_EDGE_BIND`, `MCP_EDGE_PORT`, `MCP_OAUTH_FILE`). Issued tokens are in `/etc/mcp-edge/issued.json`.

The live files are the source of truth. The ws0 checkout `~/agentic/projects/mcp-hub` is behind the live hub, and the door has no git copy. Diff before you edit, back up first, and copy the result back.

### How auth works

The door accepts three bearer shapes, in `Authorization: Bearer` or another header:

| Bearer | What | Check |
|---|---|---|
| `anv_…` | Account Centre API key (Account Centre → Connections) | The door sends its sha256 to Core-A's key-verify route. The key itself is never sent or stored |
| `anvs_…` | Account Centre service key | Same |
| `mct_…` | Access token the door minted | Local lookup by hash |

The OAuth door, for Grok, Claude and Cursor:

1. The client reads `/.well-known/oauth-authorization-server`.
2. `GET /authorize` with a PKCE S256 challenge and a redirect from the allowlist (Claude, Grok and Cursor callbacks, https only).
3. The user pastes an Account Centre API key. The door checks it once. There is no second factor.
4. Client id is `densify`, or the email of an active Authentik user (Core-A checks it).
5. `POST /token` swaps the code (valid 5 minutes) for an `mct_` access token (7 days) and an `mcr_` refresh token (30 days). A refresh with a live `mcr_` mints a new pair.

The door stores only sha256 hashes of `mct_` and `mcr_` tokens, with their expiry. Pending codes live in memory, so a door restart drops only sign-ins in progress.

Door answers: 401 for a missing or rejected bearer, 503 when the key check is unreachable, 502 when the hub hop is down.

### Brain

`brain.status` sends `GET /v1/models` to loopback 18081. `chat` and `brain.chat` post one message to `/v1/chat/completions` with `stream` false. One chat slot; a second call waits up to 30 seconds, then gets "Brain is busy". The model is `brain-qwen36-35b-a3b-q4km` (Qwen3.6-35B-A3B, Q4_K_M) on Core-C port 8081. Only one 35B model fits on the GPU, and ComfyUI can hold it too.

### Logs

| What | Command |
|---|---|
| Hub | `ssh mcp-hub 'sudo journalctl -u mcp-hub -n 100'`. Lines read `tool=<name> result=<…>`. No prompts, replies or keys |
| Brain forward | `ssh mcp-hub 'journalctl -u mcp-hub-brain-forward -n 50'` |
| Door | `ssh public-vlan 'sudo journalctl -u mcp-edge'`. Start, stop and tracebacks only; the door logs no requests |
| ws0 hops | `journalctl --user -u mcp-hub-forward -u mcp-hub-publish -u mcp-verify-forward -u mcp-verify-publish` |
| Brain engine | `ssh core-c 'systemctl --user status brain-engine'` |

### Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| 401 | Wrong key, or an expired `mct_` | Reconnect the client; make a new key in Account Centre |
| 503 `unavailable` | Key-check hop down | ws0 `mcp-verify-forward` and `mcp-verify-publish` |
| 502 `hub_unreachable` | Hub hop down | ws0 `mcp-hub-forward` and `mcp-hub-publish`, then `mcp-hub` on the box |
| `brain.status` shows `proxy_reachable: false` and `active_model: null` | Core-C port 8081 is closed | Forward log shows `connect failed: Connection refused`; then `ssh core-c 'ss -ltn \| grep 8081'` and `brain-engine` status |
| `chat` says "Brain returned a response the hub could not read" | Same cause: the forward accepts the connection, Core-C refuses it, the hub reads an empty body | As above. Not a model fault |
| "Brain is busy" | The one chat slot is in use | Try again |
| `mcp.densitysystems.tech` fails | No DNS record yet | Use `mcp.densitylabs.tech` |

### Known issue, 2026-12-22

At 6:22 PM Regina, `brain.status` showed `proxy_reachable: false` and `active_model: null`, and `chat` returned an unreadable reply. Cause: `brain-engine` on Core-C had stopped at 5:24 PM Regina, and ComfyUI was holding the GPU. The engine has been started again. At 7:55 PM Regina `brain.status` read `proxy_reachable: true`, `active_model: brain-qwen36-35b-a3b-q4km`. `brain-engine` still does not start itself after a reboot.

## Status

- Door: `https://mcp.densitylabs.tech/mcp`
- Auth: Account Centre API key, or OAuth with PKCE, client id `densify`, no second factor
- Tools: `hub.ping`, `brain.status`, `chat`, `brain.chat`, `generate`, `fetch`
- Brain: Qwen is answering `chat`
- `mcp.densitysystems.tech`: not in DNS yet

---

*Density Systems — Density or bust.*
