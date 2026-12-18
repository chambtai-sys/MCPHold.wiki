# Getting Started

## Quickstart (local)

```bash
git clone https://github.com/chambtai-sys/MCPHold.git
cd MCPHold

export MCPHOLD_PASSPHRASE='a long passphrase only you know'
node bin/mcphold.js init     # creates ~/.mcphold/vault.json (encrypted)
node bin/mcphold.js status   # counts of secrets / tasks / notes
node bin/mcphold.js serve    # local MCP server on stdio
```

Then point your MCP client at it (Claude Desktop / generic `mcpServers` JSON; see `examples/local-client.json` in the repo):

```json
{
  "mcpServers": {
    "mcphold": {
      "command": "node",
      "args": ["/path/to/MCPHold/bin/mcphold.js", "serve"],
      "env": { "MCPHOLD_PASSPHRASE": "a long passphrase only you know" }
    }
  }
}
```

The passphrase can also come from `--passphrase-file <file>`, and the vault location from `--home <dir>` / `MCPHOLD_HOME`. Without a passphrase the server refuses to start — there is no default and no recovery.

## Quickstart (remote)

```bash
export MCPHOLD_PASSPHRASE='a long passphrase only you know'
export MCPHOLD_TOKEN='a long random token'
node bin/mcphold.js init
node bin/mcphold.js serve --remote            # http://127.0.0.1:8765/mcp
curl http://127.0.0.1:8765/healthz            # {"ok":true,...}
```

Clients POST JSON-RPC to `/mcp` with `Authorization: Bearer <token>` (see `examples/remote-client.json` in the repo).

> ⚠️ **Remote warnings.** The bearer token grants **full vault access**, including revealing secrets. Keep the default localhost bind and put HTTPS / a reverse proxy / a VPN in front of it. Never expose the raw HTTP port to the internet.

## Example

> "Store my OpenAI key as `openai-api-key` tagged `ai`, add a task to rotate it next month, and list what secrets you hold."
> → `secret_set`, `task_add`, `secret_list` (masked). The key itself only comes back if something explicitly asks with `reveal:true`.

## Development

```bash
npm test        # node:test suites (vault, tools, MCP handler, remote auth)
npm run check   # syntax-check every source file
```

Layout: `src/vault.js` (encrypted store), `src/tools.js` (tool registry), `src/mcp.js` (shared JSON-RPC handler), `src/local.js` (stdio), `src/remote.js` (HTTP), `bin/mcphold.js` (CLI: `init`, `serve [--remote]`, `status`).