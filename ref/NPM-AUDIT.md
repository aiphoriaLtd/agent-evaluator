# npm audit: Comprehensive Technical Briefing

## Executive Summary

**npm audit** is a built-in Node.js package manager command that scans your project's dependency tree for publicly disclosed vulnerabilities. It compares installed package versions against the **npm Security Advisory Database**—a curated collection of CVEs (Common Vulnerabilities and Exposures) disclosed by package maintainers and security researchers. Unlike static code analysis (Semgrep) or runtime testing (Lighthouse), npm audit focuses on **supply chain risk**: is your dependency ecosystem trustworthy?

**Core Design Philosophy**: Shift-left dependency security—catch vulnerable packages before they're deployed.

---

## What npm audit Does

### Three Primary Functions

1. **Vulnerability Detection** — Identifies known CVEs in installed packages
2. **Severity Triaging** — Classifies risk level (critical, high, moderate, low, info)
3. **Remediation Guidance** — Suggests package version upgrades or patches

### Execution Flow

```
npm audit
    ↓
Read package-lock.json (or yarn.lock, pnpm-lock.yaml)
    ↓
Extract all installed package versions
    ↓
Query npm Security Advisory Database
    ↓
Match versions against known vulnerable ranges
    ↓
Return findings with:
    ├─ Package name & affected version range
    ├─ CVE ID & CVSS score
    ├─ Severity level
    ├─ Vulnerability description
    ├─ Patched version(s)
    └─ Number of dependents affected
    ↓
Generate report (human-readable or JSON)
```

---

## The npm Security Advisory Database

### Data Sources

The npm Security Advisory Database is populated from:

1. **npm Reports** — Package maintainers report vulnerabilities to npm directly
2. **NVD (National Vulnerability Database)** — Public CVEs from NIST
3. **GitHub Security Advisories** — Disclosed via GitHub platform
4. **Security Research** — Independent researchers finding issues in popular packages
5. **Coordinated Disclosure** — Vendors reporting issues under embargo

### Database Structure

Each advisory entry contains:

```json
{
  "cves": ["CVE-2024-1234"],
  "cvss": {
    "score": 7.5,
    "vector": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N"
  },
  "id": 12345,
  "title": "SQL Injection in mysql package",
  "description": "Unsanitized user input in query builder allows SQL injection",
  "published": "2024-03-15T12:00:00.000Z",
  "updated": "2024-04-01T18:30:00.000Z",
  "withdrawn": null,
  "references": ["https://github.com/mysqljs/mysql/issues/1234"],
  "access": "public",
  "severity": "high",
  "cwe": ["CWE-89"],
  "vulnerable_versions": "<5.2.0",
  "patched_versions": ">=5.2.0",
  "recommendation": "Update mysql to version 5.2.0 or later",
  "reported_by": "Security Researcher Team"
}
```

### CVSS Score Interpretation

**CVSS 3.1 Scale**:

```
0.0           → No vulnerability
0.1 – 3.9     → Low severity
4.0 – 6.9     → Medium severity
7.0 – 8.9     → High severity
9.0 – 10.0    → Critical severity
```

**Example Scores**:
- 3.1 → Information disclosure, limited impact
- 6.5 → Privilege escalation in specific scenario
- 8.6 → Authenticated remote code execution
- 9.8 → Unauthenticated remote code execution (critical)

---

## How npm audit Works

### Semantic Versioning & Ranges

npm audit understands **semantic versioning (semver)**:

```
1.2.3
├─ Major (1)   → Breaking changes
├─ Minor (2)   → New features, backward compatible
└─ Patch (3)   → Bug fixes only

Vulnerable range example:
  <5.2.0    → All versions before 5.2.0
  >=1.0.0 <2.0.0  → Between 1.0.0 and 2.0.0 (exclusive)
```

### Matching Logic

Given package.json:
```json
{
  "dependencies": {
    "express": "^4.17.1",  // Matches 4.17.1 – 4.x.x
    "lodash": "~3.10.1"    // Matches 3.10.x only
  }
}
```

And npm advisories:
```
Advisory A: express <4.18.0 has RCE
→ Your 4.17.1 IS vulnerable ✗

Advisory B: express <4.15.0 has SSRF
→ Your 4.17.1 is NOT vulnerable ✓
```

### Transitive Dependencies

npm audit **recursively scans** your entire dependency tree:

```
Your Project
├─ express (4.17.1)
│  ├─ body-parser (1.19.0)  ← Transitive
│  │  ├─ bytes (3.1.0)      ← Transitive
│  │  └─ iconv-lite (0.4.24) ← Transitive [VULNERABLE]
│  └─ ...
└─ lodash (3.10.1)
```

If `iconv-lite` has a known CVE, npm audit reports it even though you didn't explicitly install it.

---

## Output & Reporting

### Human-Readable Output

```bash
$ npm audit

                       === npm audit security report ===

# npm Advisories Report

 low           │ Denial of Service
 Package       │ lodash
 Patched in    │ >=4.17.21
 Dependency of │ express
 Path          │ express > lodash
 More info     │ https://github.com/advisories/GHSA-35jh-r3h4-6jhm

 high          │ Prototype Pollution
 Package       │ yargs-parser
 Patched in    │ >=13.1.2 || >=18.1.1 || >=21.0.1
 Dependency of │ webpack
 Path          │ webpack > yargs > yargs-parser
 More info     │ https://github.com/advisories/GHSA-p6mc-m646-g872

┌─────────────────────────────────────────┐
│ found 2 vulnerabilities                 │
│ low: 1, high: 1                         │
│ run `npm audit fix` to fix them, or `npm│
│ audit --audit-level=moderate` to set the│
│ exit code based on vulnerability level. │
└─────────────────────────────────────────┘
```

### JSON Output

```bash
$ npm audit --json
```

```json
{
  "auditReportVersion": 2,
  "vulnerabilities": {
    "lodash": {
      "name": "lodash",
      "range": "<4.17.21",
      "severity": "low",
      "via": [
        {
          "source": 1043991,
          "title": "Denial of Service in lodash",
          "url": "https://github.com/advisories/GHSA-35jh-r3h4-6jhm",
          "cves": ["CVE-2021-23337"]
        }
      ],
      "effects": [],
      "fixAvailable": {
        "name": "lodash",
        "version": "4.17.21",
        "isSemVerMajor": false
      }
    }
  },
  "metadata": {
    "vulnerabilities": {
      "info": 0,
      "low": 1,
      "moderate": 0,
      "high": 1,
      "critical": 0
    },
    "dependencies": 1234,
    "devDependencies": 567,
    "optionalDependencies": 0,
    "totalDependencies": 1801
  }
}
```

---

## Severity Levels & Remediation

### Severity Classifications

```
CRITICAL (9.0–10.0 CVSS)
├─ Unauthenticated remote code execution
├─ Complete system compromise
└─ Example: npm rc < 9.0 (shell injection in scripts)

HIGH (7.0–8.9 CVSS)
├─ Authenticated RCE or privilege escalation
├─ Major data exposure
└─ Example: express < 4.18.0 (query parser DoS)

MODERATE (4.0–6.9 CVSS)
├─ Limited unauthorized access
├─ Denial of service in specific scenarios
└─ Example: lodash < 4.17.21 (prototype pollution)

LOW (0.1–3.9 CVSS)
├─ Edge-case vulnerabilities
├─ Information disclosure
└─ Example: npm < 6.0 (sensitive data in logs)

INFO
└─ Security notices (deprecated packages, best practice recommendations)
```

### Remediation Strategies

#### **Strategy 1: Auto-Fix (if available)**

```bash
# Automatically bump vulnerable packages to patched versions
npm audit fix

# Dry run (show what would be changed)
npm audit fix --dry-run

# Update only production dependencies
npm audit fix --only=prod

# Update only dev dependencies
npm audit fix --only=dev
```

⚠️ **Risk**: `npm audit fix` may introduce breaking changes (major version bumps).

#### **Strategy 2: Manual Upgrade**

```bash
# Identify vulnerable package
npm audit --json | jq '.vulnerabilities'

# Update package manually
npm update express@4.18.2

# Verify fix
npm audit
```

#### **Strategy 3: Accept Risk (with documentation)**

```bash
# Run tests after accepting known vulnerability
npm audit --audit-level=moderate

# Set threshold: exit with error only for high/critical
npm audit --audit-level=high
```

#### **Strategy 4: Patch/Fork**

```bash
# Use npm patch to fix locally without upgrading
npm patch lodash@4.17.20

# Make changes in node_modules/lodash
# When done:
npm patch-commit ./patches/lodash+4.17.20.patch

# package.json now references patched version:
// "lodash": "4.17.20 (patched)"
```

---

## Integration with the Agent-Evaluator

### Dependency Pipeline Flow

In `dependency/run-review.sh`:

```bash
#!/bin/bash
# 1. Run npm audit
npm audit --json > npm-audit-output.json

# 2. Extract vulnerability metadata
jq '.metadata.vulnerabilities' npm-audit-output.json

# 3. Parse detailed findings
jq '.vulnerabilities | keys' npm-audit-output.json

# 4. Prepare remediation context
{
  echo "# Dependency Security Review"
  echo ""
  echo "## Package Tree"
  npm list --json | jq '.' > package-tree.json
  
  echo "## Vulnerabilities"
  jq '.vulnerabilities' npm-audit-output.json
  
  echo "## Prior Decisions"
  cat decisions.yml
  
} > combined-context.md

# 5. Invoke LLM agent
call_llm combined-context.md dependency-report.md

# 6. Store audit trail
echo "{\"timestamp\": \"$(date -u +%Y-%m-%dT%H:%M:%SZ)\", \"vulnerabilities\": $(jq '.metadata.vulnerabilities' npm-audit-output.json), \"report\": $(cat dependency-report.md | jq -Rs .)}" >> audit-log.jsonl
```

### LLM Agent Triage

The LLM agent contextualizes findings:

```markdown
# Vulnerability: lodash DoS (LOW)

## Finding
lodash <4.17.21 has Denial of Service vulnerability

## Risk Assessment
- **Actual Risk**: LOW
- **Reasoning**: 
  - Vulnerability requires specific input pattern (deeply nested objects)
  - Your app filters user input to max depth 10
  - lodash only used for internal utilities, not user data processing
  
- **CVSS Score**: 5.3 (moderate)
- **Real Impact**: LOW (in your context)

## Recommendation
DEFER: Patch on next major version bump
- Risk is context-mitigated in your codebase
- lodash@4.17.21 is 3+ years old; stability proven
- Major version bump (5.x) may introduce breaking changes
- Schedule re-review: June 2026

## Decision
Status: DEFERRED until 2026-06-20
```

---

## Advanced Audit Configuration

### .npmrc (npm Configuration)

```ini
# .npmrc - Audit settings

# Set audit level threshold (only fail on high/critical)
audit-level=high

# Enable audit fixes by default
audit-signatures=true

# Prevent audit from checking specific registries
# (useful for internal-only packages)
registry=https://registry.npmjs.org/
```

### npm audit with CI/CD

```bash
#!/bin/bash
# ci-audit.sh

# Exit codes:
# 0 = success
# 1 = vulnerabilities found at or above threshold

# Fail on critical only
npm audit --audit-level=critical

if [ $? -eq 0 ]; then
  echo "✅ No critical vulnerabilities"
else
  echo "❌ Critical vulnerabilities detected"
  exit 1
fi

# Generate report for artifact
npm audit --json > audit-report.json
```

### GitHub Actions Integration

```yaml
name: Dependency Security

on: [push, pull_request]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci  # Use package-lock.json, don't update
      
      - name: Run npm audit
        run: npm audit --audit-level=high
      
      - name: Generate audit report
        if: always()
        run: npm audit --json > audit-report.json
      
      - name: Upload report
        if: always()
        uses: actions/upload-artifact@v2
        with:
          name: audit-report
          path: audit-report.json
      
      - name: Comment on PR
        if: github.event_name == 'pull_request' && failure()
        uses: actions/github-script@v6
        with:
          script: |
            const fs = require('fs');
            const audit = JSON.parse(fs.readFileSync('audit-report.json', 'utf8'));
            const vulns = audit.metadata.vulnerabilities;
            
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `⚠️ Audit found vulnerabilities:\n- Critical: ${vulns.critical}\n- High: ${vulns.high}\n- Moderate: ${vulns.moderate}`
            });
```

---

## npm audit vs. Other Tools

### vs. Snyk

| Aspect | npm audit | Snyk |
|--------|-----------|------|
| **Setup** | Built-in; zero setup | CLI installation required |
| **Scope** | npm packages only | npm + pip + gradle + more |
| **Speed** | Fast (local database) | Slower (cloud API calls) |
| **Fixing** | `npm audit fix` | `snyk fix` (more sophisticated) |
| **UI** | CLI only | Web dashboard + CLI |
| **Cost** | Free | Free tier + paid enterprise |
| **Database** | npm Advisory DB only | NVD + multiple sources + custom rules |

**Use npm audit when**: Quick local scanning, npm-only projects, no external dependencies.
**Use Snyk when**: Multi-language projects, need advanced remediation, want web dashboard.

### vs. Dependabot

| Aspect | npm audit | Dependabot |
|--------|-----------|-----------|
| **Detection** | Runs on-demand | Continuous monitoring |
| **Output** | Vulnerability report | Automated PRs with updates |
| **Scope** | Known CVEs | Security + dependency freshness |
| **Fixing** | Manual or `npm audit fix` | Automatic PR generation |
| **Cost** | Free | Free (GitHub built-in) |

**Best Practice**: Use both
- Dependabot for continuous updates (auto-PR)
- npm audit in CI/CD for baseline enforcement

### vs. npm update

```bash
# npm update → checks for package updates (dependency freshness)
npm update    # Updates to latest within semver range

# npm audit → checks for KNOWN SECURITY VULNERABILITIES
npm audit     # Reports CVEs, may stay on old version if vulnerable range is patched
```

Different tools; different purposes.

---

## Understanding Vulnerability Ranges

### Example: Real-World Scenario

**Package.json**:
```json
{
  "dependencies": {
    "express": "^4.17.1",
    "body-parser": "1.19.2",
    "lodash": "*"
  }
}
```

**npm Audit Results**:
```
1. body-parser 1.19.2
   ├─ Vulnerability: Denial of Service
   ├─ Affected: <1.20.1
   ├─ Your Version: 1.19.2 [VULNERABLE]
   └─ Fix: npm install body-parser@1.20.1

2. express 4.17.1
   ├─ Dependency: body-parser < 1.19.3
   ├─ Affected: <1.19.3
   ├─ Transitive Version: 1.19.2 [VULNERABLE]
   └─ Fix: update body-parser (express depends on old version)

3. lodash *
   ├─ Installed: 4.17.20
   ├─ Vulnerability: Prototype Pollution
   ├─ Affected: <4.17.21
   ├─ Your Version: 4.17.20 [VULNERABLE]
   └─ Fix: npm install lodash@4.17.21
```

**How to Fix**:
```bash
# Option 1: Direct fix
npm install body-parser@1.20.1 lodash@4.17.21

# Option 2: Auto-fix (may bump dependencies)
npm audit fix

# Option 3: Update all (aggressive)
npm update
```

---

## Limitations & Considerations

### What npm audit Can't Do

1. **Zero-Day Vulnerabilities** — Only known, published CVEs
   ```
   If vulnerability disclosed TODAY and added to DB TODAY,
   npm audit TOMORROW will catch it.
   But npm audit TODAY won't know about it.
   ```

2. **Context-Aware Risk** — Can't assess if vulnerability is exploitable in your app
   ```
   Advisory: "SQL Injection in mysql package"
   
   Your App: Uses mysql for read-only queries from trusted sources
   npm audit: HIGH severity
   
   Actual Risk: LOW (in your context)
   ```

3. **Code Flow Analysis** — Can't trace if vulnerable code path is reachable
   ```
   Package: lodash
   Vulnerability: Prototype pollution via _.merge()
   
   Your App: Never calls _.merge()
   npm audit: Still reports it
   ```

4. **Runtime Vulnerabilities** — Only checks known CVEs, not logic flaws
   ```
   Your dependency has a business logic bug (not a CVE)
   npm audit: Won't catch it
   ```

### False Positives & Fatigue

npm audit can report vulnerabilities that are:
- **Not exploitable in your context** (e.g., requires authentication you have)
- **Already mitigated** (e.g., firewall blocks the attack vector)
- **Low-risk** (e.g., info disclosure in non-sensitive data)

This leads to **alert fatigue** if not managed:

```bash
# Before: 143 vulnerabilities 😱
npm audit

# After: Using decisions.yml to suppress accepted risks
# Use agent-evaluator's decision tracking to document why each is accepted
```

---

## Best Practices

### 1. Audit Regularly

```bash
# Weekly in development
npm audit

# Automated in CI/CD
# See GitHub Actions example above
```

### 2. Understand Before Fixing

```bash
# DON'T: Blindly run npm audit fix
npm audit fix  # ❌ May break things

# DO: Review what would change
npm audit fix --dry-run

# Understand each CVE
npm audit --json | jq '.vulnerabilities' | less

# Test after fix
npm test
npm audit fix
npm test again
```

### 3. Track Decisions

```yaml
# decisions.yml - in dependency/ folder
decisions:
  - id: "CVE-2021-23337-lodash"
    package: lodash
    severity: low
    status: accepted
    rationale: |
      Prototype pollution via _.merge() requires attacker control
      of deeply nested objects. Our app filters input to max depth 3.
      Risk acceptable in current context.
    accepted_by: security-team
    date: 2026-05-20
    review_by: 2026-08-20  # Re-assess in 3 months
  
  - id: "CVE-2024-1234-express"
    package: express
    severity: critical
    status: pending_fix
    rationale: |
      Remote code execution; working on fix.
      Upgraded to 4.18.2 (patched).
      Awaiting QA confirmation.
    accepted_by: engineering
    date: 2026-05-15
```

### 4. Use Audit Levels in CI/CD

```bash
# Development: Allow low/moderate
npm audit --audit-level=moderate

# Staging: Allow high only
npm audit --audit-level=high

# Production: Zero tolerance
npm audit --audit-level=critical
```

### 5. Keep package-lock.json

```bash
# ALWAYS commit package-lock.json
git add package-lock.json

# This ensures:
# ✓ Reproducible installs
# ✓ Consistent audit results
# ✓ Security reviews include exact versions
```

---

## Real-World Examples

### Example 1: Transitive Dependency with No Direct Fix

```bash
$ npm audit

Package: express
Severity: high
Affected: <4.18.0
Your Version: 4.17.1

Path: express > body-parser > iconv-lite (0.4.24)
Issue: Remote code execution via buffer overflow
```

**Situation**:
- Your package.json has: `"express": "^4.17.1"`
- You can't directly install a newer iconv-lite
- express@4.17.x depends on iconv-lite@0.4.x

**Solutions**:
```bash
# Option 1: Force override (risky)
npm install iconv-lite@0.4.25 --force

# Option 2: Upgrade express (may break API)
npm install express@4.18.2
npm test  # Verify compatibility

# Option 3: Patch and document
npm patch iconv-lite@0.4.24
# Fix in node_modules, then commit patch file
npm patch-commit ./patches/iconv-lite+0.4.24.patch
```

### Example 2: Accepted Risk with Timeline

```yaml
# dependencies/decisions.yml
decisions:
  - id: "lodash-dos-context-mitigated"
    package: lodash
    vulnerability: "Denial of Service via deeply nested object"
    cvss: 5.3
    cves: ["CVE-2021-23337"]
    status: accepted
    reason: |
      lodash only used for internal utilities.
      User input is validated: max depth 5, max keys 100.
      DoS vector requires 1000+ nested levels.
      Risk is context-mitigated.
    
    # Decision tracking
    decided_by: engineering-team
    date: 2026-05-20
    expires: 2026-08-20  # 3-month review cycle
    
    # Escalation path
    can_override: security-lead
```

---

## Troubleshooting

### "npm audit fix leaves unfixed vulnerabilities"

```bash
# Some vulnerabilities have no patch available
npm audit

# If "fixAvailable: false":
# ├─ Package maintainer hasn't released a patch yet
# ├─ Vulnerability may be disputed
# └─ You must manually upgrade or accept risk

# Solution: Monitor issue and upgrade when patch available
npm audit > baseline.json
# Check periodically
npm audit > current.json
```

### "npm audit fix breaks my app"

```bash
# npm audit fix may perform major version bumps
npm audit fix --dry-run  # Always check first

# Roll back and fix manually
git checkout package.json package-lock.json
npm ci

# Fix each package individually with testing
npm install package-name@fixed-version
npm test
```

### "High false positive rate in my project"

```bash
# Document decisions in decisions.yml
# Use audit-level to suppress noise in CI/CD
npm audit --audit-level=high  # Only fail on high/critical

# Combine with automated decision tracking
npm audit --json | jq '.vulnerabilities | keys'
# Cross-reference against decisions.yml before reporting
```

---

## Key Takeaways

✅ **Strengths**:
- Built-in to npm (zero setup)
- Fast local scanning
- Good database coverage for npm packages
- Integrates well with CI/CD
- Free and open-source
- Excellent for catching transitive vulnerabilities

⚠️ **Weaknesses**:
- Only npm; doesn't cover other languages
- Context-unaware (reports all known vulns)
- False positives from non-exploitable vulns
- Can't fix zero-days
- May suggest breaking changes

🎯 **Best Used For**:
- Automated dependency security gates
- Supply chain risk assessment
- Compliance auditing (inventory of known vulns)
- Shift-left security (catch issues early)
- CI/CD pipeline validation
- Combined with manual LLM triage (as in agent-evaluator)

---

## Integration with Agent-Evaluator

In your `dependency/` pipeline, npm audit feeds into an LLM agent that:

1. **Contextualizes risk** — Understands your app architecture
2. **Prioritizes by exploitability** — Not all CVEs are equal
3. **Suggests remediation** — Update vs. patch vs. accept vs. defer
4. **Tracks decisions** — Prevents alert fatigue and audit loops
5. **Monitors expiration** — Re-reviews deferred decisions periodically

This **human-in-the-loop** approach turns noisy vulnerability data into actionable security posture improvement.

---

## References

- **npm audit CLI**: https://docs.npmjs.com/cli/audit
- **npm Security Advisories**: https://www.npmjs.com/advisories
- **CVE Details**: https://www.cvedetails.com/
- **CVSS Calculator**: https://www.first.org/cvss/calculator/3.1
- **Snyk Vulnerability DB**: https://snyk.io/vuln/
