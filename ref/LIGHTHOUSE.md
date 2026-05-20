# Lighthouse: Comprehensive Technical Briefing

## Executive Summary

**Lighthouse** is an open-source, automated auditing tool developed by Google that evaluates web application quality across five key dimensions: Performance, Accessibility, Best Practices, SEO, and Progressive Web App (PWA) readiness. It works by launching a headless Chrome instance, instrumenting the browser's DevTools Protocol, and collecting timing metrics, runtime traces, and DOM snapshots to produce actionable optimization recommendations.

**Core Design**: A real browser executing real code—not static analysis. Results reflect what actual users experience.

---

## What Lighthouse Does

### Five Audit Categories

```
┌─────────────────────────────────────────┐
│         Lighthouse Audit Scope          │
├─────────────────────────────────────────┤
│ 1. Performance (Web Vitals-focused)    │
│ 2. Accessibility (WCAG 2.1 AA)         │
│ 3. Best Practices (Security + DevX)    │
│ 4. SEO (Search engine indexability)    │
│ 5. PWA (Progressive Web App criteria)  │
└─────────────────────────────────────────┘
```

### Core Metrics Measured

Lighthouse collects over 40 metrics during a single run, grouped into:

#### **Core Web Vitals** (Google's user experience ranking factors)

| Metric | Good | Needs Work | Poor | What It Measures |
|--------|------|-----------|------|-----------------|
| **LCP** (Largest Contentful Paint) | ≤2.5s | 2.5–4.0s | >4.0s | How long until the largest visible element renders |
| **CLS** (Cumulative Layout Shift) | ≤0.1 | 0.1–0.25 | >0.25 | Visual stability; how much layout shifts during load |
| **INP** (Interaction to Next Paint) | ≤200ms | 200–500ms | >500ms | Latency from user input to visual response |

#### **Other Key Metrics**

- **FCP** (First Contentful Paint): When first DOM content appears (typically text or images)
- **TTFB** (Time to First Byte): Backend latency + network latency to first response
- **Speed Index**: Average time for visible page elements to render
- **TBT** (Total Blocking Time): How long main thread is blocked by JavaScript
- **JS Download Time**: Total size of JavaScript parsed
- **First Input Delay (FID)**: Deprecated, replaced by INP

---

## How Lighthouse Works

### Execution Pipeline

```
URL Input
    ↓
Initialize Headless Chrome (Puppeteer)
    ↓
Throttle Network & CPU (emulate mid-tier device)
    ↓
Navigate to URL
    ↓
Collect DevTools Trace & Runtime Data
    ↓
Snapshot DOM
    ↓
Run Audits (Performance, A11y, etc.)
    ↓
Compute Scores & Opportunities
    ↓
Generate Report (HTML/JSON)
```

### Three Execution Modes

**1. Gather Mode** (`-G` flag)
```bash
lighthouse http://example.com -G
# Collects artifacts (trace, devtools logs) and saves to disk
# Output: ./latest-run/ containing trace.json, devtoolslog.json
```

**2. Audit Mode** (`-A` flag)
```bash
lighthouse http://example.com -A
# Reuses previously collected artifacts; no new browser execution
# Faster for iterating on audits without new network/rendering data
```

**3. Combined Mode** (`-GA` flag)
```bash
lighthouse http://example.com -GA
# Full run: gather + audit + save artifacts
# (This is the default)
```

### Scoring Algorithm

Scores are calculated using a **weighted audit scoring model**:

```
Overall Score = Weighted average of audit scores

Performance Score = f(LCP, CLS, FCP, TTFB, TBT, etc.)
  - Calculated against lab thresholds, not CrUX real-world data
  - Anchored to percentiles from HTTPArchive

Example scoring:
  - LCP 2.0s = 95 points
  - LCP 3.0s = 50 points
  - LCP 5.0s = 0 points
```

**Why scores vary**: Lighthouse applies simulated throttling (network + CPU), so results reflect a mid-tier device on a 4G connection—NOT developer's gigabit fiber. Same page = different scores on different networks.

---

## Performance Deep Dive

### Core Web Vitals & Real-World Impact

#### **Largest Contentful Paint (LCP)**

**What it measures**: Time from navigation start until the largest piece of content becomes visible.

**Elements counted**:
- `<img>`, `<image>` (SVG)
- `<video>` (poster image)
- Background images (CSS)
- Text blocks (headings, paragraphs)

**Common LCP Culprits**:
1. **Render-blocking JavaScript**
   ```javascript
   // BAD: Page waits for JS before rendering LCP element
   <script src="/app.js"></script>
   <h1>Latest Posts</h1>
   ```
   
   ```javascript
   // GOOD: Async or deferred loading
   <h1>Latest Posts</h1>
   <script src="/app.js" async></script>
   ```

2. **Slow server response** (high TTFB)
   ```
   Timeline: 0ms ──────── 500ms (TTFB) ──────── 1500ms (LCP)
   ```
   Reduce backend latency: optimize database queries, use CDN, enable compression.

3. **Large images without optimization**
   ```javascript
   // BAD: 5MB image
   <img src="/hero.png" />  // 5000ms to load
   
   // GOOD: Optimized responsive image with modern format
   <picture>
     <source srcset="/hero.webp 1200w, /hero-small.webp 600w" type="image/webp" />
     <img src="/hero.jpg" srcset="/hero-small.jpg 600w" />
   </picture>
   ```

**How to fix LCP**:
- Lazy-load below-the-fold images (`loading="lazy"`)
- Preload critical resources:
  ```html
  <link rel="preload" as="image" href="/hero.webp" fetchpriority="high" />
  ```
- Use CDN for static assets
- Minimize CSS-in-JS (or use `next/font` for Next.js)
- Compress images (WebP format, modern codecs)

#### **Cumulative Layout Shift (CLS)**

**What it measures**: How much the page "jumps around" during load (unsolicited layout changes).

**Common CLS Culprits**:
1. **Ads/embeds inserted without reserved space**
   ```html
   <!-- BAD: Ad slot suddenly appears -->
   <div id="ad-space"></div>
   <script>
     // Ad loads asynchronously, pushing content down
     loadAd('ad-space');
   </script>
   <article><!-- shifts down when ad loads --></article>
   ```
   
   ```html
   <!-- GOOD: Reserve space -->
   <div id="ad-space" style="width: 300px; height: 250px;"></div>
   <article><!-- stays in place --></article>
   ```

2. **Web fonts causing flash of invisible/unstyled text (FOIT/FOUT)**
   ```html
   <!-- BAD: Page waits for font, text appears suddenly -->
   @font-face {
     font-family: 'CustomFont';
     src: url('/font.woff2');
   }
   body { font-family: 'CustomFont'; }
   ```
   
   ```html
   <!-- GOOD: Use next/font or font-display: swap -->
   @font-face {
     font-family: 'CustomFont';
     src: url('/font.woff2');
     font-display: swap; /* Show fallback immediately */
   }
   ```

3. **Dynamic content insertion above the fold**
   ```javascript
   // BAD: Pushes content down
   document.body.insertBefore(notification, document.body.firstChild);
   ```
   
   ```javascript
   // GOOD: Use fixed positioning or reserved space
   const notification = document.createElement('div');
   notification.style.position = 'fixed';
   notification.style.top = '0';
   document.body.appendChild(notification);
   ```

**How to fix CLS**:
- Reserve space for dynamic content
- Use `transform` instead of position changes (doesn't cause layout recalc)
- Avoid inserting content above the fold
- Use `size` attributes on images/videos
- Minimize font loading jank (`font-display: swap`)

#### **Interaction to Next Paint (INP)**

**What it measures**: Latency from user interaction (click, tap, keystroke) to visual update.

**Replaces** (deprecated) First Input Delay (FID). INP is stricter—it covers all interactions, not just the first one.

**Common INP Culprits**:
1. **Long-running JavaScript blocking the main thread**
   ```javascript
   // BAD: Blocks for 200ms+
   button.addEventListener('click', () => {
     for (let i = 0; i < 1000000; i++) {
       expensiveCalculation(i);
     }
     updateDOM(); // User doesn't see this for 200ms
   });
   ```
   
   ```javascript
   // GOOD: Break work into chunks
   button.addEventListener('click', () => {
     const results = [];
     const chunkSize = 1000;
     let i = 0;
     
     function processChunk() {
       for (let j = 0; j < chunkSize && i < 1000000; j++, i++) {
         results.push(expensiveCalculation(i));
       }
       if (i < 1000000) {
         // Yield to browser
         setTimeout(processChunk, 0);
       } else {
         updateDOM(results);
       }
     }
     processChunk();
   });
   ```

2. **Too many event listeners or expensive handlers**
   ```javascript
   // BAD: 1000 listeners on scroll (each calling DOM queries)
   document.addEventListener('scroll', () => {
     const elements = document.querySelectorAll('.dynamic-height');
     elements.forEach(el => {
       el.style.height = calculateHeight(el);
     });
   });
   ```
   
   ```javascript
   // GOOD: Debounce + use ResizeObserver
   const observer = new ResizeObserver(() => {
     updateHeights();
   });
   document.querySelectorAll('.dynamic-height').forEach(el => {
     observer.observe(el);
   });
   ```

**How to fix INP**:
- Break expensive JavaScript into smaller tasks
- Use Web Workers for CPU-heavy operations
- Lazy-load non-critical scripts
- Reduce third-party scripts (analytics, ads, etc.)
- Use `requestIdleCallback()` for non-critical work
- Profile with DevTools Performance tab

---

## Accessibility Audits

Lighthouse runs ~70 accessibility checks covering:

### WCAG 2.1 Level A (Basic)

- ✅ Color contrast (4.5:1 ratio for normal text)
- ✅ Image alt text
- ✅ Form labels
- ✅ Keyboard navigation (no traps)
- ✅ No autoplay audio
- ✅ Language declaration (`<html lang="en">`)

### WCAG 2.1 Level AA (Intermediate)

- ✅ Enhanced color contrast (7:1 for Level AAA, 4.5:1 for Level AA)
- ✅ Heading hierarchy (h1 → h2 → h3, no skips)
- ✅ Reflow (content readable at 200% zoom)
- ✅ Text spacing
- ✅ Touch target sizing (44×44px minimum)

### Best Practices (Beyond WCAG)

- ✅ No `<meta name="viewport" user-scalable=no">` (prevents zoom)
- ✅ No deprecated attributes
- ✅ SSL/TLS enabled
- ✅ No mixed content (HTTP + HTTPS)

**Limitation**: Lighthouse catches ~57% of accessibility issues. The other 43% require manual testing (screen reader, keyboard navigation patterns).

---

## Best Practices & SEO

### Security Audits

- HTTPS enabled
- No insecure JavaScript libraries
- Cross-site scripting (XSS) vulnerabilities
- Missing security headers (CSP, X-Frame-Options)

### SEO Audits

- Valid meta descriptions
- Mobile-friendly viewport
- Crawlable page structure
- No 404 errors in crawl
- Structured data (Schema.org JSON-LD)
- Mobile usability

### Code Quality

- No console errors/warnings
- No deprecated APIs
- Efficient use of browser resources

---

## Deployment & Integration

### CLI Usage

```bash
# Basic run
lighthouse https://example.com

# Output JSON
lighthouse https://example.com --output=json > report.json

# HTML + JSON
lighthouse https://example.com --output=html --output=json

# Only performance audits
lighthouse https://example.com --only-categories=performance

# Custom throttling (replicate slow 4G)
lighthouse https://example.com --throttling-method=devtools

# Headless mode (no GUI)
lighthouse https://example.com --chrome-flags="--headless"

# Save artifacts for later analysis
lighthouse https://example.com --save-assets

# Gather & Audit separately
lighthouse https://example.com -G  # Collect data
lighthouse https://example.com -A  # Run audits on saved data
```

### Configuration File

```javascript
// lighthouserc.json
{
  "ci": {
    "collect": {
      "url": ["https://example.com", "https://example.com/about"],
      "numberOfRuns": 3,
      "staticDistDir": "./dist"
    },
    "assert": {
      "preset": "lighthouse:recommended",
      "assertions": {
        "categories:performance": ["error", { "minScore": 0.9 }],
        "categories:accessibility": ["error", { "minScore": 0.95 }],
        "first-contentful-paint": ["error", { "maxNumericValue": 2500 }]
      }
    },
    "upload": {
      "target": "temporary-public-storage"
    }
  }
}
```

### Integration in Agent-Evaluator

In `performance/run-review.sh`:
1. Runs `lighthouse http://localhost:3000 --output=json`
2. Parses metrics against Web Vitals thresholds
3. Identifies opportunities (bundle size, image optimization, etc.)
4. Passes findings to LLM agent with source code context
5. Produces actionable recommendations

---

## Variability & Reliability

### Why Scores Fluctuate

Lighthouse applies **deterministic simulation** (same network + CPU throttling each run), but inherent browser/OS variability causes score changes even without code changes.

**Variance Sources**:
1. **Network jitter**: Even with throttling, variance ±5%
2. **CPU variance**: Background processes on the test machine
3. **Cache state**: First load vs. repeat visits
4. **JavaScript execution**: GC pauses, JIT compilation

**Recommendations**:
- Run 3+ times, report median
- Use Lighthouse CI for trend monitoring
- Don't obsess over ±2-3 point swings
- Focus on significant regressions (>10 points)

### Network Throttling

Lighthouse uses **Lantern simulation** (network timing model):

```
Slow 4G (default):
- Download: 1.6 Mbps
- Upload: 0.75 Mbps
- Latency: 150ms

Fast 3G:
- Download: 1.6 Mbps
- Upload: 0.75 Mbps
- Latency: 100ms

Desktop (no throttling):
- All unlimited
```

This explains why scores look "bad"—they're measured on a consumer 4G connection, not fiber.

---

## Lighthouse vs. Real-World (CrUX)

### Lab (Lighthouse) vs. Field (CrUX)

| Aspect | Lighthouse (Lab) | Chrome UX Report (Field) |
|--------|------------------|--------------------------|
| **Measurement** | Simulated device, fixed network | Real users, real networks |
| **Variability** | Controlled, repeatable | High (user device variance) |
| **Relevance** | Good for debugging | Good for user impact |
| **Latency** | Minutes | Daily aggregates |
| **Sample Size** | 1 page | Millions of page views |

**Correlation**: Lab scores correlate ~0.6 with field data. A 90 lab score doesn't guarantee good field performance if traffic comes from slow networks.

---

## Performance Opportunities Explained

### Example: "Eliminate render-blocking resources"

```javascript
// PROBLEM
<link rel="stylesheet" href="/styles.css">
<script src="/app.js"></script>
<h1>Hello</h1>

// Timeline:
// 0ms: Browser fetches styles.css (blocks parsing)
// 200ms: styles.css loaded, browser fetches app.js (blocks)
// 400ms: app.js loaded, browser renders <h1> (LCP at 400ms+)

// SOLUTION 1: Async scripts
<link rel="stylesheet" href="/styles.css">
<script src="/app.js" async></script>

// SOLUTION 2: Inline critical CSS
<style>
  h1 { font-size: 2em; }
</style>
<link rel="stylesheet" href="/styles.css" media="print">
<script src="/app.js" defer></script>

// SOLUTION 3: Use async/await in Next.js
// pages/index.tsx
const data = await db.getPosts();
export default function Home({ posts }) { ... }
// With streaming: <Suspense fallback={<Loading />}>...</Suspense>
```

### Example: "Reduce unused JavaScript"

Lighthouse finds JavaScript that's never executed:

```bash
# In DevTools, Coverage tab:
❌ /app.js: 65% unused (1.2 MB)
✅ /components/header.js: 5% unused (50 KB)

# Solution: Code splitting + lazy loading
// Before:
import { AllPages } from './pages';
// Bundle size: 3 MB

// After (Next.js):
const AdminDashboard = dynamic(() => import('./pages/admin'));
const UserProfile = dynamic(() => import('./pages/profile'));
// Initial bundle: 1 MB (admin/profile loaded on-demand)
```

---

## Key Takeaways

✅ **Strengths**:
- Real browser execution (not static analysis)
- Comprehensive audit scope (5 categories)
- Actionable recommendations with code examples
- Free, open-source
- Excellent for detecting performance regressions
- Core Web Vitals alignment (Google ranking factor)

⚠️ **Weaknesses**:
- Only catches ~57% of accessibility issues
- Results vary based on device/network simulation
- Can't test authenticated pages easily
- SEO audits are basic (no content analysis)
- Doesn't detect all security issues

🎯 **Best Used For**:
- Pre-release performance audits
- Accessibility baseline assessment
- SEO health checks
- Performance budgeting + monitoring
- CI/CD regression detection
- Developer education (understanding Web Vitals)

---

## References

- **Web Vitals**: https://web.dev/vitals/
- **Lighthouse Docs**: https://github.com/GoogleChrome/lighthouse
- **Core Web Vitals Guide**: https://web.dev/core-web-vitals/
- **Lighthouse Performance Audit**: https://github.com/GoogleChrome/lighthouse/blob/main/docs/variability.md
