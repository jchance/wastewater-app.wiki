# Verification and Contributing

How numbers on this site get checked, and what to do before changing one.

> [!WARNING]
> **Verify every number against your own plant's data, your permit, and your regulatory authority before acting on it.** This site is a study and field reference. It is not a design document, not a compliance document, and not a substitute for your employer's written program.

## The standard

A wastewater operator's calculation can end in a permit violation, a wasted tanker of chemical, or a bad decision at a confined space entry. **A plausible-looking wrong number is worse than no number**, because it will be trusted.

So the rule for this project is:

> **Nothing goes on the site because it sounds right. Every number is either traced to a source or produced by running the code.**

That applies to the site and it applies to this wiki. Pages here cite file and line counts that were measured, not estimated, and worked examples that were executed rather than recalled.

## Three kinds of claim, three ways to check

**1. Regulatory claims** — cite the CFR at the subparagraph that says the thing, and link eCFR so a reader can land on the sentence. Where paraphrase would soften the meaning, quote verbatim. Where there is no citation, label it `practice` and say so. See [Safety Reference and Sourcing](Safety-Reference-and-Sourcing).

**2. Formulas and constants** — a formula on the reference page must be the form operators are actually taught, with its units stated. A constant must be explainable, not just correct: `HP_CONSTANT = 3960` carries a source comment deriving it from 33,000 ft·lb/min ÷ 8.34 lb/gal. See [Units and Rounding Conventions](Units-and-Rounding-Conventions).

**3. Calculator results** — **run the code.** Do not transcribe an expected answer from memory.

## Automated tests

The repository uses [Playwright Test](https://playwright.dev/docs/test-intro) for calculator unit tests and browser-level smoke tests. The calculator modules in `src/lib/` are plain TypeScript with no DOM or Astro dependency, so tests import the production functions directly rather than copying formulas into test-only implementations.

```bash
npm run test:unit # direct calculations, validation, and conversion checks; no browser/server
npm run test:e2e  # Chromium tests with an automatically started Astro server
npm test           # both suites
```

Unit tests are in `tests/unit/`; browser tests are in `tests/e2e/`. Unit tests should check independently verifiable examples, important input boundaries, and each calculator mode. Browser tests should stay focused on user-visible flows such as route rendering, calculator updates, validation feedback, and navigation/theme behavior.

Install Chromium locally before running the browser suite:

```bash
npx playwright install chromium
```

The e2e config starts Astro on port `4322` and reuses an existing server outside CI. CI installs Chromium and its Linux dependencies, then runs the type check, unit tests, browser tests, and production build before the Pages deploy job can run. Failure-only screenshots and traces help diagnose regressions without generating artifacts for every passing test.

## Checking the data modules

The reference pages are data, so measure them the same way:

```bash
npx tsx -e 'import {formulas,domains} from "/abs/path/src/data/formulas.ts";
console.log(formulas.length, domains.length)'
```

Every count on [Reference Data](Reference-Data) and [Safety Reference and Sourcing](Safety-Reference-and-Sourcing) was produced this way. Counting `id: "` with grep gives the wrong answer, because domain and group definitions use the same key.

## Build and type checks

```bash
npm run check    # astro check — types across .astro and .ts
npm run test:unit
npm run test:e2e
npm run build    # full production build
npm run dev      # local dev server
```

**Node ≥ 22.12 is required** (`engines` in `package.json`); `.nvmrc` pins `22`. If a command fails oddly, check `node -v` first — a stale shell default is the usual cause.

The automated suite complements—not replaces—the shown-work steps rendered by each calculator. A passing test is evidence for the cases covered, not proof that every result is correct; changes to formulas still need independently checked examples and domain review.

## Before changing a number

1. **Find its source.** A constant, a lib function, or a data array.
2. **Check whether it is duplicated.** `FT_PER_PSI` and `GAL_PER_CUFT` are each declared in two files.
3. **Add or update unit tests** for independently verified expected results, affected modes, and relevant boundaries.
4. **Check the shown-work steps**, not just the result — the step text is built separately and can drift out of agreement with the computation.
5. **Run `npm run test:unit`, `npm run check`, and `npm run build`.** Run `npm run test:e2e` when changing user-visible behavior.

## Adding content

| Adding | Where |
| --- | --- |
| A formula, conversion, abbreviation | append to the array in `src/data/*.ts` |
| A safety item | `src/data/safety.ts`, **with a tier and a citation** |
| A pie wheel | `src/data/pie-wheels.ts`, and set `pieWheel` on the matching formula |
| A new page | the three-file pattern — see [Site Content Model](Site-Content-Model) |
| A new calculator | lib module + component + `.mdx` — see [Calculator Architecture](Calculator-Architecture) |

New colors belong in `src/styles/tokens.css` with both theme values, never as literals in a component. See [Design System](Design-System).

## Reporting something wrong

If a number here is wrong, that is the most valuable bug report this project can get. Open an issue on the [repository](https://github.com/jchance/wastewater-app) with the page, the value, what it should be, and ideally where that comes from.

## Related pages

- [Units and Rounding Conventions](Units-and-Rounding-Conventions)
- [Calculator Architecture](Calculator-Architecture)
- [Safety Reference and Sourcing](Safety-Reference-and-Sourcing)
