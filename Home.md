# 🇨🇭 Agentic Awesome Skills Wiki (Swiss Army Knife Edition)

Welcome to the official **Agentic Awesome Skills — Swiss Army Knife Edition** Knowledge Base and Developer Wiki!

The all-in-one **Swiss Army Knife for AI Coding Agents**: 2,764+ verified agent skills, 59 curated domain bundles, 1,321 free developer tools, Model Context Protocol (MCP) integrations, AST malware protection, and autonomous Google Jules maintenance.

*An autonomous, hardened distribution modified and maintained by **The Machine** (`moneymakershorts7-bit`), continuously synced with upstream `sickn33/agentic-awesome-skills`.*

[![Skills Total](https://img.shields.io/badge/Verified_Skills-2868+-blue.svg)](Skills-Catalog)
[![Curated Bundles](https://img.shields.io/badge/Curated_Bundles-59+-green.svg)](Editorial-Bundles)
[![Free Dev Tools](https://img.shields.io/badge/Free_Dev_Tools-1321+-orange.svg)](Free-For-Dev-Directory)
[![Version](https://img.shields.io/badge/Edition-Swiss_Army_Knife_V18.12.0-purple.svg)](https://github.com/moneymakershorts7-bit/agentic-awesome-skills/releases)
[![License](https://img.shields.io/badge/License-MIT-brightgreen.svg)](https://github.com/moneymakershorts7-bit/agentic-awesome-skills/blob/main/LICENSE)

---

## 🚀 Quick Navigation

| Section | Description |
| :--- | :--- |
| 📚 **[Skills Catalog](Skills-Catalog)** | Complete browsable directory of all **2,868** indexed skills grouped by category. |
| 📦 **[Editorial Bundles](Editorial-Bundles)** | **59** curated domain stacks (DevOps, Security, Mobile, AI/ML, Fullstack). |
| 🔭 **[Daily Discovery Log](Daily-Discovery)** | Daily automated scouting reports of newly released skills & MCP servers. |
| 🆓 **[Free-For-Dev Directory](Free-For-Dev-Directory)** | Indexed knowledge base of **1,321** developer tools with free tiers. |
| 🤖 **[Agent Integrations](Agent-Integrations)** | Setup instructions for Claude Code, Google Jules, Gemini CLI, Cursor, Windsurf, Devin, Kiro. |
| 🛡️ **[Google Jules Sentinel](Google-Jules-Sentinel)** | Documentation of Google Jules autonomous cloud maintenance agent and workflows. |
| 🔒 **[Security & Auditing](Security-and-Auditing)** | Security scanning, AST-based malware detection, Skillspector integration. |
| 🤝 **[Contributing Guide](Contributing-and-Maintainer-Guide)** | How to build skills, frontmatter standards, local testing, and Conventional Commits. |

---

## ⚡ Instant Setup for AI Coding Agents

Agentic Awesome Skills works out-of-the-box with all leading AI developer tools:

### 1. Claude Code
Install skills directly into your global or project agent directory:
```bash
# Clone or link skills to ~/.agents/skills/ or project .agents/skills/
git clone https://github.com/moneymakershorts7-bit/agentic-awesome-skills.git
cp -r agentic-awesome-skills/skills/* ~/.agents/skills/
```

### 2. Google Jules (Autonomous Cloud VM)
Configure your repository with an `AGENTS.md` file referencing the Jules maintainer directives:
```bash
# Dispatch autonomous background coding tasks to Jules
curl -s -X POST https://jules.googleapis.com/v1alpha/sessions \
  -H "x-goog-api-key: $JULES_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Review and update repository dependencies",
    "sourceContext": {"source": "sources/github/moneymakershorts7-bit/agentic-awesome-skills"},
    "automationMode": "AUTO_CREATE_PR"
  }'
```

### 3. Google Gemini CLI & Antigravity
Mount skills dynamically in Antigravity or Gemini CLI workspaces:
```bash
# Symlink skills into active workspace
ln -s /path/to/agentic-awesome-skills/skills ~/.gemini/skills
```

### 4. Cursor / Windsurf / Devin / Roo Code / Goose
Point your custom rule/skills directory to the `skills/` folder or import specific bundles using AAS CLI:
```bash
npx agentic-awesome-skills bundle install aas-security-operations
```

---

## 🏗️ Architecture & Security Principles

1. **Progressive Disclosure**: Keep skill files concise (< 300 lines) and link detailed references to `references/`.
2. **Deterministic Tool-First Gate**: Mechanical operations (formatting, conversions, OCR) use industry CLI tools instead of wasteful LLM tokens.
3. **Strict Grounding & Veracity**: Zero hallucination, absolute factual verification, and honest error reporting.
4. **Autonomous Sentinel**: Daily discovery scouts GitHub and Google Jules continuously heals, verifies, and updates documentation.

> ℹ️ *Wiki synchronized automatically on 2026-11-02 by **The Machine** & Google Jules Maintainer Sentinel.*
