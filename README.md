# Escape Velocity - Space Tourism UI

Multi-page Angular app built as a deliberate study: not just to make UI work,
but to reason about why it's built the way it is.

**[Live demo →](https://talia-protasova.github.io/escape-velocity/)**

---

## Why this exists

I wanted a contained project where every structural decision is intentional
and I can explain it. Space tourism was just a good excuse for interesting
typography and layout problems.

---

## A few decisions worth explaining

**Spacing tokens without semantic aliases**
Tokens are named `--space-48`, `--space-96` - not `--space-section`
or `--space-card-gap`. That's intentional. The same 48px unit appears
in a card, a nav item, and a section gap, etc. A semantic alias for each
would bloat the system with variables that map to the same value.
Units are units.


**Two animation triggers, not one**
Tab content transitions split image and text into separate triggers:
image at 420ms, text at 360ms, same easing curve.
The offset follows the visual weight. Image is heavier, arrives slightly later. That's it.

---

## Testing

108 unit tests - 108 passed.

Each test has a comment explaining *why* the assertion matters,
not just what it checks:
```typescript
// Without explicit type="button" the browser may treat it as type="submit"
// and trigger an unintended form submission
it('should have type="button" on explore button', ...)

// aria-live="polite" - screen readers announce content changes
// without interrupting the user
it('should have aria-live on text and picture sections', ...)
```

---

## Stack

Angular 19 · TypeScript · SCSS (ITCSS-influenced, BEM) ·
CSS custom properties · Jasmine / Karma  · GitHub Pages

---

## Design system
```
styles/tokens/
  _colors.scss      - base palette + semantic roles
  _typography.scss  - font families, type scale, letter spacing
  _spacing.scss     - pixel-based spacing scale
  _sizes.scss       - component and layout sizes
  _fluid.scss       - viewport-relative values
  _breakpoints.scss - SCSS variables for media queries
  _abstracts.scss   - geometric tokens (border-radius)
```

Spacing and sizes are separate files on purpose. Spacing is rhythm:
gaps, padding, margins. Sizes are components: icon dimensions,
touch targets, layout widths. Mixing them into one file would make
both harder to reason about.

Three base colors, everything derived from them.
Two typefaces with clear roles: Bellefair for headings,
Barlow Condensed for navigation and body.

Display sizes use fluid equivalents (`--fluid-text-xl: 14vw`)
so they scale with the viewport instead of breaking
at intermediate widths.

---

## Quality

All 4 routes: Lighthouse 100 / 100 / 100 / 100

Accessibility: WAVE - no errors detected on all 4 routes · AIM Score 10/10

---
## Getting started
```bash
npm install        # install dependencies
ng serve           # dev server 
ng test            # unit test
```
