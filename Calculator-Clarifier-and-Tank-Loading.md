# Clarifier and Tank Loading

**Site page:** [/calculators/clarifier/](https://wastewater.jasonchance.com/calculators/clarifier/)
**Source:** `src/lib/clarifier.ts` (331 lines) · `src/components/calculators/ClarifierCalculator.astro`
Written against app commit `7106fd0`.

## Purpose

Four loading numbers for a clarifier, plus detention time for any tank you have.

| Mode | Metric |
| --- | --- |
| **All checks** | Every applicable number at once |
| **Detention** | Detention time — any tank, not just clarifiers |
| **Surface** | Surface overflow rate (SOR) |
| **Weir** | Weir overflow rate (WOR) |
| **Solids** | Solids loading rate (SLR) — secondary only |

This is the calculator that most often tells you *why* a clarifier is misbehaving: solids in the effluent could be hydraulic overloading (SOR), short-circuiting at the weir (WOR), or too much solids mass (SLR), and these distinguish them.

## Geometry first

$$A_{circular} = 0.785 \times D^2
\qquad
A_{rectangular} = L \times W$$

$$V\ (\text{ft}^3) = A \times \text{depth}
\qquad
V\ (\text{gal}) = V_{ft^3} \times 7.48$$

**Every rate is per unit in service**, not plant total. Flow is divided by the number of units first, which is the step most commonly missed when an operator takes one clarifier out of service and wonders why the other one is struggling. Units in service must be a whole number — you cannot have 2.5 clarifiers:

> *Units in service should be a whole number.*

## Detention time

$$\text{DT (hours)} = \frac{\text{tank volume (gal)}}{\text{flow per unit (gal/day)} \div 24}$$

Also shown in minutes and days, because a chlorine contact tank is naturally discussed in minutes and a digester in days.

Detention applies to any tank, so this mode offers a **tank type** selector — primary, secondary, aeration, chlorine contact, digester, or other — which changes only the typical range it is compared against.

## Surface overflow rate

$$\text{SOR} = \frac{\text{flow per unit (gpd)}}{\text{surface area (ft}^2)}$$

Gallons per day per square foot. Physically it is an upward velocity: how fast water rises toward the weir. A particle settling slower than that rise rate leaves with the effluent, which is why SOR and solids carryover are so closely linked.

**RAS is deliberately excluded from SOR.** Return flow enters and leaves at the bottom; it does not contribute to the upward hydraulic load across the surface.

## Weir overflow rate

$$\text{WOR} = \frac{\text{flow per unit (gpd)}}{\text{weir length (ft)}}$$

Weir length is optional for circular tanks. Left blank, it assumes **one peripheral weir at $3.14 \times D$**, and the page states when it has done so. Enter the real length if you have an inboard launder, a double-sided weir, or anything other than a single rim.

> [!NOTE]
> The 3.14 here is literal in the source, not `Math.PI`. For a 60 ft tank it understates the circumference by about 0.1 ft — immaterial against the uncertainty in everything else, but documented rather than hidden.

A high WOR pulls solids up the end wall in a local updraft even when the tank-wide SOR looks fine. That is exactly the failure mode this metric exists to catch.

## Solids loading rate

$$\text{lb solids/day} = (Q_{per\ unit} + Q_{RAS\ per\ unit}) \times \text{MLSS} \times 8.34$$

$$\text{SLR} = \frac{\text{lb solids/day}}{\text{surface area (ft}^2)}$$

**RAS *is* included here**, and that is the key difference from SOR. Mass-wise, returned solids are very much part of what the clarifier has to handle, even though hydraulically they bypass the surface. Getting this backwards — including RAS in SOR or excluding it from SLR — is one of the more common exam mistakes.

SLR applies only to secondary clarifiers. The mode selector enforces that, and in "All checks" the SLR block appears only when the tank is set to secondary.

## Typical ranges

The calculator compares results against a table and prints a note like *"Within typical. At average flow: 400–800 gpd/ft²."*

| Tank | Basis | DT | SOR | WOR | SLR |
| --- | --- | --- | --- | --- | --- |
| Primary | average | 1.5–2.5 hr | 800–1200 | ≤10,000 | — |
| Primary | peak | — | ≤3000 | ≤30,000 | — |
| Secondary | average | 2–4 hr | 400–800 | ≤10,000 | 20–30 |
| Secondary | peak | — | ≤1200 | ≤30,000 | ≤50 |
| Aeration | average | 4–8 hr (extended aeration ~18–36) | — | — | — |
| Chlorine contact | average | ≥30 min | — | — | — |
| Chlorine contact | peak | ≥15 min | — | — | — |
| Digester | average | 15–30 days | — | — | — |

SOR and SLR in gpd/ft² and lb/day/ft²; WOR in gpd/ft.

> [!IMPORTANT]
> The source comment on this table reads: *"Broad textbook ranges for catching typos, not design criteria."* Treat them that way. "Above typical" means check your inputs, then check your process — it is not a compliance finding, and "within typical" is not a clean bill of health. Your design engineer's criteria and your permit are the authorities.

The **average vs. peak** toggle matters: a clarifier at 1,100 gpd/ft² is alarming at average flow and unremarkable at peak hour.

One subtlety in how flags are raised: for rates, only a *high* value is flagged as a concern. For **detention time, both ends are flagged**, because too long means septicity and solids going anaerobic, which is as real a problem as too short.

## Worked example

Page defaults: two 60 ft circular clarifiers, 12 ft deep, 3.2 MGD, RAS 1.6 MGD, MLSS 3000 mg/L, secondary, average basis, weir length blank.

| Step | Arithmetic | Result |
| --- | --- | --- |
| Flow per unit | 3.2 ÷ 2 | **1.6 MGD** = 1,600,000 gpd |
| Surface area | 0.785 × 60² | **2,826 ft²** |
| Volume | 2,826 × 12 | 33,912 ft³ = **253,661.76 gal** |
| Hourly flow | 1,600,000 ÷ 24 | 66,666.7 gal/hr |
| **Detention time** | 253,661.76 ÷ 66,666.7 | **3.81 hours** — within typical (2–4) |
| **SOR** | 1,600,000 ÷ 2,826 | **566.2 gpd/ft²** — within typical (400–800) |
| Weir length | 3.14 × 60 | **188.4 ft** (assumed peripheral) |
| **WOR** | 1,600,000 ÷ 188.4 | **8,492.6 gpd/ft** — within typical (≤10,000) |
| RAS per unit | 1.6 ÷ 2 | 0.8 MGD |
| Solids load | (1.6 + 0.8) × 3000 × 8.34 | **60,048 lb/day** |
| **SLR** | 60,048 ÷ 2,826 | **21.25 lb/day/ft²** — within typical (20–30) |

Verified by running `calculateClarifier()` against these inputs in all five modes.

A well-behaved clarifier, all four metrics comfortably inside their bands — which is the point of a default: it should look like a plant that is working, so that changing a number shows you what trouble looks like.

## Assumptions and limits

- **Ranges are typo-catchers.** Stated above; it is the most important limit on this page.
- **Peripheral weir assumed** for circular tanks with no weir length entered. The page tells you when it assumed.
- **3.14, not π,** for weir circumference; 0.785, not π/4, for area.
- **All units identical.** Multiple clarifiers are assumed the same size and equally loaded. Real splitter boxes are rarely perfect, and an uneven split means one tank is worse than this says.
- **No temperature or density currents.** Cold weather and thermal stratification both drive carryover and appear nowhere in these formulas.
- **No sludge blanket depth.** SLR says how much mass arrives per square foot, not how deep the blanket is or whether it is rising.
- **Nominal detention time.** Real tanks short-circuit; actual contact time is typically well under the calculated value. For disinfection compliance, the baffling factor matters and is not modeled here.
- **RAS in SLR, not in SOR** — intentional, and worth re-reading if a number surprises you.

## Source walkthrough

- Lines 1–27 — imports, its own local `GAL_PER_CUFT = 7.48`, modes and tank types.
- Lines 29–67 — `ClarifierInput` and `ClarifierResult`.
- Lines 70–81 — `effectiveTank()` and `showsSlr()`, which encode that SLR is secondary-only and detention can be any tank.
- Lines 83–105 — `activeFields()` and validation, including the whole-number units check.
- Lines 106–145 — the geometry, rates, and result object.
- Lines 147–207 — the `Range` types and the `typicalRanges` table.
- Lines 209–231 — `rangeNote()`, including the detention-time-both-ends `concern` rule.
- Lines 233–331 — `clarifierSteps()`.
