# Agent Evaluator

**Automated, LLM-powered code quality evaluation for agentic coding pipelines.**

A portable review system that combines static analysis tools with specialised LLM agents to detect security vulnerabilities, accessibility failures, dependency risks, performance regressions, documentation drift, and code consistency issues — designed to run as a final validation step after AI-assisted code generation.

---

## Why This Exists

AI coding agents produce code quickly, but they systematically miss certain categories of defect: security misconfigurations, accessibility gaps, supply chain risks, and subtle logic flaws. This evaluator acts as a "belt and braces" layer — an independent second opinion that catches what the primary coding agent missed before code reaches production.

The system is:
- **Tool-augmented** — uses Semgrep, axe-core, Lighthouse, and npm audit for deterministic baseline checks
- **LLM-augmented** — specialist prompt-driven agents triage findings, reduce noise, and catch issues beyond tool detection
- **Decision-aware** — maintains persistent decision logs to prevent alert fatigue and honour prior triaging
- **Longitudinal** — tracks review history for trajectory analysis (are things getting better or worse?)

---

## Architecture

![How It Works — From codebase to actionable reports](ref/how-it-works.png)

Each pipeline follows the same five-stage pattern:

1. **Static scan** — deterministic tool produces structured JSON (Semgrep, axe-core, npm audit, Lighthouse)
2. **Context assembly** — combines tool output + source code + project context + decisions + audit history
3. **LLM agent** — specialist prompt produces a structured, actionable review report
4. **Report storage** — timestamped markdown saved to `reports/`
5. **Audit trail** — JSONL entry appended for longitudinal tracking

---

## Six Review Pipelines

| Pipeline | Scanner | Detects |
|----------|---------|---------|
| **Security** | Semgrep | OWASP Top 10, secrets, auth flaws, injection, SSRF |
| **Accessibility** | axe-core (via Playwright) | WCAG 2.1 AA violations, keyboard traps, contrast failures |
| **Dependency** | npm audit¹ | Known CVEs, supply chain risk, licence issues |
| **Performance** | Lighthouse | Core Web Vitals regressions, bundle bloat, render-blocking resources |
| **Documentation** | (source analysis) | Stale docs, undocumented APIs, README drift |
| **Consistency** | (source analysis) | Pattern divergence, convention violations, naming inconsistency |

¹ *Currently npm audit only. See [Known Limitations](#known-limitations) below for cross-language alternatives.*

---

## Quick Start

```bash
# Copy evaluator/ into any project
cp -r evaluator/ /path/to/your-project/evaluator/

# Configure for your project
cd evaluator && cp config.sh config.local.sh && vim config.local.sh

# Smart mode: auto-detect changes, run relevant pipelines
./evaluator/run.sh

# Full review: all pipelines
./evaluator/run.sh --all

# Single pipeline
./evaluator/run.sh --only security

# Dry run: see what would trigger
./evaluator/run.sh --dry-run
```

---

## Prerequisites

| Tool | Purpose | Install |
|------|---------|---------|
| `gh` CLI (authenticated) | LLM via GitHub Copilot | `brew install gh && gh auth login` |
| `python3` | JSON payload construction | Usually pre-installed |
| `semgrep` | Security SAST | `brew install semgrep` |
| Playwright + Chromium | Accessibility scanning | `npx playwright install chromium` |
| Lighthouse | Performance auditing | `npm i -g lighthouse` |

**LLM Provider Priority**: GitHub Copilot → Anthropic API → OpenAI API → Manual mode

---

## Integration Target: NightShift

This evaluator is designed to integrate into **NightShift** (an existing agentic coding system) as a post-generation validation step. See [specifications-for-cory.md](specifications-for-cory.md) for the full integration specification.

---

## Repository Structure

```
evaluator/              ← Portable evaluation framework (copy this into any project)
  run.sh               ← Master orchestrator
  config.sh            ← Project-specific configuration
  _lib/                ← Shared utilities (LLM calls, audit trail)
  security/            ← Security pipeline (Semgrep + LLM)
  accessibility/       ← Accessibility pipeline (axe-core + LLM)
  dependency/          ← Dependency pipeline (npm audit + LLM)
  performance/         ← Performance pipeline (Lighthouse + LLM)
  documentation/       ← Documentation pipeline (source analysis + LLM)
  consistency/         ← Consistency pipeline (source analysis + LLM)

demo-todo-app/         ← Intentionally flawed demo app for testing evaluator
ref/                   ← Technical reference briefings on scanning tools
```

---

## Known Limitations

### Dependency scanning is npm-only

The current implementation uses `npm audit` exclusively for dependency vulnerability scanning. This limits coverage to JavaScript/Node.js projects. Future versions should support cross-language dependency auditing.

Recommended alternatives for other ecosystems:

| Language | Tool | Notes |
|----------|------|-------|
| Python | `pip-audit` | Official, maintained by PyPA |
| Go | `govulncheck` | Built into Go 1.21+ |
| Rust | `cargo-audit` | Fast, uses RustSec DB |
| Java | OWASP Dependency-Check | NVD + multiple sources |
| Ruby | `bundler audit` | Built into Bundler |
| PHP | `composer audit` | Built into Composer 2.5+ |
| C/C++ | Trivy | Filesystem/binary scanning |
| Any | Trivy or Snyk | Cross-language universal scanners |

See [ref/NPM-AUDIT.md](ref/NPM-AUDIT.md) and [ref/AUDIT-TOOLS-ACROSS-LANGUAGES.md](ref/AUDIT-TOOLS-ACROSS-LANGUAGES.md) for detailed comparison and feature matrix of all options.

---

## Documentation

- **[specifications-for-cory.md](specifications-for-cory.md)** — Full system specification for NightShift integration
- **[evaluator/README.md](evaluator/README.md)** — Detailed pipeline usage and configuration

### Reference Briefings (`ref/`)

Detailed technical documentation on each scanning tool used in the evaluator:

- **[ref/SEMGREP.md](ref/SEMGREP.md)** — SAST tool: OWASP Top 10 mapping, rule structure, language support
- **[ref/AXE-CORE.md](ref/AXE-CORE.md)** — Accessibility engine: WCAG 2.1 coverage, rule types, integration patterns
- **[ref/LIGHTHOUSE.md](ref/LIGHTHOUSE.md)** — Performance auditing: Core Web Vitals, scoring, throttling methodology
- **[ref/NPM-AUDIT.md](ref/NPM-AUDIT.md)** — Dependency scanning: CVSS scoring, remediation strategies, CI/CD integration
- **[ref/AUDIT-TOOLS-ACROSS-LANGUAGES.md](ref/AUDIT-TOOLS-ACROSS-LANGUAGES.md)** — Cross-language audit tool comparison and feature matrix
