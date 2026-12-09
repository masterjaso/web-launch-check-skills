# UX and content

Choose the matching check rather than opening unrelated domains. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

### Mobile Responsive Layout

**ID:** UX-1 · **Base severity:** High · **Provenance:** Source item 14

- **Meaning:** Responsive layout preserves usable content and controls across viewport conditions, not just screenshot widths.
- **Verify:** Use a narrow, typical and wide viewport plus orientation or zoom as needed. Try navigation, forms and long content rather than relying on images alone.
- **Pass:** Key flows remain usable without unintended clipping, overlap or horizontal scroll; deliberately scrollable regions are identified.
- **If it fails:** Adjust flexible layout, breakpoints and touch interactions based on the failing flow.

### Custom 404 Page

**ID:** UX-2 · **Base severity:** Medium · **Provenance:** Source item 15

- **Meaning:** A not-found state explains that a route does not exist; a soft 404 presents that state with a successful status.
- **Verify:** Check a harmless unmatched path on the approved host and observe HTTP status and the rendered experience. Check framework fallback behavior separately for indexable routes and assets.
- **Pass:** Unknown public routes present useful recovery and a correct 404/410 where expected; documented client-only routing limitations are reported, not hidden.
- **If it fails:** Return a real not-found status at the applicable layer and offer navigation back to useful content.

### Broken Link Detection

**ID:** UX-3 · **Base severity:** Medium · **Provenance:** Source item 16

- **Meaning:** A broken link or asset cannot be used as intended; private and transient responses need different interpretation.
- **Verify:** Sample first-party links from representative routes at low volume. Check anchor targets and inspect redirect boundaries; do not crawl unrelated hosts or treat access blocks as confirmed dead links.
- **Pass:** No confirmed broken key links among tested pages; list coverage, intentionally private routes and unchecked external links separately.
- **If it fails:** Repair targets, move or remove dead links and make intentional access requirements clear.

### Clear and Consistent Call to Action

**ID:** UX-4 · **Base severity:** Medium · **Provenance:** Source item 20

- **Meaning:** A call to action states the main intended next step for the current page or state.
- **Verify:** Compare intent with visible labels, priority and destinations; stop before submitting real payments, mail or other live operations.
- **Pass:** The preferred action is understandable and leads to the expected next step; secondary actions may coexist when intentional.
- **If it fails:** Clarify labels and priority, then retest the transition and any authorized end-to-end flow.

### Placeholder and Demo Content Removed

**ID:** UX-5 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** Placeholder content is unintended demo material, not deliberate sample data visibly labeled as such.
- **Verify:** Inspect representative public views, metadata and flows; check owner-approved content and staging fixtures separately.
- **Pass:** No unintended placeholder or unsupported claim is visible in tested public surfaces.
- **If it fails:** Replace misleading content and keep demo fixtures clearly identified or out of production.

### Loading, Empty and Error States

**ID:** UX-6 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** Loading, empty and error states tell the visitor whether work is pending, nothing matched or something failed.
- **Verify:** Use safe fixtures, local simulation or existing receipts to observe each relevant state without deliberately breaking production.
- **Pass:** Each tested state is distinguishable, says what is happening and offers a usable next step where applicable.
- **If it fails:** Use explicit state transitions and accessible feedback; provide controlled retry or recovery.
