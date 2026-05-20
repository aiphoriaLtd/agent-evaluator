# axe-core: Comprehensive Technical Briefing

## Executive Summary

**axe-core** is an open-source accessibility testing engine that combines automated scanning with machine learning to detect Web Content Accessibility Guidelines (WCAG) 2.1 compliance violations. It is the de facto standard for automated accessibility testing in modern web development, embedded in hundreds of testing frameworks and CI/CD pipelines. axe can detect ~57% of WCAG issues automatically; the remaining 43% require manual review.

**Core Philosophy**: Accessibility testing should be integrated early in development (unit tests, integration tests), not discovered at the end.

---

## What axe-core Does

### Three Testing Modalities

```
1. Browser Integration (Chrome, Firefox, Safari, Edge)
   └─ Runs within browser during testing/interaction

2. Headless Testing (Playwright, Puppeteer, Cypress)
   └─ Automated accessibility audits in CI/CD

3. CLI (axe-core CLI)
   └─ Standalone accessibility audits from command line
```

### Core Functionality

axe-core analyzes the **rendered DOM** in a real or headless browser and runs ~140+ rules covering:

- ✅ WCAG 2.0/2.1/2.2 at Level A, AA, AAA
- ✅ Best practices (e.g., every page should have h1)
- ✅ Common accessibility patterns (ARIA, keyboard navigation)
- ✅ Color contrast analysis
- ✅ Screen reader compatibility

### Output Categories

For each rule, axe returns one of four states:

```
VIOLATIONS    → Definite failure (always needs fixing)
PASSES        → Rule requirements met
INCOMPLETE    → Uncertain (manual review needed)
INAPPLICABLE  → Rule doesn't apply to this page
```

Example:
```json
{
  "violations": [
    {
      "id": "color-contrast",
      "impact": "serious",
      "nodes": [
        {
          "target": ["#warning-banner > span"],
          "failureSummary": "Element has a contrast ratio of 3:1, required: 4.5:1"
        }
      ]
    }
  ],
  "incomplete": [
    {
      "id": "image-alt",
      "nodes": [
        {
          "target": ["img.dynamicChart"],
          "failureSummary": "Unable to determine if image has alt text (dynamic rendering)"
        }
      ]
    }
  ]
}
```

---

## WCAG 2.1 AA Coverage

### Four Principles (POUR)

WCAG is organized around **Perceivable**, **Operable**, **Understandable**, **Robust**:

#### **Principle 1: Perceivable** (Users must perceive content)

| Guideline | axe Rule | What It Tests |
|-----------|----------|---------------|
| 1.1 Text Alternatives | `image-alt`, `document-title` | Non-text content has text alternatives |
| 1.2 Time-based Media | `video-caption` | Video/audio captions available |
| 1.3 Adaptable | `landmark-one-main`, `heading-order` | Content structure programmable; heading hierarchy logical |
| 1.4 Distinguishable | `color-contrast`, `link-name` | Text readable; info not color-dependent |

**Example Violations**:
```html
<!-- BAD: No alt text -->
<img src="/chart.png" />

<!-- BAD: Poor color contrast (3:1, needs 4.5:1 for AA) -->
<p style="color: #999; background: white;">Call us: 555-0123</p>

<!-- GOOD -->
<img src="/chart.png" alt="Q3 revenue chart: $2M total" />
<p style="color: #666; background: white;">Call us: 555-0123</p>
```

#### **Principle 2: Operable** (Users must be able to interact)

| Guideline | axe Rule | What It Tests |
|-----------|----------|---------------|
| 2.1 Keyboard Accessible | `no-keyboard-trap` | All functionality accessible via keyboard |
| 2.2 Enough Time | `no-autoplay` | No auto-play audio/video (users have time) |
| 2.3 Seizures | `no-flashing` | No content flashes >3x/second |
| 2.4 Navigable | `bypass-blocks`, `focus-visible` | Users can navigate; focus indicator visible |
| 2.5 Input Modalities | `target-size` | Touch targets ≥44×44px |

**Example Violations**:
```html
<!-- BAD: Keyboard trap (can't Tab away) -->
<div tabindex="0" onkeydown="handleKey(event)">
  <!-- No way to exit with keyboard -->
</div>

<!-- BAD: No focus indicator -->
<button style="outline: none;">Click me</button>

<!-- BAD: Too small touch target -->
<a href="/help" style="padding: 2px;">?</a>

<!-- GOOD -->
<div tabindex="0" onkeydown="handleKey(event)" role="alertdialog">
  <button onclick="close()">Close</button>
</div>
<button style="outline: 2px solid blue;">Click me</button>
<a href="/help" style="padding: 12px;">Help (?)</a>
```

#### **Principle 3: Understandable** (Information must be understandable)

| Guideline | axe Rule | What It Tests |
|-----------|----------|---------------|
| 3.1 Readable | `lang-attr`, `label` | Language set; labels associated with inputs |
| 3.2 Predictable | `aria-allowed-role`, `autocomplete` | Consistent UI patterns; auto-complete available |
| 3.3 Input Assistance | `aria-required`, `input-button-name` | Error messages; button labels clear |

**Example Violations**:
```html
<!-- BAD: No language declared -->
<html>
  <body>Bonjour</body>
</html>

<!-- BAD: No label for input -->
<input type="email" placeholder="your email" />

<!-- BAD: Unclear button purpose -->
<button onclick="submit()">OK</button>

<!-- GOOD -->
<html lang="fr">
<label for="email">Email:</label>
<input id="email" type="email" />

<button onclick="submit()" aria-label="Submit feedback form">Submit</button>
```

#### **Principle 4: Robust** (Content compatible with assistive tech)

| Guideline | axe Rule | What It Tests |
|-----------|----------|---------------|
| 4.1 Compatible | `valid-aria-role`, `aria-label` | Valid ARIA usage; accessible name available |

**Example Violations**:
```html
<!-- BAD: Invalid ARIA role -->
<div role="button" class="not-a-button">Click</div>

<!-- BAD: Conflicting accessibility names -->
<button aria-label="Save">Delete</button>

<!-- GOOD -->
<button type="button">Click</button>
<button type="button" aria-label="Save changes">Save</button>
```

---

## How axe-core Works

### Execution Pipeline

```
Page Loads
    ↓
axe.run() invoked
    ↓
Query DOM + computed styles
    ↓
Apply 140+ Rules:
  ├─ Check element visibility
  ├─ Extract ARIA attributes
  ├─ Analyze text content
  ├─ Calculate color contrast
  ├─ Test keyboard navigation
  └─ Validate semantic HTML
    ↓
Return results (violations, passes, incomplete, inapplicable)
```

### Rule Structure

Each axe rule contains:

```javascript
{
  id: "color-contrast",
  selector: "div, p, button, a",  // Elements to test
  matches: (element) => {
    // Custom logic: is this element text that needs contrast?
    return element.offsetParent !== null;  // visible?
  },
  evaluate: (element, virtual) => {
    // Main logic: check contrast
    const computed = window.getComputedStyle(element);
    const ratio = getContrastRatio(computed.color, computed.backgroundColor);
    return ratio >= 4.5;  // AA standard for normal text
  },
  impact: "serious",  // How severe if violated
  tags: ["wcag2aa", "wcag143"]  // Standards
}
```

### Confidence Levels

axe returns confidence indicators:

```
PASS       → 100% confident this passes
VIOLATION  → 100% confident this fails
INCOMPLETE → Can't determine; manual review needed (50-70% confidence)
```

**Why "Incomplete"?**
- Dynamic content not yet rendered
- Complex ARIA patterns
- Text visibility affected by CSS animations
- External resources (images not loaded)

---

## Integration with Testing Frameworks

### Cypress

```javascript
// cypress/e2e/accessibility.cy.js
const { injectAxe, checkA11y } = require('axe-cypress');

describe('Accessibility Tests', () => {
  beforeEach(() => {
    cy.visit('http://localhost:3000');
    injectAxe();
  });

  it('should have no accessibility violations', () => {
    checkA11y();
  });

  it('should pass WCAG 2.1 AA', () => {
    checkA11y(null, {
      runOnly: {
        type: 'tag',
        values: ['wcag2aa']
      }
    });
  });

  it('should ignore known issues', () => {
    checkA11y(null, {
      rules: {
        'color-contrast': { enabled: false }  // Suppress
      }
    });
  });
});
```

### Playwright

```typescript
// tests/accessibility.spec.ts
import { test, expect } from '@playwright/test';
import { injectAxe, checkA11y } from 'axe-playwright';

test.describe('Accessibility', () => {
  test('homepage should be accessible', async ({ page }) => {
    await page.goto('http://localhost:3000');
    await injectAxe(page);
    
    const violations = await checkA11y(page);
    expect(violations).toEqual([]);
  });
});
```

### Jest + React Testing Library

```javascript
// __tests__/Button.test.js
import { render, screen } from '@testing-library/react';
import { axe, toHaveNoViolations } from 'jest-axe';
import Button from '../Button';

expect.extend(toHaveNoViolations);

test('Button has no accessibility violations', async () => {
  const { container } = render(<Button>Click me</Button>);
  const results = await axe(container);
  
  expect(results).toHaveNoViolations();
});
```

### Standalone CLI

```bash
# Install
npm install -g @axe-core/cli

# Run scan
axe https://example.com --wcag2aa

# Output JSON
axe https://example.com --wcag2aa --json > a11y-report.json

# Test specific URL with authentication
axe https://example.com/dashboard --headless --chrome-flags="--no-sandbox" --auth-token="Bearer abc123"
```

---

## Advanced axe Configuration

### Selective Rule Testing

```javascript
axe.run(
  {
    runOnly: {
      type: 'tag',
      values: ['wcag2aa']  // Only AA rules
    }
  },
  (error, results) => {
    if (results.violations.length === 0) {
      console.log('✅ WCAG 2.1 AA compliant');
    }
  }
);
```

### Custom Impact Filtering

```javascript
// Only report "serious" and "critical" violations
axe.run(
  {
    resultTypes: ['violations', 'incomplete']
  },
  (error, results) => {
    const serious = results.violations.filter(
      v => v.impact === 'serious' || v.impact === 'critical'
    );
  }
);
```

### Exception Management

```javascript
// Suppress known false positives
axe.run(
  {
    rules: {
      'color-contrast': { enabled: false },
      'image-alt': {
        checks: {
          'has-visible-text': { enabled: false }  // Disable specific check
        }
      }
    }
  },
  (error, results) => {
    // Process results
  }
);
```

### Shadow DOM Testing

```javascript
// axe automatically tests Shadow DOM if enabled
const config = {
  branchConfig: [
    {
      selector: 'custom-element',
      options: {}  // Test inside custom element
    }
  ]
};

axe.run(config, (error, results) => {
  // Results include violations in shadow trees
});
```

---

## Detection Capabilities & Limitations

### What axe-core Finds (57% of WCAG Issues)

✅ **Automatically Detected**:
- Missing alt text on static images
- Low color contrast
- Missing form labels
- Empty buttons/links
- Keyboard traps
- Invalid ARIA roles
- Heading hierarchy breaks
- Missing language declaration
- Auto-playing audio
- Touch target size issues

### What Requires Manual Review (43% of WCAG Issues)

⚠️ **Incomplete/Manual**:
- Screen reader announcements (need to hear it)
- Form error recovery (complex logic)
- Custom ARIA widgets (tabs, combobox patterns)
- Focus management during dynamic updates
- Text alternatives for complex images/charts
- Video captions quality
- Page title relevance
- Link purpose in context (is "Click here" descriptive?)

### Example: Incomplete Findings

```html
<!-- Incomplete: Can't determine if image is decorative -->
<img src="/decorative-line.svg" />
<!-- Manual: Is this truly decorative, or does it convey meaning? -->

<!-- Incomplete: Complex form error recovery -->
<form>
  <label>Password:
    <input type="password" />
  </label>
  <button type="submit">Login</button>
  <!-- If invalid, how does error display? Can user recover? Unclear to axe -->
</form>

<!-- Incomplete: Custom widget keyboard pattern -->
<div role="combobox" aria-haspopup="listbox">
  <input type="text" />
  <ul role="listbox" hidden>
    <li role="option">Option 1</li>
  </ul>
</div>
<!-- Does arrow-down open menu? Does Enter select? Only manual testing confirms -->
```

---

## Rule Catalog & Impact Levels

### Impact Hierarchy

```
CRITICAL  → Will cause severe barrier for users with disabilities
SERIOUS   → Will cause a significant barrier
MODERATE  → Will cause a minor barrier
MINOR     → Edge case that *might* affect some users
```

### Common Rule IDs

```
✓ button-name           → Button text doesn't communicate purpose
✓ color-contrast        → Text fails WCAG color contrast
✓ heading-order         → Heading levels skip (h1 → h3)
✓ html-has-lang         → <html> missing lang attribute
✓ image-alt             → <img> missing alt text
✓ input-image-alt       → <input type="image"> missing alt
✓ label                 → Form input has no associated label
✓ link-name             → Link has no discernible text
✓ list                  → <ul>/<ol> contains non-<li> children
✓ listitem              → <li> outside <ul>/<ol>
✓ no-keyboard-trap      → Element traps keyboard focus
✓ valid-aria-role       → Element has invalid ARIA role
```

Full list: https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md

---

## Integration in Agent-Evaluator

### Pipeline Flow

```
1. Start dev server
   npm run dev

2. Launch headless browser
   Puppeteer / Playwright

3. Navigate to localhost:3000
   
4. Inject axe-core script
   <script src="axe.min.js"></script>

5. Run axe.run()
   Collects violations, passes, incomplete

6. Save output to JSON
   accessibility-output.json

7. Pass to LLM agent with:
   - Raw violations
   - Source code (components)
   - Prior decisions.yml
   - inject-context.md (app architecture)

8. Agent produces report
   - Triage findings
   - Prioritize by user impact
   - Provide fix guidance
   - Reference code examples

9. Store in reports/ with timestamp
```

### Example run-review.sh Integration

```bash
#!/bin/bash
# accessibility/run-review.sh

# 1. Run axe scan
./run-scan.sh

# 2. Prepare context
cat > context.md << EOF
# Accessibility Review Context

## App Architecture
- React SPA with Next.js 14
- Custom form components (no shadcn)
- Dark mode toggle
- Target: WCAG 2.1 AA

## Key Flows
- Login → Dashboard → Settings
- Complex data tables with sorting
EOF

# 3. Combine artifacts
{
  echo "# Axe-Core Scan Output"
  cat axe-scan-output.json
  echo ""
  echo "# Prior Decisions"
  cat decisions.yml
  echo ""
  echo "# Context"
  cat context.md
} > combined-context.md

# 4. Call LLM agent
call_llm combined-context.md accessibility-report.md

# 5. Extract summary and append to audit log
jq -r '.summary' accessibility-report.md >> audit-log.jsonl
```

---

## Best Practices

### 1. Test Early & Often

```javascript
// Don't wait until end-to-end tests
// Add accessibility checks to component tests

// ✅ GOOD: Unit test
test('TodoItem component', async () => {
  const { container } = render(
    <TodoItem id="1" title="Buy milk" />
  );
  
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

### 2. Combine Automated + Manual

```
Automation finds: 57%
├─ Missing alt text
├─ Color contrast fails
├─ Keyboard traps
└─ Invalid ARIA

Manual testing catches: 43%
├─ Screen reader announcements
├─ Focus management on dynamic updates
├─ Form error recovery
└─ Content appropriateness
```

### 3. Use Decision Tracking

```yaml
# decisions.yml
decisions:
  - id: "color-contrast-warning-banner"
    status: accepted
    finding: "Warning banner has 3:1 contrast (needs 4.5:1)"
    rationale: "Accepted risk: banner is non-critical, users can dismiss"
    date: 2026-05-20
    review_by: 2026-08-20  # Re-audit in 3 months

  - id: "image-alt-chart-dynamic"
    status: incomplete
    finding: "Dynamic chart has no alt text"
    rationale: "Awaiting design decision on alt text strategy for live charts"
```

### 4. CI/CD Integration

```yaml
# .github/workflows/accessibility.yml
name: Accessibility Tests

on: [push, pull_request]

jobs:
  a11y:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: npm install
      - run: npm run build
      - run: npm run serve &  # Start dev server
      - run: npx axe localhost:3000 --wcag2aa --json --output=a11y-results.json
      
      - name: Check for violations
        run: |
          violations=$(jq '.violations | length' a11y-results.json)
          if [ $violations -gt 0 ]; then
            echo "❌ Accessibility violations found: $violations"
            jq '.violations' a11y-results.json
            exit 1
          fi
      
      - name: Upload report
        if: always()
        uses: actions/upload-artifact@v2
        with:
          name: accessibility-report
          path: a11y-results.json
```

---

## Performance Considerations

### Scan Time

- Small page (few elements): <500ms
- Medium page (100+ interactive elements): 1-2s
- Large SPA (1000+ elements): 5-10s

**Optimization**:
```javascript
// Disable inapplicable rules for speed
axe.run(
  {
    rules: {
      'video-caption': { enabled: false },  // No videos on this page
      'scrollable-region-focusable': { enabled: false }  // No custom scrollables
    }
  }
);
```

### Shadow DOM Impact

Shadow DOM testing increases scan time by 50-100%. Disable if not needed:

```javascript
const config = {
  branchConfig: [
    {
      selector: 'custom-element',
      options: { enabled: false }  // Skip shadow DOM
    }
  ]
};
```

---

## Key Takeaways

✅ **Strengths**:
- Zero false positives in core ruleset
- 140+ rules covering WCAG 2.0/2.1/2.2
- Excellent integration with testing frameworks
- Real browser execution (not static)
- Active maintenance + community
- Free, open-source
- Detects 57% of WCAG issues automatically

⚠️ **Weaknesses**:
- Requires 43% manual review
- Can't test screen reader announcements
- Can't verify content appropriateness
- Shadow DOM scanning is slow
- False negatives on complex custom widgets

🎯 **Best Used For**:
- Component-level accessibility testing
- CI/CD regression detection
- Accessibility baseline measurement
- Developer education (accessibility patterns)
- Compliance audits (WCAG AA baseline)

---

## References

- **axe-core GitHub**: https://github.com/dequelabs/axe-core
- **WCAG 2.1 Spec**: https://www.w3.org/WAI/WCAG21/quickref/
- **axe Accessibility**: https://www.deque.com/axe/
- **Testing Library + axe**: https://www.npmjs.com/package/jest-axe
- **Axe Rule Descriptions**: https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md
