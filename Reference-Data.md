# Reference Data

How the five Operator Reference pages are structured and where their content lives.
Written against app commit `7106fd0`. All counts below were produced by importing the modules and measuring them, not by eye.

## The five pages

| Page | Data module | Size |
| --- | --- | --- |
| [Formulas](https://wastewater.jasonchance.com/operator-reference/formulas/) | `src/data/formulas.ts` | 75 formulas in 7 domains |
| [Pie Wheels](https://wastewater.jasonchance.com/operator-reference/pie-wheels/) | `src/data/pie-wheels.ts` | 12 wheels |
| [Conversion Factors](https://wastewater.jasonchance.com/operator-reference/conversion-factors/) | `src/data/conversions.ts` | 26 conversions in 6 groups |
| [Abbreviations](https://wastewater.jasonchance.com/operator-reference/abbreviations/) | `src/data/abbreviations.ts` | 73 entries |
| [Safety](https://wastewater.jasonchance.com/operator-reference/safety/) | `src/data/safety.ts` | 37 items in 8 sections |

**Every one of these pages is data plus a renderer.** The `.mdx` file sets the route and frontmatter; a component maps over an exported array. Nothing is hand-written markup, which is why the pages stay consistent and why adding an entry is a one-line change.

## Formulas

`src/data/formulas.ts` is the largest file on the site (1,177 lines). Its central idea is that **a formula is structured data, not a string.**

```ts
type FormulaExpression =
  | { num: string[]; den?: string[]; suffix?: string }   // a fraction or product
  | { raw: string; suffix?: string };                    // anything else
```

The renderer draws a real fraction bar from `num` and `den`. `raw` is the escape hatch for shapes that are not products or quotients.

Each `Formula` carries an `id`, `name`, `domain`, optional `pieWheel` slug, optional `note`, optional `keywords`, and an array of `variants`. A **variant** is one labeled form of the same formula — this is how US and metric versions, or "from diameter" and "from radius," sit together under one heading instead of competing as separate entries.

**28 of 75 formulas have more than one variant; the most any one has is 4.** The labels in use:

> US · Metric · From diameter · From radius · US · from flow · US · from distance · Metric · from flow · Metric · from distance · AC circuit · DC circuit · From horsepower · From electrical demand

### Domains

| Domain | Count | Blurb on the page |
| --- | --- | --- |
| General & Everyday Math | 7 | Averages, percent removal, temperature and detention time. |
| Area & Volume | 10 | Tank and channel geometry — the starting point for most volume math. |
| Flow & Hydraulics | 5 | Velocity, flow rate, force and pump cycle timing. |
| Process Control | 19 | Loading rates, sludge age, SVI, return rates and filter performance. |
| Lab & Chemistry | 22 | Titrations, solids, BOD, normality and molarity. |
| Chemical Feed | 3 | Feed rate and chemical feed pump settings. |
| Pumps & Electrical | 9 | Horsepower, efficiency, watts and amps. |

Lab & Chemistry and Process Control carry more than half the page between them, which reflects what actually turns up on certification exams.

**`keywords`** holds extra search terms that do not appear in the rendered text — so searching "sludge age" finds MCRT even though the page says "mean cell residence time."

### The wheel link

**12 of 75 formulas carry a `pieWheel` id**, and the relationship is two-way: `Formula.pieWheel` points at a wheel slug, and `PieWheel.formulaIds` points back at the formulas it serves. Only relationships that genuinely fit the multiply-underneath-the-line shape get a wheel — see [Davidson Pie Chart](Operator-Math-Davidson-Pie-Chart).

## Pie Wheels

12 wheels, each a `top` part and 2–4 `wedges`, with the rules printed alongside. A `WheelPart` is `{ lines: string[]; sub?: string }` — `lines` exists because labels like "Chemical Feed, 100% Purity" need an explicit line break rather than whatever the box width produces.

The four printed rules are in `pieWheelRules`, including the one that causes wrong answers in the field: *"Your numbers have to already be in the units printed on the wheel — convert first."*

## Conversion Factors

26 conversions across 6 groups: Length & Area (6), Volume & Weight (7), Flow (3), Pressure & Head (4), Power (1), Reference Values (5).

The shape is `{ from: string; to: string[] }` — **one base quantity, many equivalents.** That is why `1 mile` lists both `5,280 ft` and `1.61 km` on one row instead of appearing twice.

This is a deliberately **short** table. It covers what an operator converts at the bench, not everything convertible.

## Abbreviations

73 entries, flat `{ short, long }`, alphabetized in the source. Subscripts are stored as real Unicode characters (`BOD₅`, `H₂S`), not markup, so the data stays renderer-independent and remains searchable by the browser's own find.

## Safety

The most carefully built data file on the site, and the only one with a **provenance model**. Covered in full in [Safety Reference and Sourcing](Safety-Reference-and-Sourcing).

## Adding an entry

Append to the exported array. The page picks it up at build time; no component changes are required unless a new `domain` or `group` is introduced, in which case add it to the corresponding `domains` / `conversionGroups` array first — the renderer iterates groups and will silently skip items whose group it does not know about.

## Related pages

- [Site Content Model](Site-Content-Model) — how these pages are routed and navigated
- [Units and Rounding Conventions](Units-and-Rounding-Conventions) — the constants and rounding behind the calculators
- [Safety Reference and Sourcing](Safety-Reference-and-Sourcing)
