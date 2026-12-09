# SEO and page metadata

Separate what the site publishes from what a crawler or share platform has actually processed. A correct tag is useful evidence, not a guarantee of external display. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

## Original checklist

### Meta Title and Description

**ID:** SEO-1 · **Base severity:** Medium · **Provenance:** Source item 6

A page title and meta description describe a page; search engines may choose different display text.

- **Say this to an agent:** “Show the titles and descriptions delivered on the named public pages. Flag duplicates and mismatches; don't promise a search-result snippet.”
- **Distinguish:** Search metadata and social cards use different fields. Neither guarantees the exact appearance in an external service. See [SEO-2: Social Share Preview Image (Open Graph)](seo-meta.md#social-share-preview-image-open-graph).
- **Verify:** Inspect raw or rendered metadata as appropriate on representative public indexable routes and compare it to the visible content.
- **Pass:** Key indexable pages have meaningful, non-placeholder metadata; a crawler's exact display is not promised.
- **If it fails:** Give important routes distinct, accurate titles and useful descriptions.

### Social Share Preview Image (Open Graph)

**ID:** SEO-2 · **Base severity:** Medium · **Provenance:** Source item 7

Open Graph metadata provides share-card information; platforms decide how to display it.

- **Say this to an agent:** “Check the Open Graph title and image on the named page. Verify the allowed image URL and say whether a platform preview was actually observed.”
- **Distinguish:** An ordinary page title is not proof of a social card; correct metadata is not proof a platform refreshed its cache. See [SEO-1: Meta Title and Description](seo-meta.md#meta-title-and-description).
- **Verify:** Inspect raw page metadata and the image response on approved hosts. Verify platform-specific constraints only for selected channels; do not submit private URLs to validators without permission.
- **Pass:** Tested share routes expose usable title, description and preview image for the stated channels; wider platform rendering is unverified unless checked.
- **If it fails:** Publish intentional metadata and a public image sized for the target channels.

### Favicon

**ID:** SEO-3 · **Base severity:** Low · **Provenance:** Source item 8

A favicon is a site's small identity icon; touch and manifest icons are separate surfaces.

- **Say this to an agent:** “Check the favicon a supported browser actually loads for this page and whether it is recognizable at tab size.”
- **Distinguish:** A favicon is for browser surfaces; the share-card image is a separate asset. See [SEO-2: Social Share Preview Image (Open Graph)](seo-meta.md#social-share-preview-image-open-graph).
- **Verify:** Inspect declared icon URLs, headers and square image dimensions where required. Check only the browser, search or install surfaces in scope.
- **Pass:** The intended icon resolves with a valid asset and meets the target surface's documented requirements. No automatic requirement for an Apple touch icon.
- **If it fails:** Provide a stable icon URL and add touch or manifest variants when the product needs them.

### Sitemap and robots.txt

**ID:** SEO-4 · **Base severity:** Medium · **Provenance:** Source item 9

A sitemap advertises URLs; robots.txt directs cooperative crawlers and is not an access control or reliable deindexing mechanism.

- **Say this to an agent:** “Compare the XML sitemap and robots rules with the URLs we intend to publish. Report conflicts without asking a search engine to recrawl.”
- **Distinguish:** A sitemap lists preferred URLs and robots rules constrain crawling. Neither is proof that a URL is indexed. See [SEO-5: Indexability and Canonical URL](seo-meta.md#indexability-and-canonical-url).
- **Verify:** Read both files if present and sample canonical URLs. Compare crawl rules with the intended production policy and current crawler limits.
- **Pass:** Crawl rules and sitemap coverage match the stated discovery plan; an intentionally absent optional file is not a failure. An accidental crawl block is reported.
- **If it fails:** Fix conflicting crawl rules and submit a sitemap only when it supports the site's discovery needs.

## Additional checks

### Indexability and Canonical URL

**ID:** SEO-5 · **Base severity:** Blocker · **Provenance:** Added check

Indexability is whether crawlers may index a route; a canonical link is a preference signal, not a redirect or guarantee.

- **Say this to an agent:** “For the pages we want in search, inspect their status, indexing directives and preferred URLs. Don't say they are indexed unless we have evidence.”
- **Distinguish:** An SEO canonical is a signal about preferred URL identity. It is not the redirect that sends users there. See [NET-5: Canonical Hostname and Redirects](transport-headers.md#canonical-hostname-and-redirects).
- **Verify:** Inspect HTTP status, robots meta/header and canonical signals on key intended public pages; record staging access controls separately.
- **Pass:** Public pages lack unintended blocking and canonical signals agree with intended destinations. Private staging uses access controls when confidentiality is required.
- **If it fails:** Correct unintended directives or host signals and protect nonpublic environments with authentication.

### Heading Structure

**ID:** SEO-6 · **Base severity:** Low · **Provenance:** Added check

Heading structure organizes sections for readers and assistive navigation; exactly one h1 is not a universal SEO rule.

- **Say this to an agent:** “Read the main heading and section outline as a visitor would. Point out where labels or order make the page hard to navigate.”
- **Distinguish:** A readable heading outline helps navigation; it does not prove that interactive controls can be used with a keyboard. See [A11Y-3: Keyboard and Visible Focus](accessibility.md#keyboard-and-visible-focus).
- **Verify:** Review the rendered headings and semantics on representative routes instead of enforcing tag counts.
- **Pass:** The page topic and section relationships are understandable and the semantic structure matches the visible hierarchy.
- **If it fails:** Use descriptive headings and logical nesting; style with CSS rather than choosing tags for size.
