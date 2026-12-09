# Legal and privacy

Compare what visitors are told with what the product actually does. Report observations separately from questions for a qualified reviewer. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

## Original checklist

### Privacy Policy

**ID:** LEG-1 · **Base severity:** Blocker · **Provenance:** Source item 1

A privacy notice explains what the operator actually collects, why and how people can contact it.

- **Say this to an agent:** “Compare the published privacy notice with the forms, vendors, storage and logs we actually use. List mismatches and legal questions separately.”
- **Distinguish:** The privacy notice describes handling of information; terms describe use of the service. See [LEG-2: Terms and Conditions](legal-privacy.md#terms-and-conditions).
- **Verify:** Compare the visible notice with the form, analytics, vendor and retention inventory. Include relevant hosting or server logs; a static UI alone does not prove no data collection.
- **Pass:** Notice is reachable where needed and matches observed practices. Record legal applicability or wording questions separately; do not certify compliance.
- **If it fails:** Correct discrepancies or refer unresolved obligations and wording to a qualified reviewer.

### Terms and Conditions

**ID:** LEG-2 · **Base severity:** High · **Provenance:** Source item 2

Terms explain the conditions for using the service or buying from it; a privacy notice serves a different purpose.

- **Say this to an agent:** “Check whether users can reach our applicable terms before signup or purchase and whether the flow contradicts anything we promise.”
- **Distinguish:** Terms govern the service relationship, not the full disclosure of data-handling practices. See [LEG-1: Privacy Policy](legal-privacy.md#privacy-policy).
- **Verify:** Review the owner's requirements and links in the relevant signup, checkout or service flow. Compare stated promises with actual behavior.
- **Pass:** When applicable, terms are reachable, identify the operator and contradict no observed flow. Record the basis for N.A. instead of guessing.
- **If it fails:** Have the owner and qualified reviewer approve terms that match the product.

### Cookie Consent Banner

**ID:** LEG-3 · **Base severity:** Blocker · **Provenance:** Source item 5

Consent covers applicable optional storage or tracking; opt-out signals and strictly necessary storage are different cases.

- **Say this to an agent:** “In a clean session, record what optional tracking does before a choice, after rejection and after withdrawal. Don't certify legal compliance.”
- **Distinguish:** A banner is a visible control; the vendor inventory helps show whether downstream tracking actually follows the choice. See [LEG-4: Third-party Script and Embed Inventory](legal-privacy.md#third-party-script-and-embed-inventory).
- **Verify:** Inventory storage, scripts and network activity in a clean session. Check initial, accept, reject and withdrawal behavior relevant to the intended audiences; confirm current regulator guidance where needed.
- **Pass:** Observed behavior matches documented consent or opt-out requirements and user choices persist and can be changed. Missing applicability or browser evidence is unverified.
- **If it fails:** Prevent applicable optional tracking before consent; honor rejection, withdrawal and relevant opt-out signals.

## Additional checks

### Third-party Script and Embed Inventory

**ID:** LEG-4 · **Base severity:** High · **Provenance:** Added check

A third-party inventory lists actual external services, what they receive and when they load.

- **Say this to an agent:** “List which third parties load on the agreed routes and when. Separate tags present in source from vendors actually observed in the browser.”
- **Distinguish:** A vendor can load without successfully delivering a measurement event; an event can work without being authorized for that consent state. See [MON-1: Website Analytics Configured](monitoring-analytics.md#website-analytics-configured).
- **Verify:** Combine source/configuration with observed network destinations across representative routes and consent states; inspect vendor purpose without sending personal data.
- **Pass:** Observed vendors have a documented purpose and appropriate privacy, consent and policy treatment; coverage limits are recorded.
- **If it fails:** Remove unintended integrations and align disclosures, gating and allowlists with what remains.

### Privacy Contact and Request Path

**ID:** LEG-5 · **Base severity:** Medium · **Provenance:** Added check

A privacy request path is how people reach the operator and how the operator handles requests.

- **Say this to an agent:** “Find the published privacy contact and compare it with the documented request workflow. Don't send a message; tell me if delivery isn't verified.”
- **Distinguish:** A reachable channel is one step; the ability to carry out retention and deletion requests is another. See [DAT-3: Retention and Deletion](data-backups.md#retention-and-deletion).
- **Verify:** Read the public channel and owner workflow. Use a prior approved delivery receipt or an owner-authorized test if delivery evidence is necessary; DNS alone proves neither inbox nor process.
- **Pass:** Where applicable, a usable channel and accountable handling process are verified, without claiming legal adequacy.
- **If it fails:** Publish or repair the contact path and establish handling, retention and escalation procedures.
