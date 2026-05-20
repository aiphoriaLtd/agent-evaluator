# Specification: Code Evaluation Pipeline for NightShift Integration

**Author:** Donal Phipps  
**Date:** 20 May 2026  
**Status:** Draft  
**Audience:** Cory (NightShift maintainer)  
**Purpose:** Enable rebuilding/integrating this evaluation capability into NightShift without dependency on the original shell implementation

---

## 1. Problem Statement

### 1.1 What Problem Does This Solve?

AI coding agents (Copilot, Claude, etc.) systematically produce code with blind spots:

- **Security**: Hardcoded credentials, injection vulnerabilities, missing auth checks, overly permissive CORS
- **Accessibility**: Missing alt text, keyboard traps, contrast failures, no ARIA labels
- **Supply Chain**: Introducing packages with known CVEs, abandoned maintainers, licence conflicts
- **Performance**: Render-blocking scripts, unoptimised images, excessive bundle size, layout shift
- **Consistency**: Diverging patterns across the codebase, naming inconsistencies
- **Documentation**: Code changes that make existing docs inaccurate

These defects are rarely caught during generation because the coding agent is focused on *functionality*, not *quality assurance*. They compound over time if not addressed.

### 1.2 Solution: Belt-and-Braces Evaluation

Run a **separate, independent evaluation pass** after the coding agent finishes its work. This evaluation:

1. Uses **deterministic static analysis tools** for objective baseline checks
2. Augments tool findings with **specialist LLM agents** that understand context, triage noise, and catch what tools miss
3. Produces **structured, actionable reports** with specific file/line references and fix guidance
4. Maintains **persistent decision memory** so known-acceptable findings don't create alert fatigue
5. Tracks **trajectory over time** so teams can see whether quality is improving or regressing

### 1.3 Integration Model

In the NightShift pipeline, the evaluator runs as the **final step** after the coding agent completes its task:

```
User Request
    ↓
NightShift Coding Agent (generates/modifies code)
    ↓
Code committed to branch
    ↓
┌──────────────────────────────────────────────┐
│  EVALUATION PIPELINE (this specification)     │
│                                               │
│  1. Detect what changed                       │
│  2. Run relevant static scanners              │
│  3. Assemble context + prior decisions        │
│  4. Invoke specialist LLM agents              │
│  5. Produce reports + update audit trail      │
│  6. Return summary to NightShift              │
└──────────────────────────────────────────────┘
    ↓
NightShift decides: auto-fix / flag for human / pass
```

---

## 2. System Overview

### 2.1 Core Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ORCHESTRATOR                               │
│                                                              │
│  Input:  Git diff (or --all flag)                           │
│  Logic:  Match changed files against patterns               │
│  Output: List of pipelines to execute                       │
└────────┬─────────┬──────────┬──────────┬──────────┬─────────┘
         │         │          │          │          │
    ┌────▼──┐ ┌───▼───┐ ┌───▼────┐ ┌───▼───┐ ┌───▼────┐ ┌────────┐
    │Secur- │ │Access-│ │Depend- │ │Perfor-│ │Documen-│ │Consist-│
    │ity    │ │ibility│ │ency   │ │mance  │ │tation  │ │ency    │
    └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘ └───┬───┘
        │         │         │         │         │         │
    ┌───▼─────────▼─────────▼─────────▼─────────▼─────────▼───┐
    │                    SUMMARY AGENT                           │
    │  Synthesises all pipeline reports into executive summary  │
    └──────────────────────────────────────────────────────────┘
```

### 2.2 Pipeline Anatomy (Common Pattern)

Every pipeline follows identical structure. Only the scanner and prompt differ:

```
┌─────────────────────────────────────────────┐
│  Pipeline: {domain}                         │
│                                             │
│  Stage 1: SCAN                              │
│    Tool: {scanner} → structured JSON output │
│                                             │
│  Stage 2: CONTEXT ASSEMBLY                  │
│    Inputs:                                  │
│      • Scanner output (JSON)                │
│      • Source code files (changed or all)   │
│      • inject-context.md (project context)  │
│      • decisions.yml (prior decisions)      │
│      • audit-log.jsonl (run history)        │
│      • Last N reports (for trajectory)      │
│    Output: Single context payload           │
│                                             │
│  Stage 3: LLM AGENT CALL                   │
│    Input: System prompt + context payload   │
│    Output: Structured markdown report       │
│                                             │
│  Stage 4: REPORT STORAGE                   │
│    Format: {date}-{label}.md                │
│    Location: {pipeline}/reports/            │
│                                             │
│  Stage 5: AUDIT TRAIL                      │
│    Extract summary metadata from report     │
│    Append JSONL entry to audit-log.jsonl    │
└─────────────────────────────────────────────┘
```

---

## 3. Functional Requirements

### 3.1 Orchestrator

| ID | Requirement | Priority |
|----|-------------|----------|
| O-1 | Detect changed files via `git diff` against a configurable base ref | Must |
| O-2 | Match changed files against configurable regex patterns per pipeline | Must |
| O-3 | Support modes: `smart` (auto-detect), `all` (every pipeline), `only {name}` (single) | Must |
| O-4 | Support `--dry-run` to show what would execute without running | Should |
| O-5 | Support `--since {ref}` to override the comparison point | Should |
| O-6 | Maintain a marker file (`.last-review-sha`) to remember last reviewed commit | Should |
| O-7 | After all pipelines complete, run the Summary Agent to produce a unified report | Must |
| O-8 | Exit with non-zero code if any pipeline finds critical/high severity issues | Should |
| O-9 | Support a `--description` label for report filenames | Should |

### 3.2 Change Detection Patterns

Each pipeline activates when changes touch specific file paths. Patterns are configurable per-project:

| Pipeline | Default Trigger Patterns |
|----------|--------------------------|
| Security | `src/app/api/`, `middleware.ts`, `src/lib/auth`, `src/lib/db`, `**/migrations/`, `prisma/`, `drizzle/` |
| Accessibility | `src/components/`, `page.tsx`, `layout.tsx`, `globals.css` |
| Dependency | `package.json`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `requirements.txt`, `go.sum` |
| Performance | `next.config`, `vite.config`, `webpack.config`, `page.tsx`, `src/components/`, `public/` |
| Documentation | `docs/`, `AGENTS.md`, `README.md`, `migrations/`, `src/app/api/`, `src/lib/` |
| Consistency | `src/app/api/`, `src/lib/`, `src/components/`, `page.tsx` |

### 3.3 Static Scanners

| Pipeline | Tool | Input | Output |
|----------|------|-------|--------|
| Security | Semgrep | Source tree | `semgrep-output.json` |
| Accessibility | axe-core (via headless browser) | Running dev server | `axe-scan-output.json` |
| Dependency | npm audit (or equivalent) | `package-lock.json` | `npm-audit-output.json` |
| Performance | Lighthouse | Running dev server | `lighthouse-output.json` |
| Documentation | (none — source analysis only) | Source files | — |
| Consistency | (none — source analysis only) | Source files | — |

#### 3.3.1 Semgrep Configuration

- **Rule sets**: `p/owasp-top-ten`, `p/typescript`, `p/secrets` (configurable)
- **Output format**: JSON
- **Pro rules**: Used when `SEMGREP_APP_TOKEN` is set; falls back to open-source rules

#### 3.3.2 axe-core Configuration

- **Engine**: axe-core 4.x injected into Playwright-controlled Chromium
- **Standards**: `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`, `best-practice`
- **Pages**: Configurable list of URL paths to scan
- **Requires**: Running development server

#### 3.3.3 Lighthouse Configuration

- **Categories**: Performance (primary), Accessibility, Best Practices
- **Output format**: JSON
- **Requires**: Running development server

#### 3.3.4 npm audit Configuration

- **Output format**: JSON (`npm audit --json`)
- **Scope**: All dependencies (production + dev)

> **⚠️ Known Limitation:** The current implementation only supports `npm audit` for JavaScript/Node.js projects. This is a recognised gap. Future versions should support cross-language dependency scanning via tools like `pip-audit` (Python), `govulncheck` (Go), `cargo-audit` (Rust), or universal scanners like Trivy or Snyk. See `ref/AUDIT-TOOLS-ACROSS-LANGUAGES.md` for a full feature comparison of alternatives.

### 3.4 Context Assembly

The context payload sent to each LLM agent is assembled from:

| Component | Purpose | Format |
|-----------|---------|--------|
| **System prompt** | Agent identity, reasoning process, output format | Markdown (role definition) |
| **Scanner output** | Deterministic findings | JSON (embedded in payload) |
| **Source code** | Files under review (changed files or full source) | Raw source code |
| **inject-context.md** | Project-specific architecture, constraints, threat model | Markdown (user-authored) |
| **decisions.yml** | Prior triaging decisions (accepted/suppressed/deferred) | YAML |
| **Audit history** | Prior run summaries for trajectory analysis | JSONL |
| **Prior reports** | Last N full reports for comparison | Markdown |
| **Metadata** | Date, git SHA, decision count, dirty state | Structured text |

#### 3.4.1 inject-context.md (Project Context)

This is the single most important customisation point. Each project provides domain context:

```markdown
# Project Context

## Architecture
- Next.js 15 app router, deployed on Vercel
- Authentication via Supabase Auth (PKCE flow)
- Database: PostgreSQL with RLS policies

## Sensitivity
- Handles user PII (names, emails)
- No payment processing
- Multi-tenant (data isolation critical)

## Known Constraints
- Must support IE11 for accessibility audits
- Third-party widget cannot be modified
```

### 3.5 LLM Agent Specification

#### 3.5.1 Provider Priority

The system supports multiple LLM providers with automatic fallback:

1. **GitHub Copilot** (via `gh auth token` + Copilot API) — uses existing subscription
2. **Anthropic API** (direct) — requires `ANTHROPIC_API_KEY`
3. **OpenAI API** (direct) — requires `OPENAI_API_KEY`
4. **Manual mode** — assembles context for manual paste into any chat interface

#### 3.5.2 Model Selection

- Default: `claude-opus-4.6` (via Copilot)
- Overridable via `REVIEW_MODEL` environment variable
- Each provider has its own default when Copilot is unavailable

#### 3.5.3 Agent Prompt Requirements

Each specialist agent prompt MUST define:

1. **Identity & Mandate** — who the agent is, what it's responsible for
2. **Input specification** — what data it receives and what's optional
3. **Reasoning process** — step-by-step methodology (not just "find issues")
4. **Severity calibration** — explicit definitions for critical/high/medium/low/info
5. **Output format** — structured template that every finding must follow
6. **Anti-patterns** — what not to do (prevents common LLM failure modes)
7. **Self-check** — verification steps before final output

#### 3.5.4 Security Agent Specifics

The security agent uses an adversarial thinking model:

- Applies OWASP ASVS (Application Security Verification Standard) checklist
- Constructs concrete attack paths for every finding
- **Does NOT duplicate Semgrep findings** — instead triages them (confirm/dismiss/enhance)
- Focuses on what Semgrep *cannot* catch: logic flaws, auth design, data flow, architectural issues
- Every finding must include: file/line, attack path, evidence, specific fix, retest method

#### 3.5.5 Accessibility Agent Specifics

- Prioritises violations by user impact (not just WCAG level)
- Identifies patterns that automated tools miss: focus management, state communication, keyboard navigation flows
- Cross-references axe-core incomplete findings with source code
- Classifies issues by affected user group (screen reader, keyboard-only, low vision, cognitive)

#### 3.5.6 Dependency Agent Specifics

- Contextualises CVEs by actual exploitability in the project
- Distinguishes between: "this code path is reachable" vs "we never call this function"
- Considers transitive dependency depth (direct vs buried transitive)
- Evaluates real-world exploitation (published exploits vs theoretical)
- Recommends: fix immediately / defer with timeline / accept with documented rationale

#### 3.5.7 Performance Agent Specifics

- Evaluates against Google Core Web Vitals thresholds
- Identifies framework-specific optimisation opportunities (e.g. Next.js Server Components, dynamic imports)
- Analyses bundle composition and identifies code splitting opportunities
- Considers real-world loading conditions (4G simulation, mid-tier device)

#### 3.5.8 Summary Agent

After all pipelines complete, a coordinator agent:

- Synthesises findings across pipelines
- Deduplicates issues that appear in multiple reports
- Ranks top 5-10 priority actions by impact
- Identifies cross-cutting themes
- Assesses trajectory (improving/stable/regressing)
- Produces executive summary for engineering lead

### 3.6 Decision Memory System

#### 3.6.1 Purpose

Prevents alert fatigue by remembering prior triaging decisions. Without this, the same low-risk finding would be re-reported every single run.

#### 3.6.2 Decision States

| State | Meaning | Agent Behaviour |
|-------|---------|----------------|
| `fixed` | Issue was resolved | Agent confirms resolution; archives entry |
| `accepted` | Risk acknowledged and accepted | Agent skips finding; notes in "Controls Verified" |
| `suppressed` | False positive | Agent skips finding entirely |
| `deferred` | To be revisited later | Agent re-flags after `review_by` date passes |

#### 3.6.3 Decision Entry Format

```yaml
decisions:
  - id: unique-kebab-case-slug
    finding: One-line description
    severity: critical | high | medium | low | info
    file: path/to/file.ts:line
    decision: fixed | accepted | suppressed | deferred
    decided_by: name or "agent"
    decided_at: 2026-05-20
    review_by: 2026-08-20  # When to revisit (required for deferred/accepted)
    rationale: "Why this decision was made"
    commit: abc1234  # Git SHA at time of decision (optional)
```

#### 3.6.4 Agent Interaction with Decisions

Before emitting findings, the LLM agent MUST:

1. Read `decisions.yml`
2. Match current findings against existing decisions
3. Skip suppressed/accepted findings (mention them under "Controls Verified")
4. Re-flag deferred findings whose `review_by` date has passed
5. Confirm fixed findings are genuinely resolved

### 3.7 Audit Trail

#### 3.7.1 Purpose

Maintains longitudinal history for trajectory analysis. "Are we getting better, worse, or staying the same?"

#### 3.7.2 Format

Each pipeline maintains `audit-log.jsonl` — one JSON line per run:

```json
{"run": 1, "date": "2026-05-20", "sha": "abc1234", "description": "initial", "report": "2026-05-20-initial.md", "summary": {"findings": 5, "critical": 0, "high": 1, "medium": 2, "low": 2, "new_since_last": 3, "resolved_since_last": 1}}
```

#### 3.7.3 Context Injection

The last N audit entries (default: 3) plus their full reports are injected into the LLM context, enabling:

- "This issue was flagged last run and has not been addressed"
- "Three runs ago there were 12 findings; now there are 4 — good trajectory"
- "This is a regression from the previous run"

### 3.8 Report Format

Each pipeline report is a timestamped markdown file. The agent embeds a machine-readable summary comment:

```markdown
<!-- AUDIT_SUMMARY: {"findings": 5, "critical": 0, "high": 1, "medium": 2, "low": 2, "new_since_last": 3, "resolved_since_last": 1} -->
```

This enables automated extraction without parsing the full report.

---

## 4. Non-Functional Requirements

| ID | Requirement | Target |
|----|-------------|--------|
| NF-1 | Full pipeline execution (all 6 pipelines) completes in < 5 minutes | Should |
| NF-2 | Single pipeline execution completes in < 90 seconds | Should |
| NF-3 | Works without internet (manual mode) | Must |
| NF-4 | Works with only one LLM provider configured | Must |
| NF-5 | Produces useful output even if scanner fails (degrades gracefully) | Should |
| NF-6 | No persistent state beyond the filesystem (no database, no server) | Must |
| NF-7 | Portable across projects with minimal configuration | Must |
| NF-8 | All reports human-readable without tooling | Must |
| NF-9 | Reports parseable by downstream automation | Should |
| NF-10 | Supports any language/framework with appropriate config changes | Should |

---

## 5. Integration Specification for NightShift

### 5.1 Invocation Interface

NightShift should invoke the evaluator after completing a coding task:

```
Input:
  - working_directory: Path to the project root
  - mode: "smart" | "all" | "only {pipeline}"
  - since_ref: Git ref to compare against (optional; defaults to last review marker)
  - description: Label for report filenames (optional)
  - base_url: Where the dev server is running (for accessibility/performance)

Output:
  - exit_code: 0 (pass) | 1 (issues found) | 2 (manual mode, no LLM available)
  - summary_report: Path to the summary markdown file
  - pipeline_reports: Array of paths to individual pipeline reports
  - metadata: { overall_health, findings_count, critical_count, high_count }
```

### 5.2 NightShift Decision Points

After evaluation completes, NightShift can:

| Condition | Recommended Action |
|-----------|-------------------|
| All pipelines pass (0 findings) | Merge/deploy automatically |
| Only low/info findings | Merge; note findings in PR description |
| Medium findings | Create follow-up ticket; allow merge |
| High findings | Block merge; present to human reviewer |
| Critical findings | Block merge; alert immediately |

### 5.3 Feedback Loop (Optional Enhancement)

If NightShift can invoke a coding agent to fix issues:

```
NightShift coding pass → Evaluator finds high-severity issue →
NightShift invokes coding agent with fix instructions →
Re-run evaluator (single pipeline) to confirm fix →
Mark decision as "fixed" in decisions.yml
```

This creates a self-healing loop where the evaluator drives automated remediation.

### 5.4 Environment Requirements

The evaluator needs:

| Requirement | For |
|-------------|-----|
| Git repository | Change detection |
| Node.js 18+ | Scanner scripts |
| Python 3 | JSON payload construction |
| `gh` CLI (authenticated) OR `ANTHROPIC_API_KEY` OR `OPENAI_API_KEY` | LLM calls |
| Running dev server (optional) | Accessibility + Performance scans |
| Semgrep CLI (optional) | Security scanning |
| Playwright + Chromium (optional) | Accessibility scanning |
| Lighthouse CLI (optional) | Performance scanning |

Pipelines degrade gracefully: if a scanner isn't installed, that pipeline skips with a warning.

---

## 6. Data Model

### 6.1 File System Layout

```
evaluator/
├── run.sh                          # Orchestrator entry point
├── config.sh                       # Project-specific configuration
├── .last-review-sha                # Marker for smart change detection
│
├── _lib/
│   ├── call-llm.sh                 # Multi-provider LLM invocation
│   ├── audit.sh                    # Audit trail management
│   └── summary.prompt.md           # Summary agent system prompt
│
├── security/
│   ├── security-review.prompt.md   # Agent system prompt
│   ├── run-review.sh               # Pipeline automation script
│   ├── run-semgrep.sh              # Scanner invocation
│   ├── inject-context.md           # Project-specific context (user-created)
│   ├── decisions.yml               # Persistent decision log
│   ├── audit-log.jsonl             # Run history
│   └── reports/                    # Timestamped report outputs
│       └── 2026-05-20-review.md
│
├── accessibility/                  # Same structure
├── dependency/                     # Same structure
├── performance/                    # Same structure
├── documentation/                  # Same structure
└── consistency/                    # Same structure
```

### 6.2 Configuration Schema (config.sh)

```bash
# Development server
DEV_COMMAND="npm run dev"
BASE_URL="http://localhost:3000"
SCAN_PAGES="/"

# Change detection patterns (arrays of extended regex)
SECURITY_PATTERNS=(
  "^src/app/api/"
  "^src/middleware\\.ts"
  "^src/lib/auth"
  "^src/lib/db"
  "supabase/migrations/"
)

ACCESSIBILITY_PATTERNS=(
  "^src/components/"
  "page\\.(tsx|jsx)$"
  "layout\\.(tsx|jsx)$"
  "globals\\.css$"
)

DEPENDENCY_PATTERNS=(
  "^package\\.json$"
  "^package-lock\\.json$"
  "requirements\\.txt$"
)

PERFORMANCE_PATTERNS=(
  "next\\.config"
  "^src/app/.*/page\\."
  "^src/components/"
)

DOCUMENTATION_PATTERNS=(
  "^docs/"
  "^README\\.md"
  "^src/app/api/"
)

CONSISTENCY_PATTERNS=(
  "^src/app/api/"
  "^src/lib/"
  "^src/components/"
)
```

### 6.3 LLM Call Interface

```
Function: call_llm(context_file, report_file, manual_fallback_file)

Behaviour:
  1. Detect available provider (copilot > anthropic > openai > manual)
  2. Read context_file (assembled prompt + all context)
  3. Call provider's chat completions API with:
     - model: configurable (default claude-opus-4.6)
     - max_tokens: configurable (default 16000)
     - messages: [{role: "user", content: context_file_contents}]
  4. Write response to report_file
  5. Return exit code (0=success, 1=failure, 2=manual mode)
```

---

## 7. Agent Prompt Specification

### 7.1 Common Structure

Every agent prompt follows this template:

```markdown
# {Domain} Review Agent

## Identity & Mandate
[Who the agent is, what it's responsible for, its mindset]

## Inputs You Receive
[Table of inputs: source code, scanner output, context, decisions]

## Reasoning Process
[Step-by-step methodology — numbered sequence the agent must follow]

## Severity Calibration
[Explicit definitions for each severity level with examples]

## Output Format
[Structured template with required fields per finding]

## Anti-Patterns to Avoid
[Common LLM failure modes to guard against]

## Self-Check
[Verification checklist before producing final output]
```

### 7.2 Critical Prompt Design Principles

1. **Adversarial framing** — Agents think like attackers, not defenders
2. **No duplication** — Agents triage scanner findings rather than re-discovering them
3. **Concrete evidence** — Every finding must cite specific file/line/code
4. **Attack paths** — Security findings must describe who/how/what/effort
5. **Calibrated severity** — Explicit thresholds prevent inflation ("everything is critical")
6. **Decision awareness** — Agents MUST consult decisions.yml before reporting
7. **Trajectory awareness** — Agents compare against prior runs
8. **Machine-readable metadata** — Reports embed structured summaries as HTML comments

### 7.3 Report Output Format (Per Finding)

```markdown
## [SEVERITY] Title — one-line summary

**File:** `path/to/file.ts:42`
**Category:** (auth | input | data-access | crypto | secrets | infra | logic | client)

**Attack path:** [Actor] can [action] to [impact] with [effort].

**Evidence:** [Quote the specific code or configuration]

**Recommendation:** [Specific fix — name the library, function, exact change]

**Retest:** [How to verify the fix — test command, manual check, or tool rule]
```

---

## 8. Acceptance Criteria

### 8.1 Minimum Viable Implementation

A conforming implementation MUST:

- [ ] Run at least 3 pipelines (security, accessibility, dependency)
- [ ] Detect changed files and selectively trigger relevant pipelines
- [ ] Invoke at least one static scanner per pipeline that has one
- [ ] Assemble scanner output + source code + project context into LLM payload
- [ ] Call an LLM provider and save the structured response as a report
- [ ] Maintain a decisions.yml file that agents consult
- [ ] Produce a summary across all pipeline reports
- [ ] Return a structured exit code indicating severity level found
- [ ] Work with at least one LLM provider (any of: Copilot, Anthropic, OpenAI)

### 8.2 Quality Criteria

A good implementation SHOULD:

- [ ] Maintain audit-log.jsonl for trajectory tracking
- [ ] Inject prior reports into agent context for comparison
- [ ] Support configurable change detection patterns
- [ ] Support manual mode (assemble context for paste without API)
- [ ] Degrade gracefully when scanners are not installed
- [ ] Execute within 90 seconds per pipeline
- [ ] Produce reports that are readable without any tooling (plain markdown)

### 8.3 Integration Criteria (NightShift-Specific)

- [ ] Callable as a subprocess or function from NightShift
- [ ] Returns structured metadata (not just exit code)
- [ ] Supports headless execution (no interactive prompts)
- [ ] Can be configured to skip pipelines that require a running server
- [ ] Provides enough information for NightShift to make merge/block decisions

---

## 9. Implementation Notes

### 9.1 What Can Be Changed

This spec describes **behaviour and interfaces**, not implementation. You can:

- Rewrite in any language (Python, TypeScript, Go — whatever fits NightShift's stack)
- Use any LLM client library (not restricted to raw curl calls)
- Change file formats (YAML → JSON, JSONL → SQLite, etc.)
- Add additional pipelines beyond the six described
- Integrate scanners differently (e.g. Semgrep as a library vs CLI)
- Replace the orchestrator with a DAG runner or task queue

### 9.2 What Must Be Preserved

- The **five-stage pipeline pattern** (scan → assemble → LLM → report → audit)
- The **decision memory system** (findings can be suppressed/accepted/deferred)
- The **separation between scanner and LLM** (tools provide facts; LLM provides judgment)
- The **structured report format** with machine-readable metadata
- The **change detection logic** (don't run everything every time)
- The **multi-provider fallback** (works with whatever LLM is available)

### 9.3 Known Limitations

- **axe-core and Lighthouse require a running dev server** — if NightShift doesn't have one running, skip these pipelines
- **Semgrep requires installation** — consider bundling via Docker or using Semgrep's API
- **LLM quality varies** — prompts are tuned for Claude Opus but should work with any capable model
- **Manual mode produces no report** — it only assembles context for a human to paste
- **Context window limits** — large codebases may need selective file inclusion (changed files only)

### 9.4 Scaling Considerations

For large repositories:

- Only include **changed files** in context (not entire codebase)
- Run pipelines **in parallel** (they're independent)
- Consider **incremental scanning** (Semgrep supports `--baseline-commit`)
- Cache scanner output when code hasn't changed
- Use streaming LLM responses for better perceived performance

---

## 10. Glossary

| Term | Definition |
|------|-----------|
| **Pipeline** | A single domain-specific evaluation (e.g. security, accessibility) |
| **Scanner** | A deterministic static analysis tool (Semgrep, axe-core, npm audit, Lighthouse) |
| **Agent** | An LLM operating under a specialist system prompt |
| **Decision** | A persistent record of how a finding was triaged (fixed/accepted/suppressed/deferred) |
| **Audit trail** | Longitudinal history of runs for trajectory analysis |
| **inject-context.md** | User-authored project description that gives the agent domain knowledge |
| **Orchestrator** | The entry point that determines which pipelines to run |
| **Summary agent** | A coordinator that synthesises all pipeline reports into one executive view |
| **NightShift** | The existing agentic coding system this evaluator integrates with |

---

## 11. References

| Resource | Location |
|----------|----------|
| Working implementation | `evaluator/` directory in this repository |
| Security agent prompt | `evaluator/security/security-review.prompt.md` |
| Accessibility agent prompt | `evaluator/accessibility/accessibility-review.prompt.md` |
| LLM call implementation | `evaluator/_lib/call-llm.sh` |
| Audit trail implementation | `evaluator/_lib/audit.sh` |
| Summary agent prompt | `evaluator/_lib/summary.prompt.md` |
| Configuration example | `evaluator/config.sh` |
| Demo app (intentionally flawed) | `demo-todo-app/` |
| Architecture diagram | `ref/how-it-works.png` |
| Semgrep deep dive | `ref/SEMGREP.md` — OWASP mapping, rule structure, language support |
| axe-core deep dive | `ref/AXE-CORE.md` — WCAG coverage, rule types, testing frameworks |
| Lighthouse deep dive | `ref/LIGHTHOUSE.md` — Core Web Vitals, scoring, throttling |
| npm audit deep dive | `ref/NPM-AUDIT.md` — CVSS scoring, remediation, CI/CD |
| Cross-language audit tools | `ref/AUDIT-TOOLS-ACROSS-LANGUAGES.md` — Feature comparison matrix |
