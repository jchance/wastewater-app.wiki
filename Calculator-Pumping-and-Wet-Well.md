# Pumping and Wet Well

**Site page:** [/calculators/pumping/](https://wastewater.jasonchance.com/calculators/pumping/)
**Source:** `src/lib/pumping.ts` (411 lines) · `src/components/calculators/PumpingCalculator.astro`
Written against app commit `7106fd0`.

## Purpose

Lift station work, in three modes.

| Mode | Question |
| --- | --- |
| **Pump rate** | What is this pump actually doing, by drawdown test? |
| **Cycle time** | How often is it starting, and is that too often? |
| **Horsepower** | What does it cost to run, and how efficient is it? |

Pump rate is the useful one for routine work: it measures the pump you have *today*, against the nameplate from the day it was installed. A pump that has lost 30% of its capacity to wear or a partly-blocked impeller shows up here and nowhere else.

## Wet well volume

$$A_{circular} = 0.785 \times D^2
\qquad
A_{rectangular} = L \times W$$

$$V\ (\text{gal}) = A \times \text{drawdown} \times 7.48$$

Drawdown can be entered two ways. Directly, as feet, or as **pump-on and pump-off float elevations**, in which case:

$$\text{drawdown} = \text{pump-on elevation} - \text{pump-off elevation}$$

> [!NOTE]
> Float elevations are the one place the site allows negative numbers. They are read against a site datum, so a wet well below grade legitimately reads −2.5 and −3.25 ft. The sign check is skipped for these two fields specifically; the difference between them still has to be positive.

If the floats are entered backwards:

> *The pump-on level has to be above the pump-off level.*

## Pump rate mode

Time how long the pump runs to draw the well down, enter the stopwatch reading as **minutes and seconds separately** — because that is how a stopwatch reads, and converting in your head is where errors creep in.

$$Q_{gross} = \frac{\text{volume (gal)}}{\text{pump-down time (min)}}$$

**The influent correction matters more than it looks.** While the pump is drawing down, sewage is still arriving. The gross rate is the *net* drop in the well, so the pump is actually moving that plus whatever came in:

$$Q_{net} = Q_{gross} + Q_{influent}$$

With the page defaults this is the difference between 62.6 gpm and 111.6 gpm — the pump looks like it has lost nearly half its capacity if you skip the correction. Measure influent by timing the well *filling* with the pump off, immediately before or after.

$$\text{gal/day} = Q_{net} \times 1440$$

## Cycle time mode

$$t_{fill} = \frac{\text{volume}}{Q_{in}}
\qquad
t_{pump} = \frac{\text{volume}}{Q_{pump} - Q_{in}}$$

$$t_{cycle} = t_{fill} + t_{pump}
\qquad
\text{starts/hr} = \frac{60}{t_{cycle}}$$

The subtraction in $t_{pump}$ is the important part: the pump is emptying the well *while it is still filling*, so the effective drain rate is the difference. If the pump cannot beat the inflow:

> *The pump has to move more than the incoming flow or the well never draws down.*

### Starts per hour

Compared against motor size:

| Motor | Typical max starts/hr |
| --- | --- |
| Up to 5 hp | 15 |
| 7.5 – 30 hp | 10 |
| 40 – 100 hp | 6 |
| Over 100 hp | 4 |

> [!IMPORTANT]
> The source comment: *"These are common manufacturer guidelines, not a substitute for the curve that came with your pump."* The note the calculator prints says the same thing in the UI. Larger motors tolerate fewer starts because each start draws locked-rotor current and heats the windings; the real limit is your manufacturer's.
>
> If motor horsepower is left blank, the calculator **declines to judge** and says so, rather than silently picking a band.

A cycle under 5 minutes is flagged as short. Short cycling is the most common wet well problem, and the usual fixes are widening the float spread or, if the station is badly oversized for current flow, a smaller pump or VFD.

## Horsepower mode

Three horsepowers, each larger than the last:

$$\text{whp} = \frac{Q \times H}{3960}
\qquad
\text{bhp} = \frac{\text{whp}}{\eta_{pump}}
\qquad
\text{mhp} = \frac{\text{bhp}}{\eta_{motor}}$$

Water horsepower is the useful work done on the water. Brake horsepower is what the shaft must deliver, accounting for pump losses. Motor horsepower is what the motor draws, accounting for its own losses — that is the one you pay for.

**The 3,960 constant** is 33,000 ft·lb/min per horsepower ÷ 8.34 lb/gal, which is documented in the source rather than left as a magic number.

$$\text{wire-to-water \%} = \eta_{pump} \times \eta_{motor} \times 100$$

$$\text{kW} = \text{mhp} \times 0.746
\qquad
\text{kWh/day} = \text{kW} \times \text{hours run}$$

$$\text{\$/day} = \text{kWh/day} \times \text{\$/kWh}
\qquad
\text{\$/MG} = \frac{\text{\$/day}}{\text{MG pumped per day}}$$

Head is also shown in psi ($H \div 2.31$), since gauges read psi and pump curves read feet.

**Cost per million gallons is the number that wins budget arguments.** Dollars per day depends on how much you pumped; dollars per MG is comparable between stations, between months, and before and after a rebuild.

Efficiency over 100% is rejected. Hours per day defaults to 24 if left blank.

## Worked example

Page defaults: 6 ft circular wet well, floats at −2.5 and −3.25 ft, pump-down 2 min 32 s, influent 49 gpm; cycle inflow 49 gpm with a 111.5 gpm pump; 7.5 hp motor, 104 gpm at 34.42 ft, pump 65%, motor 88%, $0.12/kWh, 11.3 hr/day.

**Pump rate**

| Step | Arithmetic | Result |
| --- | --- | --- |
| Area | 0.785 × 6² | 28.26 ft² |
| Drawdown | −2.5 − (−3.25) | 0.75 ft |
| Volume | 28.26 × 0.75 × 7.48 | **158.54 gal** |
| Time | 2 + 32/60 | 2.5333 min |
| Gross rate | 158.54 ÷ 2.5333 | **62.6 gpm** |
| **Net rate** | 62.58 + 49 | **111.6 gpm** |
| Per day | 111.58 × 1440 | 160,677 gpd = **0.161 MGD** |

**Cycle time**

| Step | Arithmetic | Result |
| --- | --- | --- |
| Fill time | 158.54 ÷ 49 | 3.236 min |
| Drain rate | 111.5 − 49 | 62.5 gpm |
| Pump time | 158.54 ÷ 62.5 | 2.537 min |
| **Cycle** | 3.236 + 2.537 | **5.77 min** |
| **Starts/hr** | 60 ÷ 5.772 | **10.4** |

At 7.5 hp the typical ceiling is 10 starts/hr, so 10.4 reads as *above typical* — right at the line, which is a realistic place for a lift station to sit and a good illustration of why the calculator tells you to check the pump curve rather than treating its own table as the answer.

**Horsepower**

| Step | Arithmetic | Result |
| --- | --- | --- |
| Water hp | 104 × 34.42 ÷ 3960 | **0.904 whp** |
| Brake hp | 0.904 ÷ 0.65 | **1.391 bhp** |
| Motor hp | 1.391 ÷ 0.88 | **1.580 mhp** |
| **Wire-to-water** | 0.65 × 0.88 | **57.2%** |
| Head in psi | 34.42 ÷ 2.31 | 14.90 psi |
| Power | 1.580 × 0.746 | 1.179 kW |
| Energy | 1.179 × 11.3 | 13.32 kWh/day |
| **Cost** | 13.322 × 0.12 | **$1.60/day** |
| **Cost per MG** | — | **$22.67/MG** |

Verified by running `calculatePumping()` against these inputs in all three modes.

Wire-to-water of 57.2% is flagged as reasonable (the calculator treats below 45% as low and above 80% as suspiciously high). It also means **43% of the power bill for this station is heat**, which is typical and is why pump efficiency is worth chasing on large stations.

## Assumptions and limits

- **Starts-per-hour limits are generic manufacturer guidance.** Your pump curve governs.
- **Efficiencies are usually assumed, not measured.** The 65% pump and 88% motor in the defaults are plausible values for a small station, nothing more. Pump efficiency in particular varies along the curve, falls with wear, and is rarely known at the actual operating point without testing. **The dollar figures are only as good as these two guesses.**
- **Constant head.** Real head varies through the cycle as the well level changes, and rises over time as the force main ages.
- **Straight-walled wet well.** Volume is area × depth. Benched or sloped-bottom wells hold less than this near the bottom, and the error lands directly on the pump rate.
- **One pump.** Duplex stations alternating or running together need the inflow and capacity figures worked out for the actual operating combination.
- **No VFD modeling.** Affinity laws are not applied; a variable-speed station behaves differently from this at every speed but full.
- **Flat energy rate.** No time-of-use pricing and no demand charges, which on larger stations can exceed the energy charge.
- **The drawdown test assumes steady influent** over the test. Right after a big slug arrives, it is not.

## Source walkthrough

- Lines 1–19 — constants, with `HP_CONSTANT` documented as 33,000 ÷ 8.34, and the mode list.
- Lines 21–85 — `PumpingInput` and `PumpingResult`.
- Lines 86–118 — `activeFields()`, plus the `optional()` and `signed()` predicates. `signed()` is what exempts the float elevations from the negative check.
- Lines 119–137 — validation and the float ordering check.
- Lines 136–160 — wet well volume, gross and net pump rate.
- Lines 150–158 — cycle time and the drain-rate check.
- Lines 160–175 — horsepower, power, and cost.
- Lines 176–211 — the result object.
- Lines 213–233 — `maxStartsByHp` and `maxStartsFor()`.
- Lines 235–280 — `rangeNote()` for starts per hour, cycle time, and wire-to-water, including the deliberate refusal to judge starts with no horsepower entered.
- Remainder — `pumpingSteps()`.
