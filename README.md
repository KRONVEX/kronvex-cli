<p align="center">
  <a href="https://kronvex.org/cli">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img alt="KRONVEX CLI — Official Agent-Native Terminal" src="./assets/hero-dark.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/KRONVEX/kronvex-cli/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/KRONVEX/kronvex-cli/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI" alt="CI Status" />
  </a>
  <a href="https://github.com/KRONVEX/kronvex-cli/releases/latest">
    <img src="https://img.shields.io/badge/Release-v2.1.0-00D4FF?style=for-the-badge&logo=gnubash&logoColor=070B14" alt="Release v2.1.0" />
  </a>
  <a href="package.json">
    <img src="https://img.shields.io/badge/Dependencies-0%20Zero--Dep-22E53A?style=for-the-badge&logo=nodedotjs&logoColor=070B14" alt="Zero Dependencies" />
  </a>
  <a href="SKILL.md">
    <img src="https://img.shields.io/badge/Agent--Ready-SKILL.md-FFE024?style=for-the-badge&logo=openai&logoColor=070B14" alt="Agent SKILL.md" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-Apache%202.0-0D1628?style=for-the-badge&labelColor=FF2E4C" alt="Apache-2.0 License" />
  </a>
</p>

<p align="center">
  <a href="https://kronvex.org/cli"><b>Interactive Web Hub</b></a> &nbsp;·&nbsp;
  <a href="#quick-installation"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="#35-capabilities-reference"><b>35 Capabilities</b></a> &nbsp;·&nbsp;
  <a href="#autonomous-ai-agent-protocol"><b>AI Agent Protocol</b></a> &nbsp;·&nbsp;
  <a href="SKILL.md"><b>Canonical SKILL.md</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/KRONVEX/kronvex-mcp"><b>MCP Server</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/KRONVEX/kronvex-api"><b>REST API</b></a>
</p>

---

## Live TrueColor Terminal Preview

<p align="center">
  <img alt="KRONVEX CLI TrueColor Cyber-Owl Hex-Core Terminal Session" src="./assets/terminal-showcase.svg" width="100%" />
</p>

> **Pure Node.js (`>=18`), zero `npm` dependencies, `~55ms` cold start.** Every capability works seamlessly in two worlds: a 24-bit TrueColor interactive **Cyber-Owl Hex-Core** REPL for humans, and strict machine-readable **`--json` / `stream-json`** subcommands for autonomous AI agents and CI/CD pipelines.

---

## Why KRONVEX CLI?

<table>
  <tr>
    <td width="25%" valign="top">
      <b>Zero-Dependency Core</b><br/>
      <sub>Single self-contained ES module (<code>bin/kronvex.mjs</code>) using only Node.js built-ins. Zero supply-chain bloat, instant offline fallback, and SHA-256 verified self-updates.</sub>
    </td>
    <td width="25%" valign="top">
      <b>Dual Human + Agent UX</b><br/>
      <sub>24-bit TrueColor terminal UI with Tab completion and persistent history for humans; deterministic <code>--json</code>, NDJSON <code>stream-json</code>, and <code>SKILL.md</code> for AI coding agents.</sub>
    </td>
    <td width="25%" valign="top">
      <b>Live Security &amp; SEO Gates</b><br/>
      <sub>Built-in regex secret leak scanner (<code>scan</code>) with non-zero CI exit codes, live HTTP HSTS/CSP + SEO/GEO/AEO <code>/100</code> auditor (<code>audit</code>), and SHA-256 verifier.</sub>
    </td>
    <td width="25%" valign="top">
      <b>Local AI &amp; Terminal Arcade</b><br/>
      <sub>Connects directly to local Ollama (<code>127.0.0.1:11434</code>), benchmarks hardware for local LLM tiers (S/A/B/C), and ships full-screen arrow-key Alpha-Beta Chess, EN/FR/AR Quiz &amp; Orbital Defender.</sub>
    </td>
  </tr>
</table>

---

## System Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
    <img alt="KRONVEX CLI Dual-Mode Architecture Diagram" src="./assets/architecture-dark.svg" width="100%" />
  </picture>
</p>

---

## Quick Installation

### Windows (PowerShell)
```powershell
irm https://kronvex.org/cli/install.ps1 | iex
```

### macOS & Linux
```bash
curl -fsSL https://kronvex.org/cli/install.sh | sh
```

### Run Directly From Source (Zero Install)
```bash
git clone https://github.com/KRONVEX/kronvex-cli.git
cd kronvex-cli
node bin/kronvex.mjs doctor
```

### Enable Native Shell Tab Completion
```bash
# PowerShell
kronvex completion powershell | Out-String | Invoke-Expression

# Bash
source <(kronvex completion bash)

# Zsh
source <(kronvex completion zsh)
```

---

## 35 Capabilities Reference

| Domain | Commands | Highlights |
| :--- | :--- | :--- |
| **Interactive Shell** | `kronvex`, `kvx`, `crest`, `theme [name]`, `/json`, `/clear` | 24-bit TrueColor Cyber-Owl REPL, persistent history, Tab completion, 4 Owl brand palettes |
| **Platform & Discovery** | `doctor`, `search "<q>"`, `blog [list\|read]`, `projects [list\|templates\|info]`, `apps`, `models`, `skills`, `research`, `top21`, `services`, `work`, `open` | Daily KRONVEX Blog dispatches, 11 GitHub repos & 7 Golden Templates, 12 official `SKILL.md` `.zip` packs, hardware-fitted LLMs, BibTeX export |
| **Live MCP Client** | `mcp discover`, `mcp tools`, `mcp call`, `mcp config <client>` | Native Streamable HTTP client to `mcp.kronvex.org/mcp` + config generator for Antigravity, Claude, Cursor, VS Code, Codex |
| **Security & Auditing** | `scan [dir]`, `audit <url>`, `hash <file> --verify`, `tree [dir]` | CI secret-leak detector, live Security + SEO/GEO/AEO `/100` scorer, cryptographic digest checker, LOC tree |
| **Local AI & Bench** | `chat [prompt]`, `playbook [term]`, `bench` | Local Ollama streaming chat, 16-term AI/GEO engineering glossary, SHA-256 throughput & CPU prime tier benchmark |
| **Terminal Arcade** | `chess`, `quiz --lang en\|fr\|ar`, `defender` | Full-screen Alternate-Screen-Buffer arrow-key Alpha-Beta AI Chess, trilingual tech quiz, real-time ANSI Orbital Defender |
| **Agent & Maintenance** | `skill-md`, `completion`, `cache [status\|clear]`, `update` | Self-describing agent contract, OS shell completions, offline cache manager, SHA-256 verified self-updater |

<details>
<summary><b>Click to expand hands-on command recipes &amp; brand themes</b></summary>

```bash
# 1. System diagnostics & live edge latency check
kronvex doctor

# 2. Unified fuzzy search across apps, models, skills, papers & Top-21
kronvex search "webgpu" --limit 5

# 3. Hardware-aware local AI recommendation (WebGPU / GGUF / Ollama)
kronvex models recommend --ram 16 --json

# 4. Run live Security + SEO/GEO/AEO audit on any public URL
kronvex audit https://kronvex.org

# 5. Zero-dep secret leak CI gate (exits 1 if leaked credentials are found)
kronvex scan . --json

# 6. Export BibTeX citation for landmark research papers
kronvex research bibtex 1

# 7. Generate MCP config for your AI IDE in one command
kronvex mcp config antigravity
kronvex mcp config vscode
kronvex mcp config codex

# 8. Switch authentic KRONVEX Owl TrueColor palettes
kronvex theme kronvex      # Default: Electric Cyan + Neon Eye Green + Solar Gold + Ruby
kronvex theme medallion    # Gold + Royal Azure Crest
kronvex theme emerald      # Owl Eye Neon Matrix
kronvex theme crimson      # High-Alert Ruby Core
kronvex theme mono         # Clean High-Contrast Monochrome

# 9. Launch full-screen interactive Terminal Arcade (arrow keys + Enter)
kronvex chess              # Alpha-Beta AI Chess (or headless: kronvex chess --move e2e4 --json)
kronvex quiz --lang ar     # Engineering Quiz in English (en), French (fr), or Arabic (ar)
kronvex defender           # Real-time ANSI Orbital Defender
```

</details>

---

## Autonomous AI Agent Protocol

Every command honors strict, composable machine-readable flags designed for **Antigravity, Claude Code, Cursor, Windsurf, Codex CLI, and Gemini CLI**:

| Flag / Contract | Behavior |
| :--- | :--- |
| `--json` / `--output-format json` | Emits pure, single-object JSON to `stdout` with zero ANSI escape sequences |
| `--output-format stream-json` | Emits line-delimited NDJSON event frames (`start`, `data`, `end`) for streaming parsers |
| `NO_COLOR=1` | Automatically disables all ANSI color codes for clean CI log ingestion |
| `kronvex skill-md` / [SKILL.md](SKILL.md) | Canonical machine-readable instruction sheet describing every command, flag & exit code |
| **Deterministic Exit Codes** | `0` Success · `1` Audit/Scan failure or runtime error · `2` Invalid command/arguments |

---

## Project Structure & Testing

```text
kronvex-cli/
├── bin/kronvex.mjs          # Zero-dependency 35-capability CLI + TrueColor REPL engine
├── scripts/
│   ├── install.ps1          # Windows PowerShell installer (registers kronvex & kvx)
│   └── install.sh           # macOS / Linux POSIX installer
├── assets/                  # Dark/Light adaptive SVG banners, showcase & architecture diagrams
├── tests/
│   ├── cli.test.mjs         # 8 end-to-end subprocess tests (offline-deterministic)
│   └── fixtures/            # Seeded JSON snapshots for zero-flake CI verification
├── SKILL.md                 # Canonical AI agent operating manual
└── .github/workflows/ci.yml # Cross-OS matrix CI (Ubuntu, Windows, macOS × Node 20 & 22)
```

Run the full subprocess test suite locally:
```bash
npm test
```

---

## KRONVEX Open-Source Ecosystem

<table>
  <thead>
    <tr>
      <th align="left">Repository</th>
      <th align="left">Role in KRONVEX Stack</th>
      <th align="center">Live Surface</th>
      <th align="center">Deps</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/KRONVEX/KRONVEX.github.io"><b><code>KRONVEX.github.io</code></b></a></td>
      <td>Flagship Web Platform — Cross-Platform Apps, WebGPU AI &amp; Top-21 Frontier Research</td>
      <td align="center"><a href="https://kronvex.org"><code>kronvex.org</code></a></td>
      <td align="center">Static Edge</td>
    </tr>
    <tr>
      <td><a href="https://github.com/KRONVEX/kronvex-cli"><b><code>kronvex-cli</code></b></a></td>
      <td>35-Capability Agent-Native Terminal, Blog, 12 Skills, 11 Repos, Live MCP, Security/SEO Auditors &amp; Arcade</td>
      <td align="center"><a href="https://kronvex.org/cli"><code>kronvex.org/cli</code></a></td>
      <td align="center"><code>0</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/KRONVEX/kronvex-mcp"><b><code>kronvex-mcp</code></b></a></td>
      <td>Code-Mode MCP Server (98.4% Token Reduction, 100/100 NexusMCP Audit, HTTP + stdio)</td>
      <td align="center"><a href="https://mcp.kronvex.org/mcp"><code>mcp.kronvex.org</code></a></td>
      <td align="center"><code>0</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/KRONVEX/kronvex-api"><b><code>kronvex-api</code></b></a></td>
      <td>Unified Edge REST API v1, OpenAPI 3.1.0 Contract, Postman v2.1 &amp; api-anything Spec</td>
      <td align="center"><a href="https://api.kronvex.org/v1/health"><code>api.kronvex.org</code></a></td>
      <td align="center"><code>0</code></td>
    </tr>
  </tbody>
</table>

---

## License & Security

- **License:** [Apache-2.0](LICENSE) — free for commercial and open-source use.
- **Security Policy:** Report vulnerabilities responsibly via [KRONVEX Security Policy](https://github.com/KRONVEX/.github/blob/main/SECURITY.md).
- **Author & Maintainer:** [Khalid Naami](https://github.com/khalid-naami) (Founder & CEO of KRONVEX · [LinkedIn](https://www.linkedin.com/in/khalid-naami/)) · [kronvex.org](https://kronvex.org) · [KRONVEX LinkedIn](https://www.linkedin.com/company/kronvex-org/)
