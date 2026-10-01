# Loading and Removal

**Site page:** [/calculators/loading/](https://wastewater.jasonchance.com/calculators/loading/)
**Source:** `src/lib/loading.ts` (280 lines) · `src/components/calculators/LoadingCalculator.astro`
Written against app commit `7106fd0`.

## Purpose

Four related questions about load through the plant, sharing one calculator because they share one formula.

| Mode | Question |
| --- | --- |
| **Removal** | How much is each stage taking out, in percent and pounds? |
| **Pounds** | How many pounds a day is this concentration at this flow? |
| **Organic load** | How hard am I pushing the filter, RBC or pond? |
| **Pop. equivalent** | How many people's worth of BOD is this? |

All four rest on the pounds formula. The modes differ in what they divide it by.

## The one formula

$$\text{lb/day} = \text{concentration (mg/L)} \times \text{flow (MGD)} \times 8.34$$

In the source this is a four-line helper called `lbs()`, used by every mode. Concentration can be BOD, TSS, NH₃-N, Total P, or COD — the parameter selector only changes the label, never the arithmetic, since mg/L is mg/L.

## Removal mode

Enter up to four sample points — influent, primary effluent, secondary effluent, final effluent. **Primary and secondary are optional**; leave them blank and the stage is skipped entirely rather than treated as zero. That matters for plants without primaries.

For each consecutive pair of points that were actually entered:

$$\%\ \text{removal} = \frac{C_{in} - C_{out}}{C_{in}} \times 100
\qquad
\text{lb removed} = (C_{in} - C_{out}) \times \text{MGD} \times 8.34$$

Overall removal is computed influent-to-final directly, not by combining the stages — percentages across stages do not add.

The flow for the pounds column is a **separate input** from the main flow field. You can see percentages with no flow entered at all; leave it blank and you get percent removal only.

### The ordering check

If any sample is higher than the one before it, the calculation stops with a message naming both points:

> *Secondary effluent is higher than primary effluent. Check the order of the samples; a stage that adds load shows as negative removal.*

Rather than quietly printing a negative percentage. Usually it means two numbers got swapped, or a sample was mislabeled. Occasionally it means something real — a digester recycle hitting the headworks, say — and the message says so rather than pretending the input is impossible.

## Pounds mode

The formula on its own: concentration and flow, in and out. Flow accepts MGD, gpm, or gal/day.

## Organic loading mode

How hard a fixed-film or pond process is being pushed. First BOD pounds, then divide by the media:

| Media | Size | Divisor | Rate units |
| --- | --- | --- | --- |
| Trickling filter | $0.785 \times D^2 \times \text{depth}$ (ft³) | volume ÷ 1,000 | lb BOD/day per 1,000 ft³ |
| RBC | surface area (ft²), entered | area ÷ 1,000 | lb SBOD/day per 1,000 ft² |
| Pond / lagoon | acres, entered | acres | lb BOD/day per acre |

$$\text{organic loading rate} = \frac{\text{lb BOD/day}}{\text{media divisor}}$$

The media selector changes which inputs are even rendered — pick a pond and the filter diameter and depth disappear and are not validated.

> [!NOTE]
> The 0.785 is $\pi/4$ rounded, the traditional operator shortcut for the area of a circle from its diameter. It is used in the loading, clarifier and pumping modules; the pipe flow module uses `Math.PI / 4` instead. See [Units and Rounding Conventions](Units-and-Rounding-Conventions).

## Population equivalent mode

$$\text{population equivalent} = \frac{\text{lb BOD/day}}{\text{lb BOD per person per day}}$$

The default per-capita figure is **0.17 lb BOD per person per day**, the conventional domestic-strength value, and it is an editable input precisely because it is the assumption doing all the work.

PE answers "how many residents' worth of BOD is this," which is how you size a surcharge for an industrial contributor or explain a load to a council. It is **not a population count** — a plant serving 10,000 people with a cannery on the line can easily show a PE of 25,000.

## Worked example

The values the page loads with: 3.2 MGD, BOD 220 influent → 150 primary effluent → 12 final effluent, **secondary effluent left blank**, trickling filter 100 ft × 6 ft, filter feed BOD 150, 0.17 lb/person.

| Step | Arithmetic | Result |
| --- | --- | --- |
| Influent load | 220 × 3.2 × 8.34 | **5,871.36 lb/day** |
| Influent → primary | (220 − 150) ÷ 220 | **31.8%**, 1,868.16 lb |
| Primary → final | (150 − 12) ÷ 150 | **92.0%**, 3,682.94 lb |
| Overall | (220 − 12) ÷ 220 | **94.5%**, 5,551.10 lb |
| BOD to the filter | 150 × 3.2 × 8.34 | **4,003.2 lb/day** |
| Filter volume | 0.785 × 100² × 6 | **47,100 ft³** |
| Organic rate | 4,003.2 ÷ 47.1 | **85.0 lb/day per 1,000 ft³** |
| Population equivalent | 4,003.2 ÷ 0.17 | **23,548 people** |

Verified by running `calculateLoading()` against these inputs in all four modes.

Two things to notice. The secondary effluent box is blank by default, so there are **two** stages, not three — the primary-to-final stage spans whatever is between them. And 31.8% + 92.0% does not equal 94.5%: stage percentages are each taken against *that stage's* influent, so they cannot be added. Worth remembering before anyone puts them in a monthly report.

## Assumptions and limits

- **Composite samples, steady state.** Grab samples at different points on the same afternoon are not the same water; the stage percentages assume the samples represent the same load moving through.
- **No hydraulic residence offset.** Real plants have hours of lag between influent and final effluent; this treats them as simultaneous.
- **The 0.17 lb/person is domestic strength and conventional.** Published values range roughly 0.15–0.22 lb/day. It is an input for a reason.
- **Organic loading rate is not a pass/fail.** The calculator prints no typical range here; what is reasonable depends heavily on filter media type, recirculation ratio, temperature, and what you are trying to achieve (roughing vs. nitrification).
- **RBC loading should be soluble BOD.** The input is labeled SBOD; feeding it total BOD will understate how hard the shafts are working.
- **Recycle flows are not accounted for.** Only the flow you type in.

## Source walkthrough

- Lines 1–22 — imports, mode and media tables.
- Lines 24–67 — `LoadingInput`, `Stage`, `LoadingResult`.
- Lines 69–90 — `modeFields`, `optionalFields`, and `activeFields()`, which filters out media inputs the chosen media does not use.
- Line 92 — `lbs()`, the shared pounds helper.
- Lines 94–105 — validation, with `finalEff` and `conc` exempted from the greater-than-zero rule because a non-detect of zero is a legitimate result.
- Lines 107–128 — sample points filtered to those entered, then the ordering check.
- Lines 129–142 — stage construction.
- Lines 144–156 — media sizing and divisor.
- Lines 157–173 — the result object.
- Remainder — `loadingSteps()`, which returns `null` for stages that were not entered so they are filtered out rather than rendered blank.
