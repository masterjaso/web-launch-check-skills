# Performance

Choose the matching check rather than opening unrelated domains. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

### Image Compression and Size Optimization

**ID:** PRF-1 · **Base severity:** Medium · **Provenance:** Source item 11

- **Meaning:** Image optimization matches encoded bytes, dimensions and load priority to the rendered use.
- **Verify:** Inspect responsive sources, dimensions, bytes and waterfalls on agreed devices. Check that eagerly loaded content is appropriate, especially the LCP image.
- **Pass:** Images meet the project budget without visible quality or layout problems. Do not apply one universal byte target or lazy-load the main LCP image blindly.
- **If it fails:** Resize and encode effectively, reserve layout space and defer genuinely offscreen images.

### Page Load Speed Test

**ID:** PRF-2 · **Base severity:** High · **Provenance:** Source item 12

- **Meaning:** Core Web Vitals measure loading (LCP), interaction responsiveness (INP) and visual stability (CLS).
- **Verify:** Prefer real-user data at the 75th percentile with device and period recorded. Use repeated lab runs as diagnostics; TBT is not a measured INP substitute. Do not send private URLs to external services without approval.
- **Pass:** Good field thresholds are LCP ≤2.5 s, INP ≤200 ms and CLS ≤0.1 at p75. If field data is absent, report the lab result separately and mark field status unverified.
- **If it fails:** Use waterfall and interaction traces to fix the observed bottleneck; retest on comparable conditions.

### JavaScript and CSS Weight

**ID:** PRF-3 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** Transfer size is the network cost of JS/CSS; parse and execution costs are separate.
- **Verify:** Inspect compressed transfer and runtime measurements for key routes against agreed budgets. Compare realistic baselines before recommending a split.
- **Pass:** Key routes meet documented budgets or tradeoffs; the evidence names devices, routes and what was measured.
- **If it fails:** Remove unused code, defer noncritical work and split only where measuring shows benefit.

### Compression and Caching

**ID:** PRF-4 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** Compression reduces transfer bytes; caching controls whether a response may be reused and for how long.
- **Verify:** Inspect actual content encoding and cache directives on representative HTML, versioned assets and authenticated responses. Check revalidation and sensitivity.
- **Pass:** Compressible assets are appropriately encoded; immutable caching is confined to versioned content; personalized data is not shared through caches.
- **If it fails:** Tune compression, version static assets, and use appropriate private, no-store or revalidation policies.
