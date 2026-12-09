# Accessibility

Separate content, interaction and user settings. A passing sample or automated scan is not a conformance verdict. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

## Original checklist

### Image Alt Text

**ID:** A11Y-1 · **Base severity:** Medium · **Provenance:** Source item 10

A text alternative conveys an image's purpose in its context; decorative images add no information.

- **Say this to an agent:** “Check informative, decorative and linked images separately. Explain whether the accessible text conveys the purpose in context.”
- **Distinguish:** Alt text is for the image's purpose in its page context; metadata for a share image serves a different audience. See [SEO-2: Social Share Preview Image (Open Graph)](seo-meta.md#social-share-preview-image-open-graph).
- **Verify:** Review representative informative, decorative and functional images, including accessible names of image-only controls.
- **Pass:** Meaningful images have equivalent alternatives, decorative images are ignored by assistive technology, and image controls have a usable name.
- **If it fails:** Write context-specific alternatives and mark genuinely decorative images appropriately.

### Color Contrast

**ID:** A11Y-2 · **Base severity:** High · **Provenance:** Source item 13

Contrast is the luminance difference between an identifiable foreground and background; text and non-text rules differ.

- **Say this to an agent:** “Measure contrast for these text and control states against their actual backgrounds. Report the sample and applicable target.”
- **Distinguish:** Passing a sampled text contrast check does not prove a visible focus indicator exists or meets its applicable requirements. See [A11Y-3: Keyboard and Visible Focus](accessibility.md#keyboard-and-visible-focus).
- **Verify:** Measure representative states, including gradients and interaction states. Use current WCAG exceptions and criteria for applicable components.
- **Pass:** For WCAG AA, relevant normal/large text meet 4.5:1/3:1 respectively and required non-text visual information meets 3:1 where applicable; automation alone is not conformance.
- **If it fails:** Adjust foreground/background and state design; check keyboard focus separately under A11Y-3.

## Additional checks

### Keyboard and Visible Focus

**ID:** A11Y-3 · **Base severity:** High · **Provenance:** Added check

Keyboard access means operable controls without a pointer; focus visibility and order show where action will occur.

- **Say this to an agent:** “Walk the main path using only the keyboard. Report where focus is lost, obscured or trapped; include what happens when a dialog closes.”
- **Distinguish:** A responsive layout can still have an unusable focus order; check both independently. See [UX-1: Mobile Responsive Layout](ux-content.md#mobile-responsive-layout).
- **Verify:** Walk the main flows by keyboard; check dialogs, escape paths, visibility, obscured focus and logical return focus.
- **Pass:** Tested controls work with keyboard, focus is discernible and not trapped or hidden by layout contrary to applicable criteria.
- **If it fails:** Use native controls where appropriate and manage focus through dialogs and route changes.

### Form Labels and Error Messages

**ID:** A11Y-4 · **Base severity:** Medium · **Provenance:** Added check

Labels identify fields; errors tell people what went wrong and how to fix it.

- **Say this to an agent:** “Check field labels and existing error states in an approved test form. Say what the visitor hears or sees and whether they can recover.”
- **Distinguish:** A useful error and a programmatic label do not prove the server validates the input. See [ABU-1: Form Data Validation](forms-abuse-auth.md#form-data-validation).
- **Verify:** Check accessible names and errors with a keyboard and suitable assistive technology or accessibility tree. Exercise validation using authorized non-delivering fixtures.
- **Pass:** Required inputs have clear labels, errors identify the affected fields and useful correction guidance is available where appropriate.
- **If it fails:** Associate labels and errors programmatically and preserve valid input after an error.

### Language, Zoom and Motion

**ID:** A11Y-5 · **Base severity:** Medium · **Provenance:** Added check

Language, resizing/reflow, pointer target size and motion are distinct accessibility concerns.

- **Say this to an agent:** “Sample page language, layout at zoom, pointer target sizes and reduced-motion behavior. Report each separately rather than calling the whole site accessible.”
- **Distinguish:** A mobile viewport check alone does not cover enlarged text, language metadata or motion preferences. See [UX-1: Mobile Responsive Layout](ux-content.md#mobile-responsive-layout).
- **Verify:** Check language metadata, zoom and 320 CSS-pixel reflow where applicable, target size/spacing exceptions and relevant reduced-motion behavior; record which subchecks were exercised.
- **Pass:** Relevant subchecks meet the applicable WCAG criteria and project motion expectations; preserve exceptions such as inherently two-dimensional content.
- **If it fails:** Set language, support resizing, accommodate smaller layouts and provide accessible motion controls or alternatives.
