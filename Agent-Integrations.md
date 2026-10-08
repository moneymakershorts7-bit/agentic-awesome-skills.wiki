# ⚡ Agent Integrations & Setup Guide

Agentic Awesome Skills is designed for instant interoperability across the entire AI engineering landscape.

---

## 1. Claude Code
Claude Code natively discovers skills placed inside `~/.agents/skills/` or `.agents/skills/`.

```bash
# Option A: Symlink all skills globally
mkdir -p ~/.agents/skills
git clone https://github.com/moneymakershorts7-bit/agentic-awesome-skills.git ~/agentic-awesome-skills
ln -s ~/agentic-awesome-skills/skills/* ~/.agents/skills/

# Option B: Add per-project
cp -r ~/agentic-awesome-skills/skills/tdd-workflow ./agents/skills/
```

Claude Code commands:
- `/skill <name>`: Explicitly loads instructions into context.
- Automatic routing: Claude Code selects relevant skills based on intent and task keywords.

---

## 2. Google Jules (Autonomous Cloud Agent)
Google Jules is Google's cloud-based autonomous coding agent. Jules reads `AGENTS.md` at repository root to discover project commands, test suites, and standards.

### Running Jules via REST API
```bash
curl -s -X POST https://jules.googleapis.com/v1alpha/sessions \
  -H "x-goog-api-key: $JULES_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Implement comprehensive security tests for auth middleware",
    "sourceContext": {"source": "sources/github/moneymakershorts7-bit/agentic-awesome-skills"},
    "automationMode": "AUTO_CREATE_PR"
  }'
```

### Running Jules via Official CLI (`@google/jules`)
```bash
npm install -g @google/jules
jules login --no-launch-browser
jules remote new --session "Optimize caching layer"
```

---

## 3. Google Gemini CLI & Antigravity
Mount skills into Antigravity or Gemini CLI agent profiles:

```bash
# Antigravity skill directory
mkdir -p ~/.gemini/antigravity-cli/skills
cp -r skills/* ~/.gemini/antigravity-cli/skills/
```

Antigravity auto-loads skills matching your current coding goals, enforces security boundaries, and isolates risky executions.

---

## 4. Cursor & Windsurf
For Cursor IDE (`.cursorrules` or `.cursor/rules/`) and Windsurf (`.windsurfrules`):

```bash
# Export skills directly to Cursor Rules
python3 tools/scripts/export_cursor_rules.py --output .cursor/rules/
```

---

## 5. Kiro, OpenCode & Goose
All tools conforming to the open Agent Skill specification can directly mount the `skills/` directory. Each skill contains a standardized `SKILL.md` with YAML frontmatter:

```yaml
---
name: skill-name
description: Clear, action-oriented trigger description
allowed-tools:
  - Bash
  - Read
  - Write
---
```

---

[🔼 Back to Top](#-agent-integrations--setup-guide)
