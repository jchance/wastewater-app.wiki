# Chemical Dosage

**Site page:** [/calculators/chemical-dosage/](https://wastewater.jasonchance.com/calculators/chemical-dosage/)
**Source:** `src/lib/dosage.ts` (95 lines) · `src/components/calculators/DosageCalculator.astro`
Written against app commit `7106fd0`.

## Purpose

You know the dose you want and the flow you are treating. You need the feed rate three ways: pounds per day for the paperwork, gallons per day for the day tank, and mL/min for the pump dial.

The chain is always the same: **dose and flow give pounds of active chemical, product strength converts active pounds to product pounds, and specific gravity converts product pounds to gallons.** Everything after that is just dividing by time.

## Why this module matters beyond this page

`dosage.ts` is the base module for the whole site. `LB_PER_GAL_WATER`, the `flowUnits` conversion table, and `formatNumber` live here and every other calculator imports them. If you change the pounds-per-gallon constant, you change all seven calculators.

## Inputs

| Input | Units | Notes |
| --- | --- | --- |
| Dose | mg/L | What you want in the water |
| Flow | MGD, gpm, or gal/day | Converted to MGD internally |
| Product strength | % active by weight | 100% for gas chlorine or dry feed |
| Specific gravity | — | Relative to water; ~1.0 for dry feed |

A preset dropdown fills strength and specific gravity for six common products:

| Product | Use | Strength | SG |
| --- | --- | --- | --- |
| Sodium hypochlorite | Disinfection | 12.5% | 1.20 |
| Sodium bisulfite | Dechlorination | 38% | 1.36 |
| Ferric chloride | Phosphorus removal | 40% | 1.42 |
| Liquid alum | Phosphorus removal | 48.5% | 1.33 |
| Sodium hydroxide | pH / alkalinity | 25% | 1.27 |
| Pure chemical | Gas or dry feed | 100% | 1.00 |

> [!WARNING]
> Those are **typical delivered strengths, and the specific gravities are approximate.** They vary by supplier and by lot. The real numbers are on your Certificate of Analysis or SDS — use the preset to get moving, then type in what your supplier actually shipped.

## Equations

**1. Flow to MGD.** gpm → MGD multiplies by 1440 min/day and divides by 1,000,000. gal/day just divides by 1,000,000.

**2. The pounds formula.** The one every operator memorizes:

$$\text{lb/day of active} = \text{dose (mg/L)} \times \text{flow (MGD)} \times 8.34$$

The 8.34 is pounds per gallon of water. It makes mg/L — a ratio by weight — come out as pounds. This is the Davidson pie chart in its most common form; see [Davidson Pie Chart](Operator-Math-Davidson-Pie-Chart) for why it works.

**3. Active pounds to product pounds.** You cannot feed 100% chemical if your drum is 12.5% chemical:

$$\text{lb/day of product} = \frac{\text{lb/day of active}}{\text{strength} \div 100}$$

**4. Weight of a gallon of product.**

$$\text{lb/gal} = 8.34 \times \text{specific gravity}$$

**5. Pounds to gallons, then to the pump dial.**

$$\text{gal/day} = \frac{\text{lb/day of product}}{\text{lb/gal}}
\qquad
\text{gal/hr} = \frac{\text{gal/day}}{24}$$

$$\text{mL/min} = \frac{\text{gal/day} \times 3785.41}{1440}$$

## Worked example

The values the page loads with — 6 mg/L of 12.5% hypochlorite at 4 MGD, specific gravity 1.20.

| Step | Arithmetic | Result |
| --- | --- | --- |
| Active chemical | 6 × 4 × 8.34 | **200.16 lb/day** |
| Product at 12.5% | 200.16 ÷ 0.125 | **1,601.28 lb/day** |
| Weight of product | 8.34 × 1.20 | **10.008 lb/gal** |
| Volume per day | 1,601.28 ÷ 10.008 | **160 gal/day** |
| Per hour | 160 ÷ 24 | **6.67 gal/hr** |
| Pump setting | 160 × 3785.41 ÷ 1440 | **420.6 mL/min** |

Verified by running `calculateDosage()` directly against these inputs.

The eightfold jump from 200 lb of active to 1,601 lb of product is the whole point of the strength step, and it is the step most often skipped. The difference between ordering 200 lb and ordering 1,600 lb is a very different delivery.

## Validation

| Condition | Message |
| --- | --- |
| Any field blank | Fill in every field to see the feed rate. |
| Dose or flow ≤ 0 | Dose and flow need to be greater than zero. |
| Strength ≤ 0 or > 100 | Product strength must be between 0 and 100%. |
| Specific gravity ≤ 0 | Specific gravity must be greater than zero. |

Strength is capped at 100 because a product cannot be more than entirely itself — a common typo is entering 125 for 12.5.

## Assumptions and limits

- **8.34 lb/gal is water at about 60°F.** Fine for wastewater at normal temperatures; it is the weight of the *water being dosed*, not of the chemical, which is what specific gravity handles separately.
- **This is a feed rate, not a demand calculation.** It tells you how much to feed to apply a chosen dose. Choosing the right dose — accounting for chlorine demand, for instance — is a different problem. See [Demand, Strength, Purity](Operator-Math-Demand-Strength-Purity).
- **No temperature correction on specific gravity.** SG shifts with temperature; for a day tank at ambient the error is small relative to the uncertainty in the delivered strength.
- **No residual or contact-time check.** Nothing here verifies you will meet a CT requirement.
- **Strength is percent by weight,** not by volume and not trade percent. Hypochlorite is sometimes sold as "trade percent" (available chlorine by volume); entering that number gives a wrong answer.

## Source walkthrough

- Lines 1–11 — constants and the `flowUnits` table, imported by every other calculator.
- Lines 13–30 — the `ChemicalPreset` interface and the six presets.
- Lines 32–47 — input, result, and outcome types.
- Lines 49–82 — `calculateDosage()`: validation, then the five computed values.
- Lines 84–95 — `formatNumber()`, the shared display-rounding helper. See [Units and Rounding Conventions](Units-and-Rounding-Conventions).

There is no `dosageSteps()` function; the shown work is built in the component because every step always applies.
