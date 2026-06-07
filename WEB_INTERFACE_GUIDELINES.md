# Vercel Web Interface Guidelines

This document represents the Vercel Web Interface Guidelines. It serves as a persistent visual, interactive, accessibility, and performance checklist for AI agents and developers building interfaces in this codebase.

## Core Guidelines

### Accessibility

- **Icon-only buttons**: Need an explicit, descriptive `aria-label` (e.g. `<button aria-label="Close menu">...</button>`).
- **Form controls**: Must be explicitly linked to a `<label>` (via `for`/`htmlFor` or wrapping) or have an `aria-label` / `aria-labelledby`.
- **Keyboard handlers**: Any interactive element that isn't a native button or link must have keyboard event handlers (`onKeyDown`/`onKeyUp`).
- **Semantic elements**: Always prefer semantic elements before adding ARIA. Use `<button>` for actions, `<a>` or `<Link>` for navigation. Avoid `<div onClick>`.
- **Images**: Require descriptive `alt` text (or `alt=""` for purely decorative illustrations).
- **Decorative icons**: Add `aria-hidden="true"` to prevent screen readers from reading raw SVG or icon codes.
- **Asynchronous updates**: Dynamic changes like toasts, validation alerts, or loading alerts need `aria-live="polite"` or `aria-live="assertive"`.
- **Headings structure**: Maintain hierarchical heading depths (`<h1>`–`<h6>`) sequentially.
- **Heading anchors**: Include `scroll-margin-top` on heading anchors to prevent overlapping sticky headers.
- **Skip Links**: Include a skip-to-main-content link for keyboard accessibility.

### Focus States

- **Visible focus indicator**: Every interactive control must have a visible focus style, e.g., `focus-visible:ring-2` or equivalent.
- **Outline suppression**: Never use `outline-none` / `outline: none` without providing an alternative focus style.
- **Focus triggers**: Use `:focus-visible` instead of `:focus` to prevent showing focus rings on click events.
- **Compound controls**: Use `:focus-within` to style borders or wrappers on group inputs.

### Forms

- **Metadata**: Add a valid, descriptive `name` and standard `autocomplete` attributes to all inputs (e.g., `email`, `tel`, `current-password`).
- **Input types**: Use correct semantic input types (`email`, `tel`, `url`, `number`) and correct `inputmode` to trigger appropriate mobile keyboards.
- **No paste blockers**: Never intercept `onPaste` and run `preventDefault()` to block paste.
- **Emails, codes, usernames**: Set `spellCheck={false}` on fields where spell checking is redundant.
- **Unified hit targets**: Labels and their associated inputs (e.g. checkboxes/radios) must share a unified clickable hit target without dead zones.
- **Submission states**: Keep the submit button enabled until the exact request starts; render a loading spinner during active submission.
- **Inline errors**: Position errors next to input fields. Focus the first field with an error upon failed form submission.
- **Placeholders**: End placeholder text with `…` and show an illustrative example pattern.
- **Non-auth fields**: Use `autocomplete="off"` to prevent password managers from incorrectly triggering on fields like search forms.
- **Unsaved warning**: Warn users before leaving the page with unsaved modifications (`beforeunload` or router guards).

### Animations

- **Reduced motion**: Respect user accessibility preferences by wrapping CSS animations or JS transition logic in `@media (prefers-reduced-motion: reduce)`.
- **Compositor-friendly**: Only animate CSS properties like `transform` and `opacity` to avoid layout thrashing.
- **Transitions**: Do not use `transition: all`. Explicitly list the properties to animate (e.g. `transition: transform 0.2s, opacity 0.2s`).
- **Origin**: Set the correct, explicit `transform-origin` for rotations and scales.
- **Interruptible animations**: Ensure visual transitions are interruptible and immediately respond to new user clicks mid-transition.

### Typography

- **Ellipses**: Use `…` (horizontal ellipsis entity) instead of three dots `...`.
- **Quotes**: Use curly typographic quotation marks (`“` and `”`) instead of straight quotes (`"`).
- **Non-breaking spaces**: Use non-breaking spaces (`&nbsp;` or `\u00A0`) for measurements (`10&nbsp;MB`), shortcuts (`⌘&nbsp;K`), or single-word brand names.
- **Loading states**: End active loading text with a horizontal ellipsis, e.g. `"Loading…"` or `"Saving…"`.
- **Tabular figures**: Use `font-variant-numeric: tabular-nums` for grids, tables, and numeric comparisons.
- **Headings layout**: Prevent typographic widows by using `text-wrap: balance` or `text-pretty` on all h1-h6 headlines.

### Content Handling

- **Text wrapping**: Ensure containers for dynamic text use `truncate`, `line-clamp-*`, or `break-words` to prevent layout overflow.
- **Flexbox layout**: Add `min-w-0` to flex child containers containing text to allow truncation rules to fire.
- **Empty states**: Always design and handle empty states. Never render broken, blank, or layout-shifted boundaries for empty datasets.

### Performance & Images

- **Layout shift**: Always specify explicit `width` and `height` dimensions on `<img>` tags to reserve layout space and prevent Cumulative Layout Shift (CLS).
- **Lazy loading**: Use `loading="lazy"` on all images appearing below the initial page fold.
- **Critical assets**: Use `loading="eager"` or `fetchpriority="high"` for critical hero images above the page fold.
- **Virtualization**: Use list virtualization (e.g., `content-visibility: auto`) for rendering large datasets exceeding 50 items.
- **Layout thrashing**: Avoid interleaving reads and writes to the DOM (e.g., calling `getBoundingClientRect` inside loops).
