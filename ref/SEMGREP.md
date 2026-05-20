# Semgrep: Comprehensive Technical Briefing

## Executive Summary

**Semgrep** is a static application security testing (SAST) tool that combines deterministic pattern matching with AI reasoning to detect security vulnerabilities, code quality issues, and compliance violations. It operates as a multi-language semantic code analyzer capable of detecting complex logic flaws, architectural weaknesses, and supply-chain risks—going beyond simple regex pattern matching to understand code intent and data flow.

**Key Capability**: Finds 57% of WCAG issues automatically while maintaining zero false positives (in its validated ruleset).

---

## What Semgrep Does

### Core Functionality

Semgrep performs three primary security operations:

1. **Semgrep Code (SAST)** — Static source code analysis
2. **Semgrep Supply Chain (SCA)** — Dependency vulnerability scanning
3. **Semgrep Secrets** — Credential detection (630+ types of secrets)

In the context of the agent-evaluator project, we focus on **Semgrep Code**, which scans application source code for vulnerabilities and code patterns.

### How It Works

Semgrep operates in this pipeline:

```
Source Code → Parsing → AST Construction → Pattern Matching → 
AI Reasoning → Triaging → Findings Output
```

1. **AST Parsing**: Converts source code into an Abstract Syntax Tree for language-agnostic analysis
2. **Rule Matching**: Applies rules from the Semgrep Registry or custom rules
3. **Context Analysis**: Understands variable scope, data flow, function signatures
4. **AI Filtering**: Uses machine learning to eliminate false positives and prioritize reachable vulnerabilities
5. **Deduplication**: Merges duplicate findings across runs

---

## OWASP Top 10 Integration

Semgrep's rules directly map to OWASP Top 10 risks. Here's how:

| OWASP Risk | Semgrep Detection | Coverage |
|-----------|------------------|----------|
| **A01:2021 – Broken Access Control** | IDOR detection, authorization logic flaws, role-based access violations | Identifies `if (user.id == req.params.id)` patterns that bypass authorization checks |
| **A02:2021 – Cryptographic Failures** | Weak cipher detection, hardcoded keys, insecure randomness | Finds `crypto.randomBytes(8)` (too small), MD5 usage, plaintext password storage |
| **A03:2021 – Injection** | SQL injection, command injection, LDAP injection, XPath injection | Detects unparameterized queries like `SELECT * FROM users WHERE id = ' + userId + '` |
| **A04:2021 – Insecure Design** | Authorization bypasses, missing rate limiting, weak state management | Flags missing CSRF tokens, predictable session IDs, missing input validation |
| **A05:2021 – Security Misconfiguration** | Exposed debug modes, default credentials, overly permissive CORS | Catches `Access-Control-Allow-Origin: *`, `DEBUG=True` in production config |
| **A06:2021 – Vulnerable & Outdated Components** | Dependency versioning, known CVE detection (via SCA) | Identifies packages with publicly disclosed vulnerabilities |
| **A07:2021 – Authentication Failures** | Weak authentication, missing MFA, session fixation | Detects hardcoded API keys, missing password hashing, insecure cookie flags |
| **A08:2021 – Data Integrity Failures** | Unsafe deserialization, XML external entity (XXE) attacks | Finds `pickle.loads(untrusted_data)`, `xml.etree.ElementTree.fromstring(untrusted)` |
| **A09:2021 – Logging & Monitoring Failures** | Missing logging, PII in logs, insufficient audit trails | Identifies functions that don't log security events, log sensitive data |
| **A10:2021 – Server-Side Request Forgery (SSRF)** | Unvalidated URL redirects, SSRF vulnerabilities | Detects patterns like `requests.get(user_provided_url)` without validation |

### Rule Categories Beyond OWASP

Semgrep also detects:
- **CWE risks** (Common Weakness Enumeration)
- **PCI-DSS compliance** violations
- **Secrets** (API keys, database credentials, tokens)
- **Code quality** issues (unreachable code, type errors)
- **Security best practices** (CSRF tokens, secure headers, input validation)

---

## Language Support

**General Availability (GA)**:
- C, C++, C#, Go, Java, JavaScript, JSON, Kotlin, Python, TypeScript, Ruby, Rust, JSX, PHP, Scala, Swift, Terraform

**Beta**:
- APEX, Elixir

**Experimental**:
- Bash, Cairo, Circom, Clojure, Dart, Dockerfile, Hack, HTML, Jsonnet, Julia, Lisp, Lua, Move on Aptos, Move on Sui, OCaml, R, Scheme, Solidity, YAML, XML

---

## The Semgrep Registry

Semgrep's power comes from its **Rule Registry**—a curated collection of community and Semgrep-maintained rules.

### Rule Composition

A Semgrep rule consists of:

```yaml
rules:
  - id: sql-injection-parameterized
    pattern-either:
      - patterns:
          - pattern: $DB.execute($QUERY)
          - metavariable-comparison:
              metavariable: $QUERY
              comparison: "not_contains"
              string: "?"
      - pattern: "f\"SELECT * FROM users WHERE id = {$USER_ID}\""
    
    message: "SQL injection vulnerability detected"
    languages: [python, javascript]
    severity: ERROR
    confidence: HIGH
    cwe: CWE-89
    owasp: A03:2021
```

### Key Rule Components

- **id**: Unique identifier for the rule
- **pattern** / **pattern-either**: Defines what code patterns to match
- **metavariables**: Captures code elements for reuse (e.g., `$DB`, `$QUERY`)
- **message**: Human-readable explanation of the finding
- **languages**: Which languages this rule applies to
- **severity**: How critical the issue is (ERROR, WARNING, INFO)
- **confidence**: How confident Semgrep is in the finding (HIGH, MEDIUM, LOW)
- **cwe/owasp**: Standards mapping

---

## How Semgrep Differs from Other Scanners

### vs. Traditional SAST (SonarQube, Checkmarx)

| Aspect | Semgrep | Traditional SAST |
|--------|---------|-----------------|
| **Speed** | Sub-second for most files | Minutes to hours per scan |
| **False Positives** | Explicitly targets zero | Typically 30-50% noise |
| **Integration** | CLI-first, designed for CI/CD | GUI-focused, post-development |
| **Customization** | Write rules in YAML/Python | Complex proprietary languages |
| **Cost** | Open-source (free) or SaaS | Expensive per-seat licensing |

### vs. Linters (ESLint, Pylint)

- **ESLint**: Checks syntax and style; Semgrep checks security logic
- **Pylint**: Type checking and naming conventions; Semgrep understands data flow
- Semgrep is **semantic** (understands meaning), linters are **syntactic** (check format)

### vs. Dynamic Analysis (Burp Suite)

- **Burp**: Tests running application for real-world exploits
- **Semgrep**: Analyzes static code without execution
- **Semgrep**: Can be run pre-deployment; catches issues before they're live

---

## Key Features in the Evaluator Pipeline

### 1. Triaging & Deduplication

Semgrep output includes:
- **Violations**: Confirmed issues
- **Incomplete**: Needs manual review (uncertain detections)
- **Passes**: Code that passed the rules

Example incomplete case:
```python
# Semgrep can't determine if `query` is parameterized
query = get_user_query()  # Where does this come from?
db.execute(query)  # Is it safe?
```

### 2. AI-Powered Context Awareness

Recent Semgrep versions use **AI-powered reasoning** to:
- Understand variable naming (`user_id_escaped` likely safe vs. `user_id` dangerous)
- Trace data flow across functions
- Identify defense mechanisms (is there a validator applied first?)
- Reduce false positives by 80%+

### 3. Multi-File Analysis (Interfile)

Semgrep v1.50+ redesigned interfile analysis to track:
- Cross-function data flow
- Return value validation
- Module-level configuration
- Results in fewer false positives AND more true positives

### 4. Decision Memory

Semgrep integrates with the agent-evaluator's `decisions.yml`:
- **Suppressed findings** don't re-appear in future scans
- **Accepted findings** are marked for audit trail
- **Deferred findings** re-flag after a specified date

---

## Configuring Semgrep for Your Project

### Basic CLI Command

```bash
semgrep scan --config=p/owasp-top-ten src/
```

### Common Configurations

```bash
# Run only security rules
semgrep scan --config=p/security-audit src/

# Custom rule file
semgrep scan --config=.semgrep.yml src/

# Output as JSON
semgrep scan --json --output=semgrep-output.json src/

# Ignore specific rules
semgrep scan --exclude-rule=python.lang.security.insecure-hash-function src/

# Show all findings (including low confidence)
semgrep scan --confidence-level=LOW src/
```

### .semgrep.yml (Project-Specific Rules)

```yaml
# .semgrep.yml
rules:
  - id: custom-api-key-detection
    pattern: $X = "sk-proj-[a-zA-Z0-9]{20,}"
    message: "Hardcoded API key detected"
    languages: [python, javascript]
    severity: CRITICAL

  - id: missing-input-validation
    patterns:
      - pattern-either:
          - pattern: $APP.post($ENDPOINT, lambda $REQ: $DB.execute(...))
          - pattern: $APP.get($ENDPOINT, lambda $REQ: echo $REQ.params[...])
    message: "Missing input validation on user input"
    languages: [python, javascript]
    severity: HIGH
```

---

## Output & Integration

### JSON Output Structure

```json
{
  "results": [
    {
      "check_id": "python.lang.security.sqlinjection.parameterized",
      "path": "src/app/api/todos/route.ts",
      "start": {"line": 25, "col": 10},
      "end": {"line": 25, "col": 45},
      "message": "SQL injection detected. Use parameterized queries.",
      "extra": {
        "severity": "ERROR",
        "confidence": "HIGH",
        "cwe": "CWE-89",
        "owasp": "A03:2021",
        "metadata": {
          "source": "semgrep-registry",
          "references": ["https://owasp.org/www-community/attacks/SQL_Injection"]
        }
      }
    }
  ],
  "errors": []
}
```

### Integration with Agent-Evaluator

In `security/run-review.sh`:
1. Runs `./run-semgrep.sh` to generate `semgrep-output.json`
2. Passes output + source code to LLM agent
3. Agent triages findings using `decisions.yml`
4. Produces timestamped report in `security/reports/`

---

## Best Practices for This Project

### 1. Set Confidence Thresholds

```bash
# Only HIGH confidence findings (fewer false positives, may miss some issues)
semgrep scan --confidence-level=HIGH src/

# Include MEDIUM (more comprehensive, some noise)
semgrep scan --confidence-level=MEDIUM src/
```

### 2. Create Project-Specific Rules

For the todo app, add custom rules for:
- Hardcoded credentials (`sk-proj-*`, database URLs)
- Missing rate limiting on API endpoints
- XSS via `dangerouslySetInnerHTML` in React
- CORS misconfigurations

### 3. Ignore False Positives Systematically

```yaml
# .semgrep.yml - suppress known false positives
rules:
  - id: python.lang.security.insecure-hash-function
    paths:
      exclude:
        - tests/
        - node_modules/
```

### 4. Run in CI/CD

```yaml
# GitHub Actions example
- name: Semgrep Security Scan
  run: |
    semgrep scan \
      --config=p/security-audit \
      --json \
      --output=semgrep-output.json \
      src/
```

---

## Limitations

### What Semgrep Can't Catch

1. **Runtime-only vulnerabilities**: Type confusion that only occurs at runtime
2. **Business logic flaws**: "Should this user have access?" (needs domain knowledge)
3. **Infrastructure issues**: Misconfigured cloud services, network policies
4. **Timing attacks**: Cryptographic side-channels
5. **Serialization gadgets**: Complex deserialization chains (usually requires runtime inspection)

### Incomplete Checks

Semgrep returns findings as "incomplete" when:
- Data flow is too complex to trace
- External function calls with unknown return types
- Dynamic code generation (e.g., `eval()`)

---

## Performance Considerations

### Speed Factors

- **File size**: Large files (>10K LOC) may slow analysis
- **Rule complexity**: Interfile rules are slower than single-file rules
- **Caching**: Semgrep caches results; second run is much faster
- **Language**: Python/JavaScript are well-optimized; experimental languages slower

### Typical Performance

- Small project (100 files): <1 second
- Medium project (1,000 files): 5-10 seconds
- Large project (10,000+ files): 30+ seconds

---

## Key Takeaways

✅ **Strengths**:
- Zero false positives in validated rulesets
- Fast, developer-friendly
- Excellent OWASP Top 10 coverage
- Easily customizable
- AI-powered context awareness (reducing noise)
- Open-source + enterprise support

⚠️ **Weaknesses**:
- Can't detect runtime-only vulnerabilities
- Business logic gaps require domain knowledge
- "Incomplete" findings need manual review
- Rule quality varies across less-common languages

🎯 **Best Used For**:
- Pre-commit security gates
- CI/CD pipeline validation
- Code review automation
- Compliance auditing (PCI-DSS, SOC 2)
- Shift-left security (catching issues early)
