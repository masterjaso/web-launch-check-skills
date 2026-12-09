# Performance

Start with the route, device and concern. Separate the user-facing outcome from the bytes, rendering or interaction work that may explain it. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

## Original checklist

### Image Compression and Size Optimization

**ID:** PRF-1 · **Base severity:** Medium · **Provenance:** Source item 11

Image optimization matches encoded bytes, dimensions and load priority to the rendered use.

- **Say this to an agent:** “Check the images on this page at phone and desktop widths. Show actual transferred bytes and tell me which element determines Largest Contentful Paint.”
- **Distinguish:** A large transfer can contribute to LCP; image size alone does not establish which element was slow or why. See [PRF-2: Page Load Speed Test](performance.md#page-load-speed-test).
- **Verify:** Inspect responsive sources, dimensions, bytes and waterfalls on agreed devices. Check that eagerly loaded content is appropriate, especially the LCP image.
- **Pass:** Images meet the project budget without visible quality or layout problems. Do not apply one universal byte target or lazy-load the main LCP image blindly.
- **If it fails:** Resize and encode effectively, reserve layout space and defer genuinely offscreen images.

### Page Load Speed Test

**ID:** PRF-2 · **Base severity:** High · **Provenance:** Source item 12

Core Web Vitals measure loading (LCP), interaction responsiveness (INP) and visual stability (CLS).

- **Say this to an agent:** “Report Core Web Vitals for this route and device class. Keep real-user percentiles separate from the lab diagnostics.”
- **Distinguish:** Bundle weight is an input; user-facing responsiveness and loading metrics describe the result. See [PRF-3: JavaScript and CSS Weight](performance.md#javascript-and-css-weight).
- **Verify:** Prefer real-user data at the 75th percentile with device and period recorded. Use repeated lab runs as diagnostics; TBT is not a measured INP substitute. Do not send private URLs to external services without approval.
- **Pass:** Good field thresholds are LCP ≤2.5 s, INP ≤200 ms and CLS ≤0.1 at p75. If field data is absent, report the lab result separately and mark field status unverified.
- **If it fails:** Use waterfall and interaction traces to fix the observed bottleneck; retest on comparable conditions.

## Additional checks

### JavaScript and CSS Weight

**ID:** PRF-3 · **Base severity:** Medium · **Provenance:** Added check

Transfer size is the network cost of JS/CSS; parse and execution costs are separate.

- **Say this to an agent:** “Find the biggest script or stylesheet cost on the key routes. Separate network transfer from script execution and compare with an agreed budget.”
- **Distinguish:** Compressed transfer, cache reuse and execution time can improve or regress independently. See [PRF-4: Compression and Caching](performance.md#compression-and-caching).
- **Verify:** Inspect compressed transfer and runtime measurements for key routes against agreed budgets. Compare realistic baselines before recommending a split.
- **Pass:** Key routes meet documented budgets or tradeoffs; the evidence names devices, routes and what was measured.
- **If it fails:** Remove unused code, defer noncritical work and split only where measuring shows benefit.

### Compression and Caching

**ID:** PRF-4 · **Base severity:** Medium · **Provenance:** Added check

Compression reduces transfer bytes; caching controls whether a response may be reused and for how long.

- **Say this to an agent:** “Compare encoding and cache rules for this page, its versioned assets and its signed-in views. Don't alter the cache.”
- **Distinguish:** Compression changes bytes transferred now; caching governs whether a later request can reuse a response. See [PRF-3: JavaScript and CSS Weight](performance.md#javascript-and-css-weight).
- **Verify:** Inspect actual content encoding and cache directives on representative HTML, versioned assets and authenticated responses. Check revalidation and sensitivity.
- **Pass:** Compressible assets are appropriately encoded; immutable caching is confined to versioned content; personalized data is not shared through caches.
- **If it fails:** Tune compression, version static assets, and use appropriate private, no-store or revalidation policies.
