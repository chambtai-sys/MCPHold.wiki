# MCPHold Wiki

**An MCP server that holds your API keys, tasks and notes — in an encrypted vault your agents can actually use.**

Your coding agent keeps needing API keys, a task list, and that one snippet you saved somewhere. MCPHold gives it a single [Model Context Protocol](https://modelcontextprotocol.io) server for all three: secrets stored encrypted at rest (AES-256-GCM, key derived from your master passphrase with scrypt), tasks, and plain notes — exposed as MCP tools, locally over stdio or remotely over HTTP.

Zero runtime dependencies. Node.js ≥ 18. Plain JavaScript.

## Pages

- [[Getting Started]] — local and remote quickstart
- [[FAQ]] — security model and honest limits

## Local vs remote

| | Local | Remote |
| --- | --- | --- |
| Transport | stdio (newline-delimited JSON-RPC) | HTTP `POST /mcp` (JSON-RPC) |
| Command | `mcphold serve` | `mcphold serve --remote` |
| Auth | Master passphrase unlocks the vault | Passphrase **plus** bearer token (`MCPHOLD_TOKEN`) |
| Binds | — (child process of your MCP client) | `127.0.0.1:8765` by default (`--host`/`--port`) |
| Use it for | Claude Desktop, CodeZer0, any local MCP client | Agents on another machine, behind HTTPS/a proxy |

Both versions serve the exact same tools from the same encrypted vault format.

## Tools

| Tool | What it does |
| --- | --- |
| `secret_set` | Store or rotate a secret (`name`, `value`, optional `tags`, `note`) |
| `secret_get` | Get a secret — **masked by default**; `reveal:true` returns the real value (audit-logged) |
| `secret_list` | Names + metadata only, never values; optional `tag` filter |
| `secret_delete` | Delete a secret |
| `task_add` | Add a task (`title`, `notes`, `due`, `tags`, `priority`) |
| `task_list` | List tasks, filter by `status` (`open`/`done`/`all`) or `tag` |
| `task_update` | Update a task by `id` |
| `task_complete` | Mark a task done |
| `task_delete` | Delete a task |
| `note_set` / `note_get` / `note_list` / `note_delete` | Plain key-value notes/snippets |
| `vault_status` | Version and counts (secrets, open/done tasks, notes) |
| `audit_log` | Recent mutations and secret reveals — never contains secret values |

## Links

- [Repository](https://github.com/chambtai-sys/MCPHold)
- [Security policy](https://github.com/chambtai-sys/MCPHold/blob/main/SECURITY.md)
- License: MIT