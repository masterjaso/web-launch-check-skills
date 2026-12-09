# UX and content

Follow a representative visitor journey at realistic widths and states. Separate presentation issues from a broken destination or unrecoverable step. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

## Original checklist

### Mobile Responsive Layout

**ID:** UX-1 · **Base severity:** High · **Provenance:** Source item 14

Responsive layout preserves usable content and controls across viewport conditions, not just screenshot widths.

- **Say this to an agent:** “Review this journey at narrow and wide widths. Show where controls, text or the next step become hard to use.”
- **Distinguish:** Responsive layout changes with available space; zoom and motion checks add distinct accessibility evidence. See [A11Y-5: Language, Zoom and Motion](accessibility.md#language-zoom-and-motion).
- **Verify:** Use a narrow, typical and wide viewport plus orientation or zoom as needed. Try navigation, forms and long content rather than relying on images alone.
- **Pass:** Key flows remain usable without unintended clipping, overlap or horizontal scroll; deliberately scrollable regions are identified.
- **If it fails:** Adjust flexible layout, breakpoints and touch interactions based on the failing flow.

### Custom 404 Page

**ID:** UX-2 · **Base severity:** Medium · **Provenance:** Source item 15

A not-found state explains that a route does not exist; a soft 404 presents that state with a successful status.

- **Say this to an agent:** “Use the approved missing-page example. Check both the returned status and whether visitors get a useful way back.”
- **Distinguish:** A helpful missing-page screen improves recovery; it doesn't fix the links that send people there. See [UX-3: Broken Link Detection](ux-content.md#broken-link-detection).
- **Verify:** Check a harmless unmatched path on the approved host and observe HTTP status and the rendered experience. Check framework fallback behavior separately for indexable routes and assets.
- **Pass:** Unknown public routes present useful recovery and a correct 404/410 where expected; documented client-only routing limitations are reported, not hidden.
- **If it fails:** Return a real not-found status at the applicable layer and offer navigation back to useful content.

### Broken Link Detection

**ID:** UX-3 · **Base severity:** Medium · **Provenance:** Source item 16

A broken link or asset cannot be used as intended; private and transient responses need different interpretation.

- **Say this to an agent:** “Check links on the agreed pages and report the source, destination and observed failure. Keep inaccessible external targets marked unverified.”
- **Distinguish:** Broken-link review finds bad paths; the 404 review checks what happens once a visitor gets there. See [UX-2: Custom 404 Page](ux-content.md#custom-404-page).
- **Verify:** Sample first-party links from representative routes at low volume. Check anchor targets and inspect redirect boundaries; do not crawl unrelated hosts or treat access blocks as confirmed dead links.
- **Pass:** No confirmed broken key links among tested pages; list coverage, intentionally private routes and unchecked external links separately.
- **If it fails:** Repair targets, move or remove dead links and make intentional access requirements clear.

### Clear and Consistent Call to Action

**ID:** UX-4 · **Base severity:** Medium · **Provenance:** Source item 20

A call to action states the main intended next step for the current page or state.

- **Say this to an agent:** “Tell me what action a new visitor is meant to take on this page. Check whether button labels, destinations and secondary actions support it.”
- **Distinguish:** A clear primary action starts the journey; a usable error state makes the journey recoverable. See [UX-6: Loading, Empty and Error States](ux-content.md#loading-empty-and-error-states).
- **Verify:** Compare intent with visible labels, priority and destinations; stop before submitting real payments, mail or other live operations.
- **Pass:** The preferred action is understandable and leads to the expected next step; secondary actions may coexist when intentional.
- **If it fails:** Clarify labels and priority, then retest the transition and any authorized end-to-end flow.

## Additional checks

### Placeholder and Demo Content Removed

**ID:** UX-5 · **Base severity:** High · **Provenance:** Added check

Placeholder content is unintended demo material, not deliberate sample data visibly labeled as such.

- **Say this to an agent:** “Scan the release for test copy, demo data and placeholder destinations. Show only examples appropriate to share with the project owner.”
- **Distinguish:** The right revision and settings do not prove demo content was removed from the published pages. See [OPS-1: Production Build and Environment Separation](ops-deploy.md#production-build-and-environment-separation).
- **Verify:** Inspect representative public views, metadata and flows; check owner-approved content and staging fixtures separately.
- **Pass:** No unintended placeholder or unsupported claim is visible in tested public surfaces.
- **If it fails:** Replace misleading content and keep demo fixtures clearly identified or out of production.

### Loading, Empty and Error States

**ID:** UX-6 · **Base severity:** Medium · **Provenance:** Added check

Loading, empty and error states tell the visitor whether work is pending, nothing matched or something failed.

- **Say this to an agent:** “Review approved loading, empty and error examples for this flow. Say what each state tells a visitor to do next and whether recovery is shown.”
- **Distinguish:** A clear action on the happy path doesn't cover feedback or recovery when work is pending or fails. See [UX-4: Clear and Consistent Call to Action](ux-content.md#clear-and-consistent-call-to-action).
- **Verify:** Use safe fixtures, local simulation or existing receipts to observe each relevant state without deliberately breaking production.
- **Pass:** Each tested state is distinguishable, says what is happening and offers a usable next step where applicable.
- **If it fails:** Use explicit state transitions and accessible feedback; provide controlled retry or recovery.
