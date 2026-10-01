# Three Names, One Formula

**Site page:** [/operator-math/three-names/](https://wastewater.jasonchance.com/operator-math/three-names/)
**Source:** `src/components/operator-math/ThreeNames.astro` (150 lines)
Written against app commit `7106fd0`.

## Purpose

Certification exams ask for "feed rate," "loading rate," and "mass" as if they were three topics. They are one formula with three job titles:

$$\text{something} \times 8.34 \times \text{something} = \text{pounds}$$

Recognizing that collapses three things to memorize into one, which matters under exam pressure and matters more at 2 a.m. when something is wrong.

## The tell: look at the middle slot

| On your sheet | What you have | What you get |
| --- | --- | --- |
| **Feed Rate** — you are adding a chemical | a **dose** and a **flow** in MGD | pounds per day |
| **Loading Rate** — something is coming at you | a **concentration** and a **flow** in MGD | pounds per day |
| **Mass** — something is sitting in a tank | a **concentration** and a **volume** in MG | pounds, total |

**A flow moving past you gives a rate — pounds *per day*. A tank volume sitting still gives a total — just *pounds*.**

That single distinction is the whole page. Feed rate and loading rate are not even different arithmetic; they differ only in whether you put the chemical there or it arrived on its own. Mass is the one that is genuinely different, and the difference is in the units: **MGD versus MG.**

## The three scenarios

**1. Feed rate — you are adding it.** At the panel: carrying 2.0 mg/L of chlorine into 0.5 MGD.

$$2.0 \times 8.34 \times 0.5 = 8.3\ \text{lb/day}$$

That is what you order against and what the day tank has to keep up with.

**2. Loading rate — it is coming at you.** From the lab sheet: influent BOD 180 mg/L, plant taking 2.0 MGD.

$$180 \times 8.34 \times 2.0 = 3{,}000\ \text{lb/day of BOD}$$

Same arithmetic. Nobody dosed anything — this is what showed up at the headworks.

**3. Mass — it is sitting in the tank.** Walking the aeration basin: 0.75 MG holding 2,400 mg/L of mixed liquor.

$$2{,}400 \times 8.34 \times 0.75 = 15{,}000\ \text{lb of solids}$$

Note what changed: the third number is **MG, a volume, not MGD, a flow.** So the answer is pounds sitting there, not pounds per day. Nothing is moving.

## Why this is worth a page

The practical payoff is in troubleshooting. Once feed, load, and inventory are visibly the same arithmetic, they become directly comparable — you can hold "3,000 lb/day of BOD arriving" against "15,000 lb of solids in the basin" and have the ratio mean something. That ratio is the F/M ratio, and it stops being a formula to memorize and becomes an obvious question: how much food per pound of bug.

[Process Control](Calculator-Process-Control) does exactly this, which is why its shown work labels every line as a rate or an inventory.

## Related pages

- [Davidson Pie Chart](Operator-Math-Davidson-Pie-Chart) — the memory device these all share
- [Chemical Dosage](Calculator-Chemical-Dosage) — feed rate, with purity and specific gravity
- [Loading and Removal](Calculator-Loading-and-Removal) — loading rate across the plant
- [Process Control](Calculator-Process-Control) — where mass and rate meet

## Implementation notes

Static markup, no JavaScript, no lib module — the numbers are fixed teaching examples rather than anything computed. The three equations reuse the same value-card layout as the Davidson page, each with an `aria-label` reading the math aloud in words.
