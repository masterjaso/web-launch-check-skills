# Accessibility

Choose the matching check rather than opening unrelated domains. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

### Image Alt Text

**ID:** A11Y-1 · **Base severity:** Medium · **Provenance:** Source item 10

- **Meaning:** A text alternative conveys an image's purpose in its context; decorative images add no information.
- **Verify:** Review representative informative, decorative and functional images, including accessible names of image-only controls.
- **Pass:** Meaningful images have equivalent alternatives, decorative images are ignored by assistive technology, and image controls have a usable name.
- **If it fails:** Write context-specific alternatives and mark genuinely decorative images appropriately.

### Color Contrast

**ID:** A11Y-2 · **Base severity:** High · **Provenance:** Source item 13

- **Meaning:** Contrast is the luminance difference between an identifiable foreground and background; text and non-text rules differ.
- **Verify:** Measure representative states, including gradients and interaction states. Use current WCAG exceptions and criteria for applicable components.
- **Pass:** For WCAG AA, relevant normal/large text meet 4.5:1/3:1 respectively and required non-text visual information meets 3:1 where applicable; automation alone is not conformance.
- **If it fails:** Adjust foreground/background and state design; check keyboard focus separately under A11Y-3.

### Keyboard and Visible Focus

**ID:** A11Y-3 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** Keyboard access means operable controls without a pointer; focus visibility and order show where action will occur.
- **Verify:** Walk the main flows by keyboard; check dialogs, escape paths, visibility, obscured focus and logical return focus.
- **Pass:** Tested controls work with keyboard, focus is discernible and not trapped or hidden by layout contrary to applicable criteria.
- **If it fails:** Use native controls where appropriate and manage focus through dialogs and route changes.

### Form Labels and Error Messages

**ID:** A11Y-4 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** Labels identify fields; errors tell people what went wrong and how to fix it.
- **Verify:** Check accessible names and errors with a keyboard and suitable assistive technology or accessibility tree. Exercise validation using authorized non-delivering fixtures.
- **Pass:** Required inputs have clear labels, errors identify the affected fields and useful correction guidance is available where appropriate.
- **If it fails:** Associate labels and errors programmatically and preserve valid input after an error.

### Language, Zoom and Motion

**ID:** A11Y-5 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** Language, resizing/reflow, pointer target size and motion are distinct accessibility concerns.
- **Verify:** Check language metadata, zoom and 320 CSS-pixel reflow where applicable, target size/spacing exceptions and relevant reduced-motion behavior; record which subchecks were exercised.
- **Pass:** Relevant subchecks meet the applicable WCAG criteria and project motion expectations; preserve exceptions such as inherently two-dimensional content.
- **If it fails:** Set language, support resizing, accommodate smaller layouts and provide accessible motion controls or alternatives.
