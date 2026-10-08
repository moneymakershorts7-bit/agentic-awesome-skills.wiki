# 🤖 Google Jules Autonomous Sentinel

Google Jules (`https://jules.google`) serves as the primary autonomous cloud maintainer for the **Agentic Awesome Skills** repository.

---

## 🌟 Autonomous Roles

Jules runs on scheduled cron triggers and cloud dispatch webhooks to execute:
1. **Daily GitHub Discovery Scout (`06:00 UTC`)**: Discovers newly published Agent Skills and MCP servers on GitHub, staging candidates in `staging/discovery/`.
2. **Daily GitHub Wiki Synchronizer (`06:30 UTC`)**: Builds, validates, and synchronizes this complete GitHub Wiki from catalog ground truth.
3. **Continuous Security Auditing**: Runs multi-engine vulnerability scanning, AST-based malware checks, and Skillspector policy validation.
4. **CI/CD Auto-Healing & PR Triage**: Inspects failed Actions runs, addresses Dependabot security advisories, and generates atomic fix PRs.

---

## 🛠️ Jules REST API Integration

The repository uses Google Jules REST API `v1alpha` for headless continuous automation:

```bash
# Dispatch autonomous documentation sync
curl -s -X POST https://jules.googleapis.com/v1alpha/sessions \
  -H "x-goog-api-key: $JULES_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Act as Jules Documentation Maintainer. Execute python3 tools/scripts/generate_wiki.py --sync. Verify all 2,764+ skills and 59 bundles are properly indexed and formatted.",
    "title": "Daily Wiki & Documentation Sync",
    "sourceContext": {
      "source": "sources/github/moneymakershorts7-bit/agentic-awesome-skills",
      "githubRepoContext": {"startingBranch": "main"}
    },
    "automationMode": "AUTO_CREATE_PR"
  }'
```

---

## ⚙️ Maintenance CLI Integration (`skills-maintainer`)

Maintainers can interact with Jules directly from the repository terminal:

```bash
# Check Jules status
skills-maintainer jules version
skills-maintainer jules list --session

# Dispatch specialized sentinels
skills-maintainer jules discovery   # Daily GitHub Scout
skills-maintainer jules docs        # Wiki & Docs sync
skills-maintainer jules security    # Vulnerability & Malware audit
skills-maintainer jules ci-fix      # CI/CD heal
```

---

[🔼 Back to Top](#-google-jules-autonomous-sentinel)
