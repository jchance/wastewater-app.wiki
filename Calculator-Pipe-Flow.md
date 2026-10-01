# Pipe Flow

**Site page:** [/calculators/pipe-flow/](https://wastewater.jasonchance.com/calculators/pipe-flow/)
**Source:** `src/lib/pipeFlow.ts` (238 lines) · `src/components/calculators/PipeFlowCalculator.astro`
Written against app commit `7106fd0`.

## Purpose

Three different pipe questions that happen to share a diameter input.

| Mode | Equation | Use |
| --- | --- | --- |
| **Velocity** | $Q = VA$ | Full pipe — is it scouring? |
| **Gravity sewer** | Manning, partly full | How full is this line, and how much more will it take? |
| **Force main** | Hazen-Williams | Head loss, and what the pump has to overcome |

> [!NOTE]
> This is the one module that uses real `Math.PI` rather than the 0.785 shortcut the other calculators use. Hydraulic results are sensitive enough to exponents that the extra digits are worth keeping.

## Velocity mode

$$A = \frac{\pi D^2}{4} \quad (D \text{ in feet})
\qquad
V = \frac{Q}{A}$$

Flow is converted to cfs first — gpm ÷ 448.83, or MGD × 1,000,000 ÷ 1440 ÷ 448.83.

It also reports the **scour flow**: the flow required to reach 2 ft/s, the conventional minimum self-cleansing velocity for sanitary sewers.

$$Q_{scour} = 2 \times A$$

Below roughly 2 ft/s, grit and solids drop out and stay there, which is how a line that has worked for twenty years starts producing odor complaints and eventually blocks. Comparing actual flow against scour flow is the practical reason this mode exists.

## Gravity sewer mode (Manning, partly full)

Sewers almost never run full, and a partly-full circular pipe has genuinely awkward geometry. The calculator works it through explicitly.

**1. Depth ratio** (capped at 1):

$$\frac{d}{D}$$

**2. The wetted angle**, in radians:

$$\theta = 2 \arccos\left(1 - \frac{2d}{D}\right)$$

**3. Wetted area and perimeter**, from that angle:

$$A_w = \frac{D^2}{8}(\theta - \sin\theta)
\qquad
P_w = \frac{D\theta}{2}$$

**4. Hydraulic radius:**

$$R = \frac{A_w}{P_w}$$

**5. Manning's equation**, US customary form:

$$V = \frac{1.486}{n} R^{2/3} S^{1/2}$$

$$Q = V \times A_w$$

Slope is entered as a percent and divided by 100 — 0.4% becomes 0.004.

The mode also computes **full-pipe capacity** using $R = D/4$, and reports actual flow as a percentage of it. That percentage is what you want when asking whether a line can take a new subdivision.

Roughness presets:

| Material | n |
| --- | --- |
| PVC / HDPE | 0.011 |
| Concrete | 0.013 |
| Vitrified clay | 0.013 |
| Design standard (any) | 0.013 |
| Old brick | 0.015 |

The source comment is worth quoting: *"Typical design values. Many utilities use n = 0.013 for every material."* That is not laziness — pipes age, and designing on new-pipe smoothness leaves no margin.

A depth greater than the diameter is rejected, since the pipe would be surcharged rather than partly full and Manning no longer applies:

> *Depth of flow can't be more than the pipe diameter.*

## Force main mode (Hazen-Williams)

$$h_f = 0.002083 \times L \times \left(\frac{100}{C}\right)^{1.85} \times \frac{Q^{1.85}}{D^{4.8655}}$$

With $L$ in feet, $Q$ in **gpm**, and $D$ in **inches** — this is the US customary form that takes diameter in inches, so do not convert to feet first.

Also shown in psi ($h_f \div 2.31$) and as head loss per 1,000 ft, which is the form most useful for comparing against a pump curve.

| Material | C |
| --- | --- |
| PVC / HDPE | 140 |
| Ductile iron, cement lined | 120 |
| Old or tuberculated iron | 100 |

The 1.85 exponent on flow is the thing to internalize: **head loss rises much faster than flow.** Doubling the flow nearly quadruples the loss. It is why running two pumps rarely gets you twice the flow through one force main.

## Worked example

Page defaults: 6 in pipe, 350 gpm, depth of flow 2 in, slope 0.4%, n = 0.013, 2,400 ft of force main, C = 120.

**Velocity mode**

| Step | Arithmetic | Result |
| --- | --- | --- |
| Diameter | 6 ÷ 12 | 0.5 ft |
| Area | π × 0.5² ÷ 4 | **0.19635 ft²** |
| Flow | 350 ÷ 448.83 | 0.77981 cfs |
| **Velocity** | 0.77981 ÷ 0.19635 | **3.97 ft/s** |
| Scour flow | 2 × 0.19635 × 448.83 | **176.3 gpm** |

Comfortably scouring — actual flow is twice what is needed.

**Gravity sewer mode**

| Step | Arithmetic | Result |
| --- | --- | --- |
| Depth ratio | 2 ÷ 6 | 0.3333 |
| Wetted angle | 2·arccos(1 − 0.6667) | 2.4619 rad |
| Wetted area | (0.5² ÷ 8)(2.4619 − sin 2.4619) | 0.057293 ft² |
| Wetted perimeter | 0.5 × 2.4619 ÷ 2 | 0.61548 ft |
| Hydraulic radius | 0.057293 ÷ 0.61548 | 0.093087 ft |
| **Velocity** | (1.486 ÷ 0.013) × 0.093087^⅔ × √0.004 | **1.49 ft/s** |
| **Flow** | 1.485 × 0.057293 | 0.085075 cfs = **38.2 gpm** |
| Full capacity | — | 159.3 gpm |
| **Percent of capacity** | 38.18 ÷ 159.28 | **24.0%** |

Note the velocity here is **1.49 ft/s — below the 2 ft/s scour threshold.** A 6 in sewer one-third full on a 0.4% grade does not clean itself. That is a realistic and common situation, not a contrived default.

**Force main mode**

| Step | Arithmetic | Result |
| --- | --- | --- |
| **Head loss** | 0.002083 × 2400 × (100/120)^1.85 × 350^1.85 ÷ 6^4.8655 | **29.71 ft** |
| In psi | 29.706 ÷ 2.31 | **12.86 psi** |
| Per 1,000 ft | — | **12.38 ft/1000 ft** |

Verified by running `calculatePipe()` against these inputs in all three modes.

## Assumptions and limits

- **Steady, uniform flow.** Manning assumes the water surface runs parallel to the pipe invert. Near a drop, a bend, a junction, or a surcharge, it does not.
- **Straight pipe, no fittings.** Hazen-Williams here covers friction in the pipe only. Valves, bends, check valves, and entrance and exit losses are not included — on a short force main with many fittings those can rival the pipe friction.
- **No static lift.** Head loss is not total dynamic head. Add your elevation difference; see [Pumping and Wet Well](Calculator-Pumping-and-Wet-Well).
- **Hazen-Williams is for water-like fluids** at ordinary temperatures, turbulent flow. It is standard practice for force mains and inappropriate for sludge.
- **C and n values are typical, not measured.** Both change as a pipe ages, and the n presets in particular are design values. Real roughness is a measurement, not a lookup.
- **Clean pipe, full bore.** No grease banding, no partial blockage, no air binding — all of which are real and none of which appear in the math.
- **2 ft/s scour is a convention**, widely used for sanitary sewer design. Some jurisdictions specify different minimums, and what actually scours depends on the grit.

## Source walkthrough

- Lines 1–16 — constants and the cfs conversion table.
- Lines 18–37 — mode list and the Manning and Hazen presets.
- Lines 39–74 — `PipeInput` and `PipeResult`, grouped by mode.
- Lines 76–85 — `pipeModeFields` and the `manningVelocity()` helper.
- Lines 87–95 — validation, including the depth-greater-than-diameter check.
- Lines 97–116 — the geometry, Manning, and Hazen computations. Note `Math.PI` at line 98 and the Hazen constant at line 115.
- Lines 118–140 — the result object.
- Remainder — `pipeSteps()`, which shows the wetted-geometry intermediates rather than hiding them, since that is where most hand-calculation errors occur.
