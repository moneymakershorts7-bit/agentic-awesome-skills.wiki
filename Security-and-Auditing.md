# 🔒 Security, Safety & Auditing Policies

Security is a first-class requirement across all **2,764** skills in this repository.

---

## 🛡️ Three-Tier Security Architecture

Every skill in Agentic Awesome Skills is audited and assigned a security classification:

| Risk Rating | Definition | Policy & Enforcement |
| :---: | :--- | :--- |
| `SAFE` | Safe, deterministic local operations (reading files, code analysis, pure computation). | Permitted without restrictions. |
| `AUDIT_REQUIRED` | Requires external network access, package installations, or cloud credentials. | Must declare `allowed-domains`, `allowed-tools`, and pass Skillspector baseline checks. |
| `BLOCKED` | Malicious patterns, data exfiltration, obfuscation, or unauthorized remote access. | Immediately quarantined and barred from the catalog. |

---

## 🔍 Continuous Auditing Engines

1. **Malware & Supply-Chain Scanner (`tools/scripts/malware_scanner.py`)**:
   - Analyzes Python, JavaScript, and shell scripts using AST parsing.
   - Detects reverse shells, socket exfiltration, unquoted command injections, and suspicious obfuscation.
   
2. **Skillspector Baseline Validation**:
   - Evaluates data flows against declared permissions.
   - Enforces strict Least-Privilege boundaries.

3. **Validation Test Suite**:
   ```bash
   # Run full security and integrity audit
   npm run validate:strict
   npm run security:malware
   npm run security:scan:strict
   ```

---

[🔼 Back to Top](#-security-safety--auditing-policies)
