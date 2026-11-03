# 🤝 Contributing & Maintainer Guide

We welcome contributions of new Agent Skills, MCP server definitions, curated bundles, and documentation improvements!

---

## 📝 Skill Specification Standards

Every skill folder must contain a `SKILL.md` conforming to the specification:

```markdown
---
name: your-skill-name
description: Concise, action-oriented explanation of what this skill does and when to invoke it.
license: MIT
risk: safe
source: community
date_added: '2026-11-03'
allowed-tools:
  - Read
  - Write
  - Bash
---

# Your Skill Title

## When to Use
- Detailed triggers and use cases...

## Instructions & Workflows
- Concrete operational steps...

## Limitations
- Explicit boundaries...
```

---

## 🧪 Local Testing & Verification Workflow

Before submitting a Pull Request:

```bash
# 1. Validate skill frontmatter and directory structure
npm run validate

# 2. Run security and malware scans
npm run security:malware
npm run security:scan

# 3. Update index and catalog
npm run chain

# 4. Verify GitHub Actions workflow integrity
npm run lint:workflows
```

---

## 🏷️ Conventional Commits Standard

All commits must follow Conventional Commits:
- `feat(skill-name): add new skill for X`
- `fix(skill-name): correct parameter parsing`
- `security(skill-name): restrict allowed network domains`
- `docs(wiki): update catalog and discovery logs`

---

[🔼 Back to Top](#-contributing--maintainer-guide)
