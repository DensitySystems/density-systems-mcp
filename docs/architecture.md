# Architecture

The public connector is one door in front of the hub.

1. **Door.** `https://mcp.densitylabs.tech` checks the username, then the hash of an accepted Account Centre API key. The username is `densify`, or the email of an active Authentik user. OAuth (PKCE) checks that key once. The human pages on this host do not accept a key.
2. **Hub.** The MCP server. It serves `hub.ping`, `brain.status`, `chat`, `brain.chat`, `generate`, and `fetch`. `chat` and `brain.chat` are the same call.
3. **Brain.** Qwen, behind the hub. Clients do not open the model port. `chat` and code `generate` go to Brain. A short `chat` returned text on 2026-12-22. The reply is stored and returned with an `output_id`.
4. **Clients.** Grok, Claude, and any MCP client that can complete the OAuth flow above or send `Authorization: Bearer` with an Account Centre API key. `cli/density-brain` is the local CLI: it sends one file and writes the reply beside it.

## Call path

```
AI client
  → https://mcp.densitylabs.tech/mcp
  → key check
  → hub
       ├─ hub.ping
       ├─ brain.status
       ├─ chat / brain.chat  → Brain
       ├─ generate           → Brain for code
       └─ fetch              → stored output
```

`GET /outputs/{output_id}` is the same door. It requires the key, then returns the stored bytes.

## Limits

- `mcp.densitysystems.tech` is the intended name and does not resolve. The live name is `mcp.densitylabs.tech`.
- One chat runs at a time. A second call while that slot is busy is refused.
- `generate` accepts `image` and `video`. Those backends are separate from the chat path. If one is down, that call fails and chat still works.
- The access token from OAuth lasts 7 days. The refresh token lasts 30 days. The Account Centre API key is not the access token.
