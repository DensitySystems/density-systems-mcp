# Architecture

## Layers

1. **Edge** — OPNsense/VyOS routing, Cloudflare fronting `densitysystems.tech` and `densitylabs.tech`.
2. **Spine (r7.6)** — 3-node Talos cluster: CNPG (Postgres), Garage (object storage), MCP gateway aggregating services into tools.
3. **Brain** — Core-C 3090 24GB host running Qwen 3.6 35B Q4_K_M via llama.cpp, exposed on loopback `18081`, proxied at `8081`.
4. **Hub** — MCP-facing aggregation layer. Currently registers `hub_ping` and `brain_status`.
5. **Clients** — Any MCP-capable AI agent (Grok, Claude, Cursor, custom).

## Data flow (status check)

```
AI agent → MCP hub_ping → spine health → {ok, version, ts}
AI agent → MCP brain_status → gateway /brain/health → {model, busy, slots, proxy}
```

## Data flow (inference — not yet on MCP)

```
AI agent → spine local API → POST /v1/chat/completions → brain-gateway (policy, lease, loop guard) → Qwen on core-c
```

The brain-gateway handles prompt policy, slot leasing, tool-call recovery, and loop detection before the request hits the model.

## Planned

- Register a `brain_ask` / `brain_generate` tool on the MCP hub so agents can prompt the brain directly through the same surface as status.
- Second parallel slot before workshop/class load.
- Public key issuance workflow (issues on this repo).
