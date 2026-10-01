# Stank Index

**Site page:** [/calculators/stank-index/](https://wastewater.jasonchance.com/calculators/stank-index/)
**Source:** `src/lib/stank.ts` (253 lines) · `src/components/calculators/StankCalculator.astro`
Written against app commit `7106fd0`.

> [!WARNING]
> **This calculator is a joke.** It is not a real measurement, there is no such unit as a pound of stank, and nothing here has any scientific basis whatsoever. It is on the site because wastewater operators have a sense of humor about the job and the site would be poorer without one.
>
> **For actual odor work, see [Safety Reference and Sourcing](Safety-Reference-and-Sourcing).** Hydrogen sulfide is genuinely dangerous, it deadens your sense of smell at exactly the concentrations that can kill you, and "how bad does it smell" is a famously unreliable guide. Use a calibrated four-gas meter.

## Why document a joke page at all

Two reasons. It shares the same architecture as the six real calculators, so it is a clean example of the pattern without the burden of being correct. And if it is ever going to sit next to real engineering math, the wiki should state plainly which one it is — a page that is funny but ambiguous about its own seriousness would be a liability.

Its source header sets the tone: `LB_PER_SNIFF = 8.34`, commented *"Pounds of stank per pound of anything, per Standard Methods for the Examination of Nothing."* That 8.34 is the real pounds-per-gallon constant, borrowed as a punchline — the joke only lands for someone who has used the pounds formula.

## Modes

| Mode | Question |
| --- | --- |
| **Stank level** | Pounds of stank per day |
| **Nose-blind** | How long until you stop noticing |
| **Break room** | How far away to eat lunch |

## The model

A multiplicative factor stack, structured deliberately like a real loading calculation — which is the actual joke. Each factor is 1.0 at baseline and scales from there.

| Factor | Formula | Reasoning |
| --- | --- | --- |
| Heat | $\max(0.25,\ 1 + \frac{T - 60}{40})$ | "Every 40°F over 60 doubles the funk" |
| Wind | lookup | 0.5 away from the office → 2.0 straight at it |
| Crud | $1 + \frac{\text{days}}{7}$ | "A week of neglect doubles it" |
| Honey wagon | $1 + 0.5 \times \text{trucks}$ | Septage receiving |
| Grease trap | 1.0 or 1.5 | Labeled "Yes, God help us" |
| Tour Effect | $1 + \frac{\text{visitors}}{10}$ | "It always peaks when company shows up" |

$$\text{stank flow} = \text{heat} \times \text{wind} \times \text{crud} \times \text{trucks} \times \text{grease} \times \text{tour}$$

$$\text{lb of stank/day} = \text{sniffs} \times 8.34 \times \text{stank flow}$$

The result is labeled **MGD — Million Gallons of Dookie.**

## The levels

| lb/day | Level | |
| --- | --- | --- |
| < 25 | **You Eat Mexican?** | Barely a whiff. Could be the plant, could be whoever had the burrito. |
| < 100 | **Smells Like Money** | A normal Georgia summer day. Smells like job security. |
| < 300 | **Headworks Hug** | It's in your hoodie now. It's not coming out. |
| < 750 | **Gas Station Bathroom** | Office staff are shutting doors and giving you looks. |
| < 2000 | **Satan's Crock-Pot** | The neighbors are calling. The mayor's office is next. |
| ≥ 2000 | **Holy Shit, Burn Your Clothes** | Strip in the garage. Your dog won't make eye contact. |

"Smells Like Money" is a real piece of operator vernacular, which is why it sits at the normal-day level.

## Nose-blind mode

$$t_{\text{nose-blind}} = \frac{120}{\text{sniffs} \times (1 + \frac{\text{years}}{5}) \times (1 + \frac{\text{coffee}}{4})}$$

Experience and caffeine both accelerate going nose-blind. There is a second output — "spouse detection time," $\text{sniffs} \times (1 + \frac{\text{years}}{10})$ hours — on the premise that the people at home notice long after you have stopped.

The underlying observation is real and is the one genuinely useful thing on this page: **you stop smelling it, and the gas is still there.** That is olfactory fatigue, and with H₂S it is a well-documented hazard rather than a figure of speech.

## Break room mode

$$\text{clearance (ft)} = \text{sniffs} \times \text{hours} \times \text{exposure factor} \times 1.5$$

Exposure factors: office 0.5, normal rounds 1, lab 1.25, headworks 2, septage receiving 3, down in the wet well 5. That ordering is at least directionally honest about where the job gets unpleasant.

| Clearance | Verdict |
| --- | --- |
| < 10 ft | Sit wherever, you're good |
| < 50 ft | End of the table, by the window |
| < 150 ft | Eat in your truck |
| < 400 ft | Parking lot, downwind |
| ≥ 400 ft | Go home. Eat there. Alone. |

Plus a shower count: $\max(1, \lceil \text{clearance} / 100 \rceil)$.

## Worked example

Page defaults: 3 sniffs, 70°F, wind across the plant, 3 days since the last wash-down, no septage trucks, no grease trap, no visitors, 2 years of experience, 1 coffee, 8 hour shift, normal rounds.

| Step | Arithmetic | Result |
| --- | --- | --- |
| Heat | 1 + (70 − 60) ÷ 40 | 1.25 |
| Wind | across the plant | 1.00 |
| Crud | 1 + 3 ÷ 7 | 1.43 |
| Stank flow | 1.25 × 1 × 1.4286 × 1 × 1 × 1 | **1.79 MGD** |
| **Stank level** | 3 × 8.34 × 1.7857 | **44.7 lb/day** → Level 2, *Smells Like Money* |
| Veteran factor | 1 + 2 ÷ 5 | 1.40 |
| Coffee factor | 1 + 1 ÷ 4 | 1.25 |
| **Nose-blind** | 120 ÷ (3 × 1.4 × 1.25) | **22.9 minutes** |
| Spouse detection | 3 × (1 + 2 ÷ 10) | 3.6 hours |
| **Clearance** | 3 × 8 × 1 × 1.5 | **36 ft** → *End of the table, by the window* |
| Showers | ⌈36 ÷ 100⌉, min 1 | 1 |

Verified by running `calculateStank()` against these inputs in all three modes.

## Validation

It validates like the real calculators, which is part of the bit. Integer-only fields (sniffs, days, trucks, visitors) are enforced, hours are capped at 24 — *"There's only 24 hours in a day, even on a double"* — and a blank field gives *"Fill in every box. The stank doesn't calculate itself."*

## Assumptions and limits

All of them. There is no basis for any constant on this page. The sniff is not a unit, 8.34 is borrowed from a real formula for comedic effect, and the level thresholds were chosen because they were funny.

If you want a number that means something, measure H₂S in ppm with a calibrated instrument, and treat **10 ppm as the OSHA 8-hour limit and 100 ppm as immediately dangerous to life and health.** Those are real.

## Source walkthrough

- Lines 1–5 — `LB_PER_SNIFF` and its citation to a journal that does not exist.
- Lines 7–37 — modes and the wind, grease, and exposure factor tables.
- Lines 39–58 — `stankLevels` and `levelFor()`, which finds the first level the value falls under.
- Lines 60–67 — `lunchSpots`, same pattern.
- Lines 69–110 — input and result types.
- Lines 112–140 — validation, including integer checks and the 24-hour cap.
- Lines 141–187 — the factor stack and the three modes' outputs.
- Lines 189–253 — `stankSteps()`, which shows the work in exactly the format the real calculators use.
