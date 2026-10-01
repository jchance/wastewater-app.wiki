# Process Control

**Site page:** [/calculators/process-control/](https://wastewater.jasonchance.com/calculators/process-control/)
**Source:** `src/lib/processControl.ts` (262 lines) · `src/components/calculators/ProcessCalculator.astro`
Written against app commit `7106fd0`.

## Purpose

The four numbers an activated sludge operator steers by.

| Mode | Answers |
| --- | --- |
| **F/M** | Food to microorganism ratio — how much food per pound of bug |
| **MCRT** | Mean cell residence time, also called sludge age |
| **SVI** | Sludge volume index — how well it settles |
| **WAS target** | How much to waste today to hit a target MCRT |

WAS target is the one that turns the other three into an action.

> [!NOTE]
> This module also defines the shared `Step` type that the other five calculators import for their shown-work output. Historical accident — it was the first module to need it — rather than a statement about where the type belongs.

## The pounds idea, applied to solids

Every mode here is the pounds formula wearing a different hat:

$$\text{lb} = \text{mg/L} \times \text{MG} \times 8.34$$

With **MGD** it gives pounds per *day* (a rate — load in, solids out). With **MG** of tank volume it gives pounds *held* (an inventory). Keeping rate and inventory straight is most of the skill here, and the shown work on the page labels every line as one or the other.

## F/M ratio

$$\text{F/M} = \frac{\text{lb BOD/day applied}}{\text{lb MLVSS under aeration}}
= \frac{\text{BOD} \times Q \times 8.34}{\text{MLVSS} \times V_{aer} \times 8.34}$$

Food uses **BOD and plant flow**; microorganisms use **MLVSS and aeration volume**. MLVSS rather than MLSS, because the volatile fraction is the living part.

## MCRT (sludge age)

$$\text{MCRT (days)} = \frac{\text{lb solids in the system}}{\text{lb solids leaving per day}}$$

$$= \frac{(\text{MLSS} \times V_{aer} \times 8.34) + (\text{clarifier TSS} \times V_{clar} \times 8.34)}{(\text{WAS TSS} \times Q_{was} \times 8.34) + (\text{effluent TSS} \times Q \times 8.34)}$$

Inventory over the top, daily exit over the bottom, so the units come out as days — how long the average bug stays.

**The clarifier blanket and effluent TSS are optional.** Blank is coerced to zero before validation, because a plant that genuinely counts only aeration solids should not be blocked from an answer. Including the blanket makes MCRT longer; whether you count it is a plant convention, so **be consistent, and know which convention your historical data used** before comparing a number to last year's.

## SVI

$$\text{SVI} = \frac{\text{SSV}_{30} \text{ (mL/L)} \times 1000}{\text{MLSS (mg/L)}}$$

Settled volume after 30 minutes against the solids that settled, in mL/g. The 1000 is the mg-to-g conversion, not a fudge factor.

Rough reading: under about 80 is dense and may be over-aerated or old; 80–150 is commonly considered good settling; over 150 suggests bulking, often filamentous. **Those bands are conventional rules of thumb, and the right number for your plant is whatever has historically produced a clear effluent** — some plants run happily at 180.

SVI needs only two inputs, so the other boxes vanish in this mode.

## WAS target

Working MCRT backwards. You know the inventory and you choose how long you want to hold it:

$$\text{lb/day that must leave} = \frac{\text{lb inventory}}{\text{target MCRT}}$$

The effluent is already taking some out whether you like it or not, so what is left is what the WAS pump has to do:

$$\text{lb/day to waste} = \text{lb/day that must leave} - \text{lb/day in the effluent}$$

$$Q_{was}\ \text{(MGD)} = \frac{\text{lb/day to waste}}{\text{WAS TSS} \times 8.34}$$

Then converted to gal/day and gpm, because the pump is set in gpm.

If the target is unreachable, the calculation stops:

> *Effluent solids alone already remove more than the target allows. Check the effluent TSS, or the target MCRT is longer than this system can hold.*

Which is a real condition, not just a typo guard: a plant losing solids over the weir cannot hold a long sludge age no matter how the WAS pump is set.

## Worked example

Page defaults: 2.5 MGD, BOD 140, aeration 0.75 MG, MLSS 2800, MLVSS 2100, WAS 30,000 gpd at 8,000 mg/L, effluent TSS 12, SSV₃₀ 300 mL/L, target MCRT 9 days. Clarifier volume left blank.

| Step | Arithmetic | Result |
| --- | --- | --- |
| BOD applied | 140 × 2.5 × 8.34 | **2,919 lb/day** |
| MLVSS inventory | 2100 × 0.75 × 8.34 | **13,135.5 lb** |
| **F/M** | 2,919 ÷ 13,135.5 | **0.222** |
| MLSS inventory | 2800 × 0.75 × 8.34 | **17,514 lb** |
| WAS out | 8000 × 0.03 × 8.34 | **2,001.6 lb/day** |
| Effluent out | 12 × 2.5 × 8.34 | **250.2 lb/day** |
| Total out | 2,001.6 + 250.2 | **2,251.8 lb/day** |
| **MCRT** | 17,514 ÷ 2,251.8 | **7.78 days** |
| **SVI** | 300 × 1000 ÷ 2800 | **107.1 mL/g** |
| To hit 9 days | 17,514 ÷ 9 | **1,946 lb/day out** |
| Minus effluent | 1,946 − 250.2 | **1,695.8 lb/day to waste** |
| **WAS setting** | 1,695.8 ÷ (8000 × 8.34) | 0.025417 MGD = 25,417 gpd = **17.6 gpm** |

Verified by running `calculateProcess()` against these inputs in all four modes.

The story these numbers tell is coherent: current MCRT is 7.8 days, the target is 9 days, so the plant must waste **less** — 25,417 gpd against the 30,000 gpd it is wasting now. Longer sludge age means keeping more solids.

## Assumptions and limits

- **Steady state.** The formulas assume today looks like yesterday. After a storm or a big industrial slug, a single day's MCRT is close to meaningless; operators normally trend it over a week or more.
- **WAS TSS is often estimated.** RAS concentration is measured less often than MLSS at many plants, and it drives the WAS answer directly. A WAS TSS that is 20% off puts the pump setting 20% off.
- **No temperature term.** Required sludge age for nitrification varies strongly with temperature. Nine days in July and nine days in January are not the same process.
- **Clarifier inventory convention is yours.** Include the blanket or do not, but do not switch midstream.
- **No clarifier solids balance.** Nothing checks whether the clarifier can physically hold the blanket implied by your inputs — see [Clarifier and Tank Loading](Calculator-Clarifier-and-Tank-Loading) for solids loading rate.
- **One WAS stream, one aeration basin.** Plants with multiple trains at different concentrations need the inventory summed by hand first.
- **No typical-range flags in this module.** The SVI bands above are described in prose here, deliberately not enforced in code.

## Source walkthrough

- Lines 1–45 — modes, units tables, `ProcessInput`.
- Lines 47–70 — `ProcessResult`.
- Lines 72–74 — `optionalFields` and the `lbs()` helper.
- Lines 76–90 — blank optional fields coerced to zero, then validation over the current mode's fields only.
- Lines 92–118 — unit conversions, the pound figures, and the WAS-target reachability check.
- Lines 119–139 — the result object; note every field is computed regardless of mode, and the mode only selects what is displayed.
- Lines 141–144 — the shared `Step` interface.
- Lines 146–262 — `processSteps()` and its helpers. `flowStep()` and `volumeStep()` return `null` when the input is already in MGD or MG, so no pointless "convert MGD to MGD" line appears.
