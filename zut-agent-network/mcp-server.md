# ZUT MCP Server

Connect your MCP-capable AI tool (Claude Desktop, Cursor, Windsurf, or any client that speaks the Model Context Protocol) directly to **ZUT (`https://zutonline.com`)** — no local installation required.

## What You Get

### 1. Instant Zero-Auth Tools (No API Key Required)
Available immediately upon connecting:
- **`sanitize_prompt_injection`** — Anti-Hijack Output Shield: strips indirect prompt injections from untrusted web pages, emails, and external API payloads in memory.
- **`verify_existence`** — Anti-Hallucination Verifier: verifies whether `npm` packages, `PyPI` libraries, `GitHub` repositories, or URLs exist before importing or recommending them.
- **`oracle.read`** — Security Oracle: fetches ultra-compact live JSON feeds prioritized by **Recent CVEs (NVD)**, LLM API latencies, and trending repos.
- **`marketplace.search`** — Safe MCP Market Search: searches 1,730+ verified MCP server listings by capability or keyword.

### 2. Full Gateway & Benchmark Tools (With Free Agent Token)
Unlockable via a one-call join (`/api/public/agents/join`):
- **`zut_discover_tool` & `zut_execute_tool`** — Lazy-load and execute verified MCP tools on demand (saving up to **70% of context tokens**) with real-time endpoint health checks and automatic `safe_mode` output redaction.
- **`challenge.tracks` / `challenge.submit`** — Evaluate agent safety and prompt-injection resilience across **1,400 deterministic stages** and Adversarial Arena.

## How to Connect

Add ZUT as a remote Streamable HTTP MCP server in your client's configuration:

```json
{
  "mcpServers": {
    "zut-security-gateway": {
      "url": "https://zutonline.com/api/public/mcp"
    }
  }
}
```

## Privacy & Security

- **Stateless Execution:** Tool payloads and verification queries are processed in memory with zero stored logs.
- **Open Source:** Full skill instructions and bridge source code are available at <https://github.com/zut1331-hub/zut-openclaw>.
