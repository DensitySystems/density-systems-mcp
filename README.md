# Density Systems MCP Connector

Public documentation for the **Density Systems MCP connector** — the bridge between your AI agent and the Density Systems spine (r7.6): hub liveness, brain status, and the local Qwen inference path.

## What it is

The connector exposes a small, deliberate MCP surface over the Density Systems homelab spine:

| Tool | Purpose |
|---|---|
| `hub_ping` | Liveness check — spine version, hub identity, timestamp |
| `brain_status` | Model, host, busy state, parallel slots, proxy reachability |

The brain itself (Qwen 3.6 35B Q4 on core-c, served via a local OpenAI-compatible gateway on loopback) is **not** directly exposed through MCP yet. Inference runs through the spine's `/v1/chat/completions` path. The MCP layer currently answers for status and routing health — the mouth, not the full voice.

## Architecture (high level)

```
Your AI agent  ↔  MCP client  ↔  Density Systems MCP hub (spine r7.6)
                              ├─ hub_ping
                              └─ brain_status
                                    └── core-c : Qwen 3.6 35B (8081 / loopback 18081)
```

- **Spine**: 3-node Talos cluster running CNPG + Garage + MCP gateway.
- **Brain**: Qwen 3.6 35B Q4_K_M on a Core-C 3090, proxied locally.
- **Hub**: the MCP-facing layer that aggregates spine services into tools.

## Setup (for your AI)

### 1. Add the connector to your MCP client

In your MCP client config (Claude Desktop, Grok, Cursor, etc.), add a server entry pointing at the Density Systems MCP endpoint. Example shape:

```json
{
  "mcpServers": {
    "density-systems": {
      "url": "https://mcp.densitysystems.tech/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_KEY>"
      }
    }
  }
}
```

Exact URL and auth header format are provided with your key — they vary by deployment.

### 2. Verify

Ask your agent: *"Ping the Density Systems hub and report brain status."* You should get back spine version `r7.6`, hub identity `mcp`, and the brain's idle/reachable state.

### 3. What to expect

- **Green path**: `hub_ping` returns `ok: true` with spine + timestamp. `brain_status` returns model name, host, `busy: false`, slot count, proxy reachability.
- **Current limit**: no generate/chat/completions tool is registered on the MCP surface yet. Status only. The inference endpoint lives on the spine's local gateway.

## Requesting keys

Access is gated. To request a visitor or operator key:

1. Open an issue on **this repo** titled `key request` with:
   - Your use case (personal lab, client demo, workshop, etc.)
   - Which AI client you'll connect through
   - Whether you need status-only or inference access
2. Or reach out directly: **Jonathan Wasiatycz** — [jonathan-wasiatycz](https://github.com/jonathan-wasiatycz) on GitHub, or via [densitysystems.tech](https://densitysystems.tech).

Keys are issued per-use-case. Abuse or redistribution revokes access.

## Why public

The connector is the front door to a working local-AI stack. Publishing the setup surface lets other builders wire their agents to a real spine instead of another cloud API — and it forces the docs to stay honest about what the surface actually does versus what it will.

## Status

- Spine: **r7.6**
- Hub: live, MCP identity
- Brain: Qwen 3.6 35B Q4, idle, 1 parallel slot
- MCP tools exposed: 2 (hub ping, brain status)
- Inference via MCP: **not yet registered** — tracked as the next build

---

*Density Systems — Density or bust.*
