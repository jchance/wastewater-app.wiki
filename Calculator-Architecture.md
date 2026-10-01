# Calculator Architecture

The pattern all seven calculators follow. Read this once and each individual calculator page becomes mostly a list of equations.

Written against app commit `7106fd0`.

## The shape of a calculator

```
src/content/docs/calculators/chemical-dosage.mdx   route and hero text
src/components/calculators/DosageCalculator.astro  markup, styles, client script
src/lib/dosage.ts                                  math and validation
src/styles/calculator.css                          layout shared by all seven
```

The hard rule is that **`src/lib/` never imports from a framework.** No Astro, no DOM, no browser globals. Every module is plain TypeScript taking an input object and returning a result object. That is what makes the math auditable and testable on its own, and it is why these wiki pages can describe the math without describing any UI.

## No framework, no backend

There is no React, Vue, or Svelte here, and no server. Each calculator ships a single `<script>` that imports its own `lib` module directly; Astro bundles and tree-shakes it. The whole site is static files.

Two consequences worth knowing:

- **It works offline.** Nothing is fetched to compute an answer. See [Offline and PWA](Offline-and-PWA).
- **Your numbers never leave the device.** No analytics on inputs, no network calls, nothing stored server-side.

## The result contract

Every `lib` module exposes one entry point returning a discriminated union:

```ts
export type DosageOutcome =
  | { ok: true; result: DosageResult }
  | { ok: false; message: string };
```

So a validation failure is a normal return value, not an exception, and the message is written for an operator rather than a developer — "Dose and flow need to be greater than zero," not "ValidationError: field out of range."

TypeScript then forces the UI to handle both cases before touching `result`.

## Modes and conditional fields

Six of the seven have **modes** — the tabs across the top. Chemical Dosage is the exception; it has one job. A mode changes which inputs are shown *and* which are validated, and both come from one declaration:

```ts
export const modeFields: Record<ProcessMode, (keyof ProcessInput)[]> = {
  fm:   ["flow", "bod", "aerationVolume", "mlvss"],
  mcrt: ["aerationVolume", "mlss", "clarifierVolume", ...],
  svi:  ["ssv30", "mlss"],
  was:  ["targetMcrt", "aerationVolume", ...],
};
```

This matters for a reason that is easy to miss: **a field the current mode does not read is never validated.** Leaving an irrelevant box blank cannot block an answer. The calculators that also branch on a *shape* or *media type* (clarifier, pumping, loading) use an `activeFields()` function instead, which narrows the list further.

A handful of inputs are genuinely optional and listed in `optionalFields`. Blank means "skip this," not "zero" — except in Process Control, where blanks are explicitly coerced to `0` before validation because a missing clarifier really does contribute no solids.

## Server-rendered first result

Each `.astro` component computes a result at **build time** using a set of example values:

```ts
const initial: DosageInput = { dose: 6, flow: 4, flowUnit: "mgd", strength: 12.5, specificGravity: 1.2 };
const outcome = calculateDosage(initial);
```

So the page arrives already showing a filled-in, worked example. It is useful with JavaScript disabled, it screenshots properly, and there is no flash of empty boxes.

**Those example values are exactly what the worked example on each wiki page uses.** They are the numbers you see when you first open the calculator.

## Showing the work

The results panel is not the point — the steps underneath it are. Every module exports a `steps()` function returning `{ what, math }` pairs:

```ts
{ what: "Pump rate", math: "158.5 gal ÷ 2.53 min = <b>62.6 gpm</b>" }
```

Steps are rebuilt on every keystroke with the operator's own numbers substituted in, so what you see is the arithmetic that actually ran, not a generic formula. Steps that do not apply — a unit conversion when the input is already in MGD, a stage with no sample entered — return `null` and are filtered out rather than shown empty.

This is a deliberate teaching choice. An operator studying for a certification exam can copy the steps onto paper; one who distrusts the answer can check it line by line.

## Typical-range flags

Three calculators (clarifier, pumping, and parts of process control) compare a result against a published range and print a note:

```ts
{ text: "Within typical. At average flow: 400–800 gpd/ft².", level: "ok", concern: false }
```

> [!IMPORTANT]
> These ranges are **broad textbook bands for catching data-entry errors, not design criteria.** The code says so in a comment, the pages say so in the UI, and it bears repeating here. "Above typical" means look at your inputs again — it does not mean your plant is out of compliance, and "within typical" does not mean it is in compliance.

The `concern` flag is subtler than `level`. For a rate, only a *high* value is flagged. For detention time, **either** end is flagged, because too long is as much a problem as too short.

## Validation rules, in order

Every module applies the same sequence, over the fields the current mode actually uses:

1. Non-finite (blank or non-numeric) → *"Fill in every field to see the answer."*
2. Negative → *"Values can't be negative."*
3. Zero in a required field → *"Required values need to be greater than zero."*
4. Domain-specific checks, which is where the interesting ones live.

Wording varies slightly where a tighter message helps: Chemical Dosage says *"Fill in every field to see the feed rate"* and *"Dose and flow need to be greater than zero,"* Pipe Flow collapses steps 2 and 3 into *"Every value needs to be greater than zero,"* and the Stank Index says *"Fill in every box. The stank doesn't calculate itself."*

Those domain checks are the ones worth reading, because each encodes something real:

| Calculator | Check | Why |
| --- | --- | --- |
| Loading | effluent higher than influent | the samples are in the wrong order |
| Pipe flow | depth of flow > diameter | the pipe would be surcharged, not partly full |
| Pumping | pump-on at or below pump-off | the floats are reversed |
| Pumping | pump capacity ≤ incoming flow | the well never draws down |
| Process control | effluent solids alone exceed the target | the target MCRT is unreachable |
| Clarifier | fractional units in service | you cannot have 2.5 clarifiers |

Pumping float elevations are the one exception to the no-negatives rule: they are read against a site datum, so a below-grade level is legitimately negative and is skipped by the sign check.

## Formatting

One shared helper in `src/lib/dosage.ts` handles display rounding:

```ts
const digits = abs >= 1000 ? 0 : abs >= 10 ? 1 : abs >= 1 ? 2 : 3;
```

Fewer decimals as numbers get bigger, never scientific notation, always thousands separators. **Rounding is display-only** — the full float is carried through every intermediate calculation, so a displayed step may look like it does not quite reconcile when you check it on a calculator. Details in [Units and Rounding Conventions](Units-and-Rounding-Conventions).

## Adding a calculator

1. Write `src/lib/yourthing.ts`: input interface, result interface, `calculateYourThing()` returning the `ok` union, and a `yourThingSteps()`.
2. Write the `.astro` component. Import the lib module in both the frontmatter (for the build-time example) and the `<script>` (for live updates).
3. Add the `.mdx` route with a `kicker: Calculators`.
4. Register it in `src/config/menu.en.json` and in `FieldGuideHome.astro`, with an icon — on the home page, an icon means "interactive tool."
5. `npm run check` must report `0 errors`.
6. Add a wiki page here, including an **Assumptions and limits** section. If you cannot write that section honestly, the calculator is not finished.

## Per-calculator pages

| Calculator | Module | Modes |
| --- | --- | --- |
| [Chemical Dosage](Calculator-Chemical-Dosage) | `dosage.ts` | — |
| [Loading and Removal](Calculator-Loading-and-Removal) | `loading.ts` | 4 |
| [Process Control](Calculator-Process-Control) | `processControl.ts` | 4 |
| [Clarifier and Tank Loading](Calculator-Clarifier-and-Tank-Loading) | `clarifier.ts` | 5 |
| [Pipe Flow](Calculator-Pipe-Flow) | `pipeFlow.ts` | 3 |
| [Pumping and Wet Well](Calculator-Pumping-and-Wet-Well) | `pumping.ts` | 3 |
| [Stank Index](Calculator-Stank-Index) | `stank.ts` | 3 |
