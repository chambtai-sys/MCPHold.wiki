# FAQ

## How are secrets stored?

Encrypted at rest. The vault file is AES-256-GCM; the key is derived from your master passphrase via scrypt (N=16384). Writes are atomic and the file is `0600` where the OS supports it. A wrong passphrase fails cleanly. **Passphrase strength is everything** — and if you lose it, the vault is gone. There is no reset.

## Can my agent see my actual API keys?

Only if it explicitly asks. Lists and default gets are masked and never show values. But `secret_get` with `reveal:true` hands the real key to whatever agent asked — that's the feature, and the risk. Only connect agents you trust; every reveal and mutation lands in the audit log.

## Is the remote version safe to expose?

Not raw. The bearer token grants full vault access, including revealing secrets. Keep the default `127.0.0.1` bind and put HTTPS / a reverse proxy / a VPN in front of it. Never expose the raw HTTP port to the internet. Token comparison is constant-time, requests are capped at 1 MiB, and secret values never appear in logs.

## Is this a team vault?

No. No per-user accounts, ACLs, HSM, escrow, or protection against a compromised machine/agent. It's a personal hold for one person and their agents. See [SECURITY.md](https://github.com/chambtai-sys/MCPHold/blob/main/SECURITY.md) for the threat model.

## Local or remote — which should I use?

Local (stdio) for MCP clients on your own machine — Claude Desktop, CodeZer0, any local client. Remote (HTTP) for agents on another machine, behind HTTPS/a proxy. Both serve the exact same tools from the same encrypted vault format.

## What does it depend on?

Nothing. Zero runtime dependencies, Node.js ≥ 18, plain JavaScript. MIT license.