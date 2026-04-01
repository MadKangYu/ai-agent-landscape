<p align="center">
  <img src="https://img.shields.io/badge/AI%20Agent-Landscape%202026-blueviolet?style=for-the-badge&logo=robot&logoColor=white" alt="AI Agent Landscape 2026">
</p>

<h1 align="center">AI Agent Landscape 2026</h1>

<p align="center">
  <em>A curated reference of major AI agent platforms, orchestrators, and tools.</em>
</p>

<p align="center">
  <a href="#overview"><strong>Overview</strong></a> &middot;
  <a href="#platforms"><strong>Platforms</strong></a> &middot;
  <a href="#comparison"><strong>Comparison</strong></a> &middot;
  <a href="#use-cases"><strong>Use Cases</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platforms-6-blue?style=flat-square" alt="6 platforms">
  <img src="https://img.shields.io/badge/total%20stars-490K+-yellow?style=flat-square" alt="490K+ stars">
  <img src="https://img.shields.io/badge/updated-April%202026-green?style=flat-square" alt="Updated April 2026">
  <img src="https://img.shields.io/badge/license-MIT-brightgreen?style=flat-square" alt="MIT">
</p>

---

## Overview

<div align="center">
<table>
  <tr>
    <th>Platform</th>
    <th>Stars</th>
    <th>Stack</th>
    <th>Role</th>
    <th>Latest</th>
  </tr>
  <tr>
    <td><a href="https://github.com/openclaw/openclaw"><b>OpenClaw</b></a></td>
    <td><img src="https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square&color=gold" alt="stars"></td>
    <td><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TS"></td>
    <td>Personal AI Assistant</td>
    <td><img src="https://img.shields.io/github/v/release/openclaw/openclaw?style=flat-square&color=blue" alt="release"></td>
  </tr>
  <tr>
    <td><a href="https://github.com/paperclipai/paperclip"><b>Paperclip</b></a></td>
    <td><img src="https://img.shields.io/github/stars/paperclipai/paperclip?style=flat-square&color=gold" alt="stars"></td>
    <td><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TS"></td>
    <td>Zero-Human Company Orchestration</td>
    <td><img src="https://img.shields.io/github/v/release/paperclipai/paperclip?style=flat-square&color=blue" alt="release"></td>
  </tr>
  <tr>
    <td><a href="https://github.com/666ghj/MiroFish"><b>MiroFish</b></a></td>
    <td><img src="https://img.shields.io/github/stars/666ghj/MiroFish?style=flat-square&color=gold" alt="stars"></td>
    <td><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Py"></td>
    <td>Swarm Intelligence Prediction</td>
    <td><img src="https://img.shields.io/github/v/release/666ghj/MiroFish?style=flat-square&color=blue" alt="release"></td>
  </tr>
  <tr>
    <td><a href="https://github.com/D4Vinci/Scrapling"><b>Scrapling</b></a></td>
    <td><img src="https://img.shields.io/github/stars/D4Vinci/Scrapling?style=flat-square&color=gold" alt="stars"></td>
    <td><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Py"></td>
    <td>Adaptive Web Scraping Framework</td>
    <td><img src="https://img.shields.io/github/v/release/D4Vinci/Scrapling?style=flat-square&color=blue" alt="release"></td>
  </tr>
  <tr>
    <td><a href="https://github.com/NousResearch/hermes-agent"><b>Hermes Agent</b></a></td>
    <td><img src="https://img.shields.io/github/stars/NousResearch/hermes-agent?style=flat-square&color=gold" alt="stars"></td>
    <td><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Py"></td>
    <td>Self-Improving Agent</td>
    <td><img src="https://img.shields.io/github/v/release/NousResearch/hermes-agent?style=flat-square&color=blue" alt="release"></td>
  </tr>
  <tr>
    <td><a href="https://github.com/hkcanan/katmer-code"><b>KatmerCode</b></a></td>
    <td><img src="https://img.shields.io/github/stars/hkcanan/katmer-code?style=flat-square&color=gold" alt="stars"></td>
    <td><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TS"></td>
    <td>Claude Code in Obsidian</td>
    <td><img src="https://img.shields.io/github/v/release/hkcanan/katmer-code?style=flat-square&color=blue" alt="release"></td>
  </tr>
</table>
</div>

---

## Platforms

### 1. OpenClaw

> **Your own personal AI assistant. Any OS. Any Platform.** 🦞

<p>
  <a href="https://github.com/openclaw/openclaw"><img src="https://img.shields.io/github/stars/openclaw/openclaw?style=for-the-badge&color=gold" alt="stars"></a>
  <a href="https://docs.openclaw.ai"><img src="https://img.shields.io/badge/Docs-openclaw.ai-blue?style=for-the-badge" alt="docs"></a>
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="MIT">
</p>

| Feature | Detail |
|---------|--------|
| **Gateway** | WebSocket daemon — always-on (LaunchAgent / systemd) |
| **Channels** | 20+ (WhatsApp, Telegram, Slack, Discord, iMessage, Signal, etc.) |
| **Agents** | Multi-agent via `agents.list` — per-agent models, skills, memory |
| **Skills** | 217+ eligible, workspace-based skill system |
| **Memory** | Vector + FTS, 3-tier (HOT/WARM/COLD) |
| **Scheduling** | Cron + heartbeat |
| **Models** | Any provider — failover with auth profile rotation |
| **Sponsors** | OpenAI, NVIDIA, Vercel, Blacksmith, Convex |

```bash
npm install -g openclaw@latest
openclaw onboard --install-daemon
```

---

### 2. Paperclip

> **"If OpenClaw is an employee, Paperclip is the company."**

<p>
  <a href="https://github.com/paperclipai/paperclip"><img src="https://img.shields.io/github/stars/paperclipai/paperclip?style=for-the-badge&color=gold" alt="stars"></a>
  <a href="https://paperclip.ing/docs"><img src="https://img.shields.io/badge/Docs-paperclip.ing-blue?style=for-the-badge" alt="docs"></a>
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="MIT">
</p>

| Feature | Detail |
|---------|--------|
| **Org Charts** | Roles, reporting lines, titles, hierarchies |
| **Goal Alignment** | Every task traces back to company mission |
| **Budgets** | Per-agent monthly limits with auto-throttle |
| **Tickets** | Full tool-call tracing + immutable audit log |
| **Multi-Company** | One deployment, many companies, complete data isolation |
| **Heartbeats** | Scheduled delegation up and down the org chart |
| **Compatible** | OpenClaw, Claude Code, Codex, Cursor, Bash, HTTP |

```bash
npx paperclipai onboard --yes
# localhost:3100, embedded PostgreSQL
```

**Coming Soon: Clipmart** — Download and run entire company templates with one click.

---

### 3. MiroFish

> **A Simple and Universal Swarm Intelligence Engine, Predicting Anything.**

<p>
  <a href="https://github.com/666ghj/MiroFish"><img src="https://img.shields.io/github/stars/666ghj/MiroFish?style=for-the-badge&color=gold" alt="stars"></a>
  <a href="https://666ghj.github.io/mirofish-demo/"><img src="https://img.shields.io/badge/Live-Demo-orange?style=for-the-badge" alt="demo"></a>
</p>

| Feature | Detail |
|---------|--------|
| **Seed** | Real-world data (news, policies, financial signals) |
| **Simulation** | Thousands of agents with independent personalities & memory |
| **God's Eye** | Dynamically inject variables, observe emergent behavior |
| **GraphRAG** | Knowledge graph construction for entity/relation extraction |
| **Reports** | ReportAgent generates detailed prediction reports |
| **Interactive** | Converse with any simulated agent post-simulation |

**Use Cases**: Public opinion prediction, financial scenarios, novel ending inference, policy impact analysis

```bash
cp .env.example .env  # Configure LLM API (OpenAI SDK compatible)
uv venv && uv pip install -r requirements.txt
```

---

### 4. Scrapling

> **Effortless Web Scraping for the Modern Web.**

<p>
  <a href="https://github.com/D4Vinci/Scrapling"><img src="https://img.shields.io/github/stars/D4Vinci/Scrapling?style=for-the-badge&color=gold" alt="stars"></a>
  <a href="https://scrapling.readthedocs.io"><img src="https://img.shields.io/badge/Docs-readthedocs-blue?style=for-the-badge" alt="docs"></a>
  <a href="https://pypi.org/project/scrapling/"><img src="https://img.shields.io/pypi/v/scrapling?style=for-the-badge&color=blue" alt="pypi"></a>
  <img src="https://img.shields.io/badge/license-BSD-green?style=for-the-badge" alt="BSD">
</p>

| Feature | Detail |
|---------|--------|
| **Adaptive Parser** | Learns from website changes, auto-relocates elements |
| **Anti-Bot Bypass** | Cloudflare Turnstile out of the box |
| **Fetchers** | `Fetcher`, `AsyncFetcher`, `StealthyFetcher`, `DynamicFetcher` |
| **Spiders** | Full-scale concurrent crawls with pause/resume |
| **Proxy Rotation** | Automatic proxy rotation for multi-session crawls |
| **MCP Server** | AI agent integration via MCP protocol |
| **OpenClaw Skill** | Available on ClawHub |
| **CLI** | Built-in command line interface |

```python
from scrapling.fetchers import StealthyFetcher
p = StealthyFetcher.fetch('https://example.com', headless=True)
products = p.css('.product', auto_save=True)  # Survives website changes!
```

---

### 5. Hermes Agent

> **The agent that grows with you.**

<p>
  <a href="https://github.com/NousResearch/hermes-agent"><img src="https://img.shields.io/github/stars/NousResearch/hermes-agent?style=for-the-badge&color=gold" alt="stars"></a>
  <a href="https://hermes-agent.nousresearch.com/docs/"><img src="https://img.shields.io/badge/Docs-nousresearch.com-blue?style=for-the-badge" alt="docs"></a>
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="MIT">
</p>

| Feature | Detail |
|---------|--------|
| **Learning Loop** | Auto-creates skills from experience, self-improves during use |
| **Memory** | Agent-curated + periodic nudges, FTS5 session search |
| **User Modeling** | Honcho dialectic modeling — deepens understanding over sessions |
| **Backends** | Local, Docker, SSH, Daytona, Singularity, Modal |
| **Serverless** | Hibernates when idle (~$0), wakes on demand |
| **Channels** | Telegram, Discord, Slack, WhatsApp, Signal |
| **Models** | 200+ via OpenRouter, Nous Portal, z.ai, Kimi, MiniMax |
| **Migration** | `hermes claw migrate` — imports OpenClaw settings |

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
source ~/.bashrc && hermes
```

---

### 6. KatmerCode

> **Claude Code inside Obsidian — academic research skills, inline diff editing, MCP support.**

<p>
  <a href="https://github.com/hkcanan/katmer-code"><img src="https://img.shields.io/github/stars/hkcanan/katmer-code?style=for-the-badge&color=gold" alt="stars"></a>
  <img src="https://img.shields.io/badge/platform-Desktop%20Only-orange?style=for-the-badge" alt="desktop">
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="MIT">
</p>

| Feature | Detail |
|---------|--------|
| **Integration** | Claude Code as Obsidian sidebar chat panel (via Agent SDK) |
| **Inline Diff** | Word-level track changes — accept/undo in editor |
| **Research Skills** | 7 academic slash commands |
| **MCP** | Auto-reads `~/.claude.json` server configs |
| **Reports** | HTML research reports viewable inside Obsidian |

**Academic Skills:**

| Command | Description |
|---------|-------------|
| `/peer-review` | 8-criteria manuscript evaluation with radar chart |
| `/cite-verify` | Cross-check references against CrossRef, Semantic Scholar, OpenAlex |
| `/lit-search` | Parallel search: arXiv, Semantic Scholar, PubMed, OpenAlex |
| `/citation-network` | Interactive citation graph with timeline |
| `/research-gap` | Temporal, methodological, thematic gap identification |
| `/journal-match` | Target journal suggestions based on reference profile |
| `/abstract` | Generate abstracts in 5 formats |

```bash
git clone https://github.com/hkcanan/katmer-code.git
cd katmer-code && npm install && npm run build
# Copy to <vault>/.obsidian/plugins/katmer-code/
```

---

## Comparison

<div align="center">

| Feature | OpenClaw | Paperclip | MiroFish | Scrapling | Hermes | KatmerCode |
|---------|:--------:|:---------:|:--------:|:---------:|:------:|:----------:|
| Multi-agent | 12-bot | Org chart | Thousands | - | Subagent | Single |
| Learning | Memory | - | Agent mem | Adaptive | Self-improve | - |
| Channels | 20+ | Dashboard | Web | CLI/MCP | 5+ | Obsidian |
| Cost control | Per-model | Per-agent | - | - | Usage | - |
| Scheduling | Cron | Heartbeat | - | Spider | Cron | - |
| Governance | Approval | Board | - | - | Approval | - |
| Self-hosted | Yes | Yes | Yes | Yes | Yes | Plugin |

</div>

---

## Use Cases

| Scenario | Recommended |
|----------|-------------|
| Daily AI assistant | **OpenClaw** |
| Multi-agent business automation | **Paperclip** + OpenClaw |
| OpenClaw alternative with learning | **Hermes Agent** |
| Market/opinion prediction | **MiroFish** |
| Web scraping & data collection | **Scrapling** |
| Academic writing in Obsidian | **KatmerCode** |

---

## License

This curation is MIT licensed. Each referenced project has its own license.

<p align="center">
  <sub>Curated by <a href="https://github.com/MadKangYu">@MadKangYu</a> — April 2026</sub>
</p>
