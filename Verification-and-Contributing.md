# Verification and Contributing

How numbers on this site get checked, and what to do before changing one.
Written against app commit `7106fd0`.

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

## Running a calculator outside the browser

Every `src/lib/*.ts` module is plain TypeScript with no DOM or Astro dependency, which is specifically what makes this possible. A small harness can import them directly:

```ts
// run.ts
import { calculateDosage, dosageSteps } from "/abs/path/src/lib/dosage";
const out = calculateDosage("feed", { /* the site's exact defaults */ });
console.log(JSON.stringify(out, null, 2));
```

```bash
source ~/.nvm/nvm.sh && nvm use 22
npx tsx run.ts
```

Two things that will trip you up:

- **Get the defaults from the component, not from the page.** `grep 'value="[0-9]'` finds nothing — inputs bind expressions. Use `grep -n 'const initial' -A 30 src/components/calculators/*.astro`.
- **Some defaults are deliberately blank** (`NaN`), which changes the shape of the result. A worked example written without checking that will describe a stage the calculator did not compute.

Both of those caused real errors in drafts of this wiki, caught by checking the source afterward.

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
npm run build    # full production build
npm run dev      # local dev server
```

**Node ≥ 22.12 is required** (`engines` in `package.json`); `.nvmrc` pins `22`. If a command fails oddly, check `node -v` first — a stale shell default is the usual cause.

There is **no unit test suite.** The guard rails are the type checker, the build, and executing the lib modules directly against known inputs. That is a real gap and worth being honest about: a change to a lib module will not fail anything automatically if it produces a wrong-but-valid number.

The practical mitigation is that **every calculator shows its work.** Each module exports an `xSteps()` function producing the labeled intermediate values the result is built from, and those are rendered on the page. A wrong result is usually visible as a wrong intermediate step, by the operator, at the moment it matters.

## Before changing a number

1. **Find its source.** A constant, a lib function, or a data array.
2. **Check whether it is duplicated.** `FT_PER_PSI` and `GAL_PER_CUFT` are each declared in two files.
3. **Run the module** before and after and compare the full result object.
4. **Check the shown-work steps**, not just the result — the step text is built separately and can drift out of agreement with the computation.
5. **Run `npm run check` and `npm run build`.**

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
