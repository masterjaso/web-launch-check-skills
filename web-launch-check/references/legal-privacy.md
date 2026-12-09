# Legal and privacy

Choose the matching check rather than opening unrelated domains. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

### Privacy Policy

**ID:** LEG-1 · **Base severity:** Blocker · **Provenance:** Source item 1

- **Meaning:** A privacy notice explains what the operator actually collects, why and how people can contact it.
- **Verify:** Compare the visible notice with the form, analytics, vendor and retention inventory. Include relevant hosting or server logs; a static UI alone does not prove no data collection.
- **Pass:** Notice is reachable where needed and matches observed practices. Record legal applicability or wording questions separately; do not certify compliance.
- **If it fails:** Correct discrepancies or refer unresolved obligations and wording to a qualified reviewer.

### Terms and Conditions

**ID:** LEG-2 · **Base severity:** High · **Provenance:** Source item 2

- **Meaning:** Terms explain the conditions for using the service or buying from it; a privacy notice serves a different purpose.
- **Verify:** Review the owner's requirements and links in the relevant signup, checkout or service flow. Compare stated promises with actual behavior.
- **Pass:** When applicable, terms are reachable, identify the operator and contradict no observed flow. Record the basis for N.A. instead of guessing.
- **If it fails:** Have the owner and qualified reviewer approve terms that match the product.

### Cookie Consent Banner

**ID:** LEG-3 · **Base severity:** Blocker · **Provenance:** Source item 5

- **Meaning:** Consent covers applicable optional storage or tracking; opt-out signals and strictly necessary storage are different cases.
- **Verify:** Inventory storage, scripts and network activity in a clean session. Check initial, accept, reject and withdrawal behavior relevant to the intended audiences; confirm current regulator guidance where needed.
- **Pass:** Observed behavior matches documented consent or opt-out requirements and user choices persist and can be changed. Missing applicability or browser evidence is unverified.
- **If it fails:** Prevent applicable optional tracking before consent; honor rejection, withdrawal and relevant opt-out signals.

### Third-party Script and Embed Inventory

**ID:** LEG-4 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** A third-party inventory lists actual external services, what they receive and when they load.
- **Verify:** Combine source/configuration with observed network destinations across representative routes and consent states; inspect vendor purpose without sending personal data.
- **Pass:** Observed vendors have a documented purpose and appropriate privacy, consent and policy treatment; coverage limits are recorded.
- **If it fails:** Remove unintended integrations and align disclosures, gating and allowlists with what remains.

### Privacy Contact and Request Path

**ID:** LEG-5 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** A privacy request path is how people reach the operator and how the operator handles requests.
- **Verify:** Read the public channel and owner workflow. Use a prior approved delivery receipt or an owner-authorized test if delivery evidence is necessary; DNS alone proves neither inbox nor process.
- **Pass:** Where applicable, a usable channel and accountable handling process are verified, without claiming legal adequacy.
- **If it fails:** Publish or repair the contact path and establish handling, retention and escalation procedures.
