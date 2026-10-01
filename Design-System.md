# Design System

Tokens, layout conventions, and the rules that keep seven calculators and five reference pages looking like one site.
**Source:** `src/styles/tokens.css` (39) · `components.css` (112) · `calculator.css` (584) · `operator-math.css` (564) · `global.css` (171) · `navigation.css` (184) · `base.css` (59) · `button.css` (28)
Written against app commit `7106fd0`.

## Tokens: one source of truth

`src/styles/tokens.css` is 39 lines and carries the entire palette. Its header states the contract:

> Single source of truth for the typeface and palette shared by page content (calculators, figures, the home sections) and the site chrome (header, footer, hero). Page-level components alias these rather than redeclaring their own copies, **so light/dark switching happens in exactly one place.**

| Token | Dark (default) | Light |
| --- | --- | --- |
| `--fg-ink` | `#e8f2f5` | `#102f43` |
| `--fg-body` | `#c1d0d7` | `#344a58` |
| `--fg-muted` | `#a7bbc4` | `#78909d` |
| `--fg-blue` | `#68c3eb` | `#1975a3` |
| `--fg-teal` | `#1bb29f` | `#15a795` |
| `--fg-teal-dark` | `#087d72` | `#087d72` |
| `--fg-coral` | `#f08b73` | `#d65b49` |
| `--fg-line` | `#405660` | `#dce8ec` |
| `--fg-pale-blue` | `#243841` | `#eaf4f8` |
| `--fg-paper` | `#1b2a32` | `#fff` |
| `--fg-canvas` | `#121e24` | `#f6f9fa` |

Plus `--fg-font: ui-sans-serif, system-ui, sans-serif`.

### Two structural choices

**Dark is the default.** The selector is `:root, :root[data-theme="dark"]` — dark values apply unless light is explicitly selected. Both because the audience often works at night or in poor light, and because it means an un-themed flash lands on dark rather than a white flare.

**`--fg-teal-dark` is identical in both themes** (`#087d72`). It is the one token that does not flip, used where a teal needs to read as an accent against white without becoming illegible.

### The aliasing convention

Component stylesheets do not use `--fg-*` names directly for text roles. They alias once at the top of their scope:

```css
.calc-page {
  --ink: var(--fg-ink);
  --body: var(--fg-body);
  --muted: var(--fg-muted);
  --line: var(--fg-line);
  --accent-text: var(--fg-teal);
}

html[data-theme="light"] .calc-page {
  --accent-text: var(--fg-teal-dark);
}
```

This buys two things. Component rules read in **semantic** terms (`--ink`, `--muted`) rather than palette terms. And a per-theme override needs one line in one place — the light-mode accent swap above is the whole light-mode treatment for accent text across every calculator.

Backgrounds use `--fg-*` directly, since `--fg-paper` and `--fg-canvas` are already semantic.

## Layout: the page column

Content pages share one measure, defined once in `components.css`:

```css
.page-column {
  --page-column-max: 68rem;
  --page-column-pad: clamp(1rem, 3vw, 2rem);
  width: 100%;
  max-width: var(--page-column-max);
  margin-inline: auto;
  padding-inline: var(--page-column-pad);
}
```

The comment explains why it exists: *"Matches the page body column so the hero and pagination line up with it."* Hero, body, and pagination are rendered by different components — without a shared measure they drift by a few pixels, and misalignment at that scale reads as sloppiness without being obviously diagnosable.

`.calc-page` deliberately repeats the same `68rem` and the same `clamp(1rem, 3vw, 2rem)` padding so calculators sit on the identical measure.

**One documented exception:**

```css
.page-column[data-family="math"] {
  --page-column-max: 76rem;
  --page-column-pad: 0rem;
}
```

Operator math pages run wider with no padding, because their value cards and pie figures are wide fixed-ish compositions that look cramped at 68rem.

## Grids: content decides the breakpoint

Media-query breakpoints are used sparingly. The dominant pattern is **intrinsic sizing** — the layout reflows when the content needs it to, not at a device width somebody guessed.

The calculator shell is the clearest case:

```css
.calc-page .calc {
  display: grid;
  /* At most two columns (inputs | results); stacks when a column would drop below 20rem. */
  grid-template-columns: repeat(
    auto-fit,
    minmax(max(min(100%, 20rem), calc((100% - 1rem) / 2)), 1fr)
  );
}
```

That expression caps the grid at two columns and collapses to one as soon as a column would fall under 20rem. No breakpoint, no device assumption — **20rem is the width below which an input column stops being usable**, which is a fact about the content.

Where a cap genuinely is a design decision, it is written plainly: the home page card grids use `repeat(3, minmax(0, 1fr))` at desktop. Four across was tried and the cards became too narrow to carry their descriptive text, so three is the maximum. Narrower viewports step down from there.

`grid-template-rows: subgrid` is used so cards in a row align their internal sections — titles with titles, descriptions with descriptions — regardless of differing text lengths.

## Interaction states

- **Focus is always visible**: `outline: 2px solid var(--fg-teal)`, never removed. This is a tool used on a phone with wet gloves and on a desktop by keyboard; losing the focus ring is not acceptable in either case.
- **Selected state** is a border change plus a tint, built with `color-mix(in srgb, var(--fg-teal) 12%, var(--fg-paper))` — so the tint derives from the live theme instead of being a second hard-coded color per mode.
- **`@media (prefers-reduced-motion: reduce)`** is honored; panel transitions are removed rather than merely shortened.
- **Errors** use `--fg-coral` with a border, never color alone — the message text carries the meaning.

## CSS-only interactivity

The tab patterns on the operator math pages are hidden radio inputs plus sibling selectors, with a source comment stating the intent: *"Tab switching stays CSS-only so the page works before hydration."*

The calculators do need JavaScript, because they compute. But every page that **can** work without it does.

## Why so much plain CSS

The site is built on Starlight with the DockIt theme, which brings Tailwind. Tailwind utilities appear in the chrome and in `components.css` (`@apply`). The calculator and operator-math stylesheets are plain CSS, deliberately:

- These are **dense, bespoke compositions** — pie figures, value cards, step lists — where a long utility string obscures the relationship between rules.
- They need **custom property aliasing** per scope, which is the mechanism that makes theming cheap.
- They need expressions Tailwind does not express well: `minmax(max(min(100%, 20rem), …))`, `subgrid`, `color-mix`.

Chrome and layout lean on the theme's utilities; the content components own their CSS.

## Related pages

- [Calculator Architecture](Calculator-Architecture) — the component structure these styles dress
- [Site Content Model](Site-Content-Model) — theme overrides and navigation
- [Offline and PWA](Offline-and-PWA) — where `--fg-canvas` shows up as the splash color
