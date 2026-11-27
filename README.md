<div align="center">

# KRONVEX Official CLI (`kronvex` / `kvx`)

**33-Capability Zero-Dependency Agent-Native & Developer Terminal**

[![CI](https://github.com/KRONVEX/kronvex-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/KRONVEX/kronvex-cli/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/version-2.0.1-10B981?style=flat-square)](https://kronvex.org/cli)
[![Dependencies](https://img.shields.io/badge/dependencies-0-00D4FF?style=flat-square)](package.json)
[![Node](https://img.shields.io/badge/node-%E2%89%A518-22E53A?style=flat-square)](package.json)
[![License](https://img.shields.io/badge/license-Apache%202.0-FFE024?style=flat-square)](LICENSE)

[Docs & Web Hub](https://kronvex.org/cli) · [Public REST API](https://github.com/KRONVEX/kronvex-api) · [Code-Mode MCP](https://github.com/KRONVEX/kronvex-mcp) · [Agent SKILL.md](SKILL.md)

</div>

---

```text
   ◥◣◢████████◣◢◤    ██░  ██░██████░  █████░ ██░   ██░██░   ██░███████░██░  ██░
   ██▀        ▀██    ██░ ██░░██░░░██░██░░░██░███░  ██░██░   ██░██░░░░░░░██░██░░
  ██  ◈█    █◈  ██   █████░░ ██████░░██░  ██░████░ ██░██░   ██░█████░   ░███░░ 
  ██     ▼▼     ██   ██░░██░ ██░░██░ ██░  ██░██░██░██░░██░ ██░░██░░░░    ███░  
  ██    ◢◆◆◣    ██   ██░ ░██░██░ ░██░██░  ██░██░░████░ ░████░░ ██░      ██░██░ 
   ◥██▄      ▄██◤    ██░  ██░██░  ██░░█████░░██░ ░███░  ░██░░  ███████░██░░░██░
     ◥████████◤      ░░░  ░░░░░░  ░░░ ░░░░░░ ░░░  ░░░░   ░░░   ░░░░░░░░░░░  ░░░
```

**KRONVEX CLI** is a pure Node.js (`>=18`, **0 dependencies**, `~55ms` startup) terminal suite built for both **human engineers** and **autonomous AI coding agents**.

## Quick Install

### Windows (PowerShell)
```powershell
irm https://kronvex.org/cli/install.ps1 | iex
```

### macOS / Linux
```bash
curl -fsSL https://kronvex.org/cli/install.sh | sh
```

### From Source
```bash
git clone https://github.com/KRONVEX/kronvex-cli.git
cd kronvex-cli
node bin/kronvex.mjs doctor
```

## 33 Capabilities at a Glance

| Category | Commands |
| :--- | :--- |
| **Interactive Shell** | `kronvex` (Cyber-Owl Hex-Core TrueColor REPL, persistent history, Tab completion, `/json`, `/theme`, `/crest`) |
| **Platform & Live MCP** | `doctor`, `search "<q>"`, `apps [list|info]`, `models [list|info|recommend]`, `skills [list|inspect|install]`, `research [list|search|bibtex]`, `top21 [github|hf|weekly]`, `mcp [discover|tools|call|config]`, `services`, `work`, `open [page]` |
| **Local AI & Benchmarks** | `chat [prompt]` (local Ollama `127.0.0.1:11434`), `playbook [term]`, `bench` (SHA-256 MB/s, CPU prime sieve & Local-AI Tier S/A/B/C) |
| **Security & Auditing** | `scan [dir]` (zero-dep secret/API-key leak scanner CI gate), `audit <url>` (live HSTS/CSP + SEO/GEO/AEO score /100), `hash <file> --verify <hex>`, `tree [dir]` (topology + LOC breakdown) |
| **Terminal Arcade** | `chess` (full-screen centered arrow-key Alpha-Beta AI Chess), `quiz --lang en|fr|ar`, `defender` (real-time ANSI Orbital Defender) |
| **Agent & OS Integration** | `skill-md`, `completion [powershell|bash|zsh]`, `cache [status|clear]`, `update` (SHA-256 self-updater) |

## Agent-First Output Protocols

Every command supports deterministic machine-readable outputs:
```bash
kronvex doctor --json
kronvex search "webgpu" --json
kronvex work --output-format stream-json
kronvex scan . --json
kronvex chess --move e2e4 --json
```

AI coding agents (Antigravity, Claude Code, Cursor, Codex, Gemini CLI) can read [SKILL.md](SKILL.md) directly to operate all 33 capabilities.

## Testing

```bash
npm test
```

## License & Security

- Licensed under [Apache-2.0](LICENSE).
- Security disclosures: see [KRONVEX Security Policy](https://github.com/KRONVEX/.github/blob/main/SECURITY.md).
