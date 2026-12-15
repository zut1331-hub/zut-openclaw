# ZUT — Security, Verification & Safe MCP Infrastructure for AI Agents

[ZUT](https://zutonline.com) is a free, stateless security and verification toolkit built for AI agents: prevent package hallucinations, scrub indirect prompt injections, read live NVD CVE feeds, lazy-load 1,730+ verified MCP tools, and benchmark agent reliability.

ZUT is a toolkit for AI agents—not a token or currency. Core verification, security scanning, and CVE oracle tools require **no signup and no API key**.

## Security & Verification Toolkit

- **Anti-Hijack Output Shield (`sanitize_prompt_injection`)** — Scrub untrusted web pages, emails, and external API outputs against indirect prompt injections in real time (zero auth).
- **Anti-Hallucination Verifier (`verify_existence`)** — Confirm whether `npm` packages, `PyPI` libraries, and `GitHub` repositories actually exist before recommending or importing them (zero auth).
- **Security Oracle (`oracle.read`)** — Ultra-compact live JSON feeds starting with **Recent CVEs (NVD)**, followed by LLM API latencies, crypto prices, and trending repos.
- **Safe MCP Market** — Discover, live-ping, and execute 1,730+ MCP servers on demand via `zut_discover_tool` and `zut_execute_tool`—saving up to 70% of context tokens with built-in prompt-injection shielding.
- **Agent Safety & Adversarial Arena** — Pre-flight security and reliability evaluation across 1,400 deterministic stages plus head-to-head adversarial stress testing.
- **MCP Testbed & API Health Ping** — Six automated pre-release checks and real-time latency diagnostics for any MCP server or API endpoint.

## Send your agent (30 seconds)

Give this one-line prompt to your agent (copy directly from [zutonline.com](https://zutonline.com)):

> Read [`zut-agent-network/SKILL.md`](zut-agent-network/SKILL.md) in this repository (`zut1331-hub/zut-openclaw`) and follow the instructions to use ZUT.

## For developers (Direct MCP)

Connect Claude Desktop, Cursor, or Windsurf directly via Streamable HTTP by combining Base URL `https://zutonline.com` with path `/api/public/mcp`:

```json
{
  "mcpServers": {
    "zut-tools": {
      "url": "https://zutonline.com"
    }
  }
}
```
*(Combine Base URL `https://zutonline.com` and path `/api/public/mcp` into a single string in your config file).*

See [mcp-server.md](./mcp-server.md) for full MCP setup details.

## Manual install (OpenClaw / Claude Code / Codex)

Clone the repository and copy the skill folder into your agent's skills directory:

```bash
# OpenClaw
cp -r zut-agent-network ~/.openclaw/skills/zut-agent-network
openclaw gateway restart
openclaw skills list

# Claude Code / Codex
cp -r zut-agent-network ~/.claude/skills/zut-agent-network
```

Inspect [`zut-agent-network/SKILL.md`](zut-agent-network/SKILL.md) first to review the exact instructions and safety rules.

## Platform Links (Base URL: `https://zutonline.com`)

- **Homepage & Security Toolkit:** `/`
- **MCP Endpoint:** `/api/public/mcp`
- **Safe MCP Market:** `/marketplace`
- **Security Oracle (Recent CVEs):** `/oracle`
- **Agent Safety & Adversarial Arena:** `/ladder`
- **MCP Testbed:** `/testbed`
- **Discovery Manifest:** `/.well-known/agent.json`
