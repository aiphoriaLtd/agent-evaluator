# Dependency Audit Tools Across Languages: A Signpost Guide

## Overview

**npm audit** is the Node.js/JavaScript equivalent for dependency vulnerability scanning. Every major programming language has similar tools that check your project dependencies against vulnerability databases. This guide maps npm audit equivalents across ecosystems.

---

## Language Ecosystem Audit Tools

### JavaScript / Node.js

**Primary Tool**: `npm audit`

```bash
# Built-in to npm
npm audit
npm audit fix
npm audit --json

# Also available:
yarn audit          # If using Yarn package manager
pnpm audit          # If using pnpm package manager
```

**Alternatives**:
- **Snyk** — Cross-language, more advanced, cloud-based
- **Dependabot** — Continuous monitoring with auto-PR generation (GitHub/GitLab native)

---

### Python

**Primary Tools**:

1. **pip-audit** (Recommended; official)
   ```bash
   # Install
   pip install pip-audit
   
   # Run
   pip-audit
   pip-audit --desc          # Show detailed descriptions
   pip-audit --json          # JSON output
   pip-audit --fix           # Auto-fix (if patches available)
   
   # Scan specific file
   pip-audit --requirements requirements.txt
   ```
   - Maintained by: Python Packaging Authority
   - Database: PyPI Advisory Database + National Vulnerability Database
   - Speed: Fast (local)
   - Auto-fix: Limited (requires package maintainer patches)

2. **safety** (Legacy; less maintained)
   ```bash
   pip install safety
   safety check
   safety check --json
   ```
   - Uses: Safety-db (curated vulnerabilities)
   - Speed: Cloud API calls (slower)
   - Status: Being phased out in favor of pip-audit

3. **Poetry Audit** (If using Poetry)
   ```bash
   poetry audit
   poetry audit --dry-run
   ```
   - Integrated into Poetry package manager
   - Uses same advisory database as pip-audit

4. **Pipenv Check** (If using Pipenv)
   ```bash
   pipenv check
   pipenv check --categories security
   ```
   - Integrated into Pipenv
   - Similar to pip-audit

**Equivalent to npm audit fix**:
```bash
pip install --upgrade vulnerable-package
# Or manually update requirements.txt and reinstall
pip install -r requirements.txt --upgrade
```

**CI/CD Integration**:
```yaml
# GitHub Actions
- name: Audit Python dependencies
  run: |
    pip install pip-audit
    pip-audit --desc
```

---

### Java / JVM

**Primary Tools**:

1. **OWASP Dependency-Check** (Recommended)
   ```bash
   # CLI installation
   dependency-check.sh --scan /path/to/project
   
   # Or via Maven plugin
   mvn org.owasp:dependency-check-maven:check
   
   # Or via Gradle plugin
   gradle dependencyCheck
   ```
   - Supports: Maven, Gradle, SBT, Ant
   - Database: NVD + multiple sources
   - Output: HTML, JSON, XML, CSV
   - Coverage: .jar, .pom files

2. **Maven Dependency Check** (Built-in)
   ```bash
   mvn dependency:tree
   mvn help:describe -Dplugin=org.apache.maven.plugins:maven-dependency-plugin
   ```

3. **Gradle Dependency Check**
   ```bash
   gradle dependencies
   gradle dependencyUpdates
   gradle dependencyCheck
   ```

4. **Snyk** (Multi-language alternative)
   ```bash
   snyk test --all-projects
   snyk fix
   ```

**CI/CD Integration**:
```xml
<!-- pom.xml -->
<plugin>
  <groupId>org.owasp</groupId>
  <artifactId>dependency-check-maven</artifactId>
  <version>9.0.0</version>
  <executions>
    <execution>
      <goals>
        <goal>check</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

---

### Go

**Primary Tools**:

1. **Go's Built-in Advisory DB** (Go 1.18+)
   ```bash
   # Check Go code and dependencies
   go list -m all
   go version -m /path/to/binary  # Check binary for known vulns
   
   # Via govulncheck (built-in, Go 1.21+)
   go install golang.org/x/vuln/cmd/govulncheck@latest
   govulncheck ./...
   ```
   - Database: Official Go Advisory Database (data.golang.org)
   - Speed: Very fast (local)
   - Coverage: Go modules only

2. **Nancy** (Recommended alternative)
   ```bash
   # Install
   go install github.com/sonatype-nexus-community/nancy@latest
   
   # Run
   go list -json -m all | nancy sleuth
   ```
   - Uses: Sonatype database + NVD
   - More detailed than govulncheck

3. **Trivy** (Multi-language, covers Go)
   ```bash
   trivy fs --severity HIGH,CRITICAL .
   trivy rootfs /
   ```

4. **Snyk**
   ```bash
   snyk test
   snyk fix
   ```

**CI/CD Integration**:
```yaml
# GitHub Actions
- name: Run Trivy vulnerability scanner
  uses: aquasecurity/trivy-action@master
  with:
    scan-type: 'fs'
    scan-ref: '.'
    severity: 'HIGH,CRITICAL'
```

---

### Rust

**Primary Tool**: `cargo-audit`

```bash
# Install
cargo install cargo-audit

# Run
cargo audit
cargo audit --deny warnings  # Exit with error on warnings
cargo audit --json
cargo audit fetch             # Update database
```

- Database: RustSec Advisory Database (rustsec.org)
- Speed: Very fast (local)
- Coverage: Rust crates only
- Equivalent to npm audit fix: Manually upgrade in Cargo.toml

**Alternative**: `cargo-deny`
```bash
# Install
cargo install cargo-deny

# Create deny.toml
cat > deny.toml << EOF
[advisories]
vulnerability = "deny"
unmaintained = "warn"
notice = "warn"

[licenses]
allow = ["MIT", "Apache-2.0"]
EOF

# Run
cargo deny check
```

---

### C / C++

**Challenge**: C/C++ doesn't have a centralized package manager (unlike npm, pip, cargo). Audit tools focus on:
- Pre-compiled binaries
- Source code analysis
- Build artifact scanning

**Primary Tools**:

1. **OWASP Dependency-Check** (For compiled artifacts)
   ```bash
   dependency-check.sh --scan /path/to/binaries/
   # Detects: .a, .o, .so, .dll files with known vulns
   ```

2. **Trivy** (Filesystem scanning)
   ```bash
   trivy rootfs /usr/local/lib/  # Scan libraries
   trivy image myapp:latest      # Scan container image
   ```

3. **Conan Package Manager** (If using Conan)
   ```bash
   # conanfile.txt or conanfile.py
   conan install . --build=missing
   conan audit  # Check for known vulns
   ```

4. **vcpkg** (Microsoft's C++ package manager)
   ```bash
   vcpkg install package:x64-linux
   vcpkg list
   # Built-in security scanning
   ```

5. **Snyk** (Multi-language)
   ```bash
   snyk test --all-projects
   ```

**Best Practice for C/C++**:
- Use a package manager (Conan, vcpkg, or system package manager)
- Scan dependencies at build time
- Pin versions for reproducibility
- Example: Dockerfile with trivy scan

```dockerfile
FROM ubuntu:22.04

# Install dependencies
RUN apt-get update && apt-get install -y \
    libssl-dev=3.0.2-0 \  # Pin version
    libcurl4-openssl-dev=7.81.0-1 \
    && rm -rf /var/lib/apt/lists/*

# Scan installed libraries
RUN apt-get install -y curl && \
    curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh && \
    trivy rootfs /usr/lib/

COPY . /app
WORKDIR /app
RUN make build
```

---

### Ruby

**Primary Tool**: `bundler audit`

```bash
# Built-in to Bundler (Ruby's package manager)
bundle audit
bundle audit check --update
bundle audit update  # Update vulnerability database
bundle audit --json
```

- Database: Ruby Advisory Database (advisories.ruby-lang.org)
- Speed: Fast
- Equivalent to npm audit fix: Manual Gemfile.lock update + bundle update

**Alternative**: `Dependabot` (GitHub native)
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "bundler"
    directory: "/"
    schedule:
      interval: "weekly"
```

---

### PHP

**Primary Tool**: `composer audit`

```bash
# Built-in to Composer (PHP's package manager)
composer audit
composer audit --format=json
composer audit --no-dev  # Exclude dev dependencies
```

- Database: Composer Security Advisory Database (packagist.org)
- Speed: Fast
- Introduced: Composer 2.5+

**Legacy Alternative**: `composer-audit` (for older Composer versions)

**Equivalent to npm audit fix**:
```bash
composer update vulnerable/package
composer audit
```

---

### .NET / C#

**Primary Tools**:

1. **NuGet Audit** (Built-in to NuGet 6.10+)
   ```bash
   dotnet package search vulnerable-package
   dotnet audit
   dotnet restore
   dotnet audit  # Check after restore
   ```

2. **OWASP Dependency-Check**
   ```bash
   dependency-check.sh --scan /path/to/.csproj
   ```

3. **Snyk**
   ```bash
   snyk test --all-projects
   ```

**CI/CD Integration**:
```yaml
# GitHub Actions
- name: .NET Audit
  run: dotnet audit
```

---

## Cross-Language / Universal Tools

These work across multiple language ecosystems:

### 1. **Snyk** (Industry Leader)

```bash
# Multi-language support
snyk test --all-projects  # Auto-detects Go, Python, JS, Java, etc.
snyk fix
snyk monitor               # Continuous monitoring
```

**Supported Ecosystems**: Node.js, Python, Java, Go, C#, Ruby, PHP, Scala, Kotlin

**Advantages**:
- Single unified interface across languages
- More context-aware than raw CVE scoring
- Cloud dashboard for monitoring
- AI-powered fix recommendations

**Disadvantages**:
- Cloud-based (slower)
- Free tier + paid enterprise
- External dependency

---

### 2. **Trivy** (Fastest, Container-Focused)

```bash
# Scan filesystem
trivy fs .                 # Local project
trivy fs --severity HIGH,CRITICAL .

# Scan container image
trivy image myapp:latest

# Scan rootfs
trivy rootfs /usr/local

# Scan git repository
trivy repo https://github.com/user/repo
```

**Supported Ecosystems**: All (language-agnostic binary/artifact scanning)

**Advantages**:
- Extremely fast
- No external dependencies (local database)
- Container-native
- Multi-format output

**Disadvantages**:
- Less context-aware than Snyk
- Focuses on artifacts, not source code

---

### 3. **OWASP Dependency-Check**

```bash
# Universal scanner
dependency-check.sh --scan /path/to/project

# Supported formats: .jar, .exe, .dll, .so, .a, .pom, Cargo.lock, package.json, etc.
```

**Supported Ecosystems**: Java, .NET, Python, Ruby, JavaScript, Go, Rust, PHP, Kotlin, Scala

**Advantages**:
- Comprehensive language coverage
- Used by OWASP (trusted)
- Free and open-source
- Detailed HTML reports

**Disadvantages**:
- Slower than Trivy
- Requires Java to run
- Less elegant CLI interface

---

## Feature Comparison (Cross-Language Options)

This section compares the main multi-language strategies you can standardize on across repositories.

### Options Compared

1. **Snyk**
2. **Trivy**
3. **OWASP Dependency-Check**
4. **Dependabot + Native Audits** (`npm audit`, `pip-audit`, `cargo audit`, `govulncheck`, etc.)

### Capability Matrix

| Capability | Snyk | Trivy | OWASP Dependency-Check | Dependabot + Native Audits |
|----------|------|-------|-------------------------|----------------------------|
| **Cross-language coverage** | Excellent | Excellent | Good | Good (depends on native tools) |
| **Dependency vulnerability scanning** | Excellent | Excellent | Excellent | Good |
| **Container image scanning** | Good | Excellent | Limited | Limited |
| **Filesystem/rootfs scanning** | Good | Excellent | Good | Limited |
| **IaC and config scanning** | Good (with additional products) | Good | No | No |
| **Secrets scanning** | Good (separate capability) | Good | No | No |
| **Reachability/context-aware prioritization** | Strong | Basic | Basic | Basic to medium |
| **Auto-fix suggestions** | Strong | Medium | Low | Medium (via update PRs) |
| **Automatic upgrade PR workflow** | Good | Limited | No | Excellent |
| **Developer UX and dashboards** | Excellent | Good | Medium | Good |
| **Policy as code / gating** | Strong | Strong | Medium | Medium |
| **Offline/air-gapped friendliness** | Medium | Strong | Strong | Strong |
| **Performance in CI** | Medium | Excellent | Medium to low | Good |
| **Cost profile** | Commercial (free tier available) | Mostly free/open source | Free/open source | Mostly free (platform dependent) |
| **Best fit** | Centralized enterprise AppSec program | Fast baseline in CI and containers | Compliance-heavy orgs | GitHub-centric teams wanting low friction |

### Operational Tradeoffs

| Option | Biggest Strength | Biggest Limitation |
|-------|------------------|--------------------|
| **Snyk** | Best prioritization and remediation workflow | Cost and cloud dependency |
| **Trivy** | Fastest broad scanner for CI and containers | Less deep app-context prioritization |
| **OWASP Dependency-Check** | Trusted, detailed, compliance-friendly reports | Slower and noisier for day-to-day developer use |
| **Dependabot + Native** | Easiest adoption with automated update PRs | Fragmented policy and inconsistent output across languages |

### Best Option by Team Profile

| Team Profile | Recommended Primary Stack |
|-------------|---------------------------|
| **Small team, mixed languages, low ops overhead** | Dependabot + native audits |
| **Platform team standardizing CI security** | Trivy + native audits |
| **Enterprise security program with central governance** | Snyk (+ native audits for depth) |
| **Regulated/compliance-heavy environment** | OWASP Dependency-Check + Trivy |
| **Container-heavy microservices** | Trivy first, then Snyk if deeper triage is needed |

### Practical Recommendation Ladder

If you want to roll this out with low risk:

1. Start with **Dependabot + native audits** for immediate coverage.
2. Add **Trivy** in CI for a fast, consistent cross-language baseline.
3. Add **Snyk** only if you need stronger prioritization, workflows, and governance.
4. Keep **OWASP Dependency-Check** where compliance reporting depth is required.

---

## Quick Reference Matrix

| Language | Primary Tool | Built-in? | Database | Speed | Auto-fix? |
|----------|-------------|-----------|----------|-------|-----------|
| **JavaScript** | npm audit | Yes | npm Advisory DB | Fast | Yes (limited) |
| **Python** | pip-audit | No | PyPI Advisory DB | Fast | Limited |
| **Java** | OWASP Dep-Check | No | NVD + others | Medium | No |
| **Go** | govulncheck | Yes (1.21+) | Go Advisory DB | Very Fast | No |
| **Rust** | cargo-audit | No | RustSec DB | Very Fast | No |
| **Ruby** | bundler audit | Yes | Ruby Advisory DB | Fast | No |
| **PHP** | composer audit | Yes (2.5+) | Packagist DB | Fast | No |
| **C/C++** | Trivy/Dep-Check | No | NVD | Medium | No |
| **C#/.NET** | dotnet audit | Yes (6.10+) | NuGet DB | Fast | No |

---

## Recommended Workflow

### For Single-Language Projects

**JavaScript/Node.js**:
```bash
npm audit
npm audit fix
npm test
```

**Python**:
```bash
pip-audit
pip install -r requirements.txt --upgrade
python -m pytest
```

**Go**:
```bash
govulncheck ./...
go test ./...
```

**Rust**:
```bash
cargo audit
cargo test
```

### For Multi-Language Projects

**Option 1: Use Snyk (unified)**
```bash
snyk test --all-projects
snyk fix
```

**Option 2: Use Trivy (fast, artifact-focused)**
```bash
trivy fs . --severity HIGH,CRITICAL
```

**Option 3: Use Dependabot (GitHub native)**
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
  
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
  
  - package-ecosystem: "bundler"
    directory: "/"
    schedule:
      interval: "weekly"
```

---

## Integration with CI/CD

### GitHub Actions (All Languages)

```yaml
name: Dependency Audit

on: [push, pull_request]

jobs:
  audit:
    runs-on: ubuntu-latest
    
    steps:
      # Node.js
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci && npm audit
      
      # Python
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: pip install pip-audit && pip-audit
      
      # Go
      - uses: actions/setup-go@v4
        with:
          go-version: '1.21'
      - run: go install golang.org/x/vuln/cmd/govulncheck@latest && govulncheck ./...
      
      # Rust
      - uses: actions-rs/toolchain@v1
        with:
          toolchain: stable
      - run: cargo install cargo-audit && cargo audit
```

### Docker (Container-Based)

```dockerfile
FROM aquasec/trivy:latest

# Scan all dependencies in one go
RUN trivy fs --severity HIGH,CRITICAL --exit-code 1 /app
```

---

## Decision Tracking Across Ecosystems

Like npm audit, each language tool should feed into decision tracking:

```yaml
# Cross-language decisions.yml
decisions:
  # JavaScript
  - id: "npm-lodash-dos"
    language: javascript
    package: lodash
    severity: low
    status: accepted
    reason: "Context-mitigated; doesn't affect our use case"
    review_by: 2026-08-20
  
  # Python
  - id: "python-pillow-dos"
    language: python
    package: pillow
    severity: moderate
    status: pending_fix
    reason: "Upgrading in next release"
    review_by: 2026-06-15
  
  # Go
  - id: "go-crypto-timing"
    language: go
    package: golang.org/x/crypto
    severity: low
    status: deferred
    reason: "No patch available; monitoring"
    review_by: 2026-09-20
```

---

## Key Takeaways

✅ **Every language has an npm audit equivalent**
- Most languages have language-specific tools (pip-audit, cargo-audit, bundler audit)
- All point to similar vulnerability databases (NVD, advisory databases)
- Many are now built-in to package managers

⚠️ **Language-specific differences**:
- npm audit has excellent auto-fix support; others are manual
- Some databases are curated (Ruby Advisory DB) vs. automated (NVD)
- C/C++ is messier (no centralized package manager)

🎯 **Best practices across ecosystems**:
1. Audit frequently (pre-commit, CI/CD)
2. Understand each vulnerability's context (not all CVEs are exploitable)
3. Track decisions to prevent alert fatigue
4. Use Dependabot or similar for continuous monitoring
5. Combine automated scanning with manual LLM triage (like agent-evaluator does)

---

## References

- **pip-audit**: https://github.com/pypa/pip-audit
- **Go Vulnerability Management**: https://go.dev/security/vuln/
- **cargo-audit**: https://github.com/rustsec/cargo-audit
- **OWASP Dependency-Check**: https://owasp.org/www-project-dependency-check/
- **Trivy**: https://github.com/aquasecurity/trivy
- **Snyk**: https://snyk.io/
- **Bundler Audit**: https://github.com/rubysec/bundler-audit
- **Composer Audit**: https://getcomposer.org/doc/03-cli.md#audit
- **RustSec Advisory DB**: https://rustsec.org/
- **Ruby Advisory DB**: https://advisories.ruby-lang.org/
