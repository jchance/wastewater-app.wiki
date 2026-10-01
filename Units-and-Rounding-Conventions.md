# Units and Rounding Conventions

Every constant the calculators use, where it is declared, and how results are rounded.
Written against app commit `7106fd0`. Constants below were enumerated by grepping `src/lib/*.ts`, not recalled.

## The constants

| Constant | Value | Declared in |
| --- | --- | --- |
| `LB_PER_GAL_WATER` | 8.34 | `dosage.ts` |
| `ML_PER_GAL` | 3785.41 | `dosage.ts` |
| `MIN_PER_DAY` | 1440 | `dosage.ts` |
| `DEFAULT_LB_BOD_PER_PERSON` | 0.17 | `loading.ts` |
| `GPM_PER_CFS` | 448.83 | `pipeFlow.ts` |
| `MGD_PER_CFS` | 0.6463 | `pipeFlow.ts` |
| `SCOUR_FPS` | 2 | `pipeFlow.ts` |
| `FT_PER_PSI` | 2.31 | `pipeFlow.ts` **and** `pumping.ts` |
| `GAL_PER_CUFT` | 7.48 | `clarifier.ts` **and** `pumping.ts` |
| `HP_CONSTANT` | 3960 | `pumping.ts` |
| `KW_PER_HP` | 0.746 | `pumping.ts` |
| `LB_PER_SNIFF` | 8.34 | `stank.ts` (joke) |

> [!NOTE]
> **There is no single constants module.** Each lib file declares what it needs, and `dosage.ts` has become the de facto base because the other modules import `LB_PER_GAL_WATER` and `formatNumber` from it. Two constants are genuinely duplicated: `FT_PER_PSI` in both `pipeFlow.ts` and `pumping.ts`, and `GAL_PER_CUFT` in both `clarifier.ts` and `pumping.ts`. The values agree today. Nothing enforces that they keep agreeing.

### Where a few of these come from

**8.34** — the weight of a gallon of water in pounds, which makes a million gallons weigh 8,340,000 lb, so one mg/L of a million gallons is 8.34 lb. See [Davidson Pie Chart](Operator-Math-Davidson-Pie-Chart).

**3960** — the source comment states it directly: *"gpm × ft ÷ 3960 = water horsepower. 3960 = 33,000 ft·lb/min ÷ 8.34 lb/gal."* One horsepower is 33,000 ft·lb/min; dividing by the weight of a gallon converts the weight term to gallons.

**2 ft/s (`SCOUR_FPS`)** — the conventional minimum self-cleansing velocity for sewers. It is a **design convention, not a physical constant**; local standards vary, and some agencies use 2.5 ft/s.

**0.17 lb BOD per person per day** — a typical domestic loading figure used to convert BOD load into population equivalent. Also a convention. Your plant's real figure depends on its service area.

## π is handled inconsistently

This is a real inconsistency in the codebase and it is worth stating plainly rather than papering over.

| File | Circular area | Notes |
| --- | --- | --- |
| `pipeFlow.ts` | `(Math.PI * d²) / 4` | true π in the computation |
| `clarifier.ts` | `0.785 * d²` | |
| `loading.ts` | `0.785 * d²` | trickling filter media |
| `pumping.ts` | `0.785 * d²` | wet well area |
| `clarifier.ts` | `3.14 * diameter` | peripheral weir circumference |

π/4 is 0.7853981…, so **0.785 is low by about 0.05%**, and 3.14 is low by about 0.05% as well. On a 60 ft clarifier that is roughly 1.5 ft² of surface area and about 0.1 ft of weir — far inside the uncertainty of the flow number you are dividing by, and invisible after rounding.

The reason for using 0.785 at all is **not** performance; it is that 0.785 is what operators are taught, what the pie wheels print, and what appears on exams. The shown-work steps render the same number the operator would write on paper, so the displayed arithmetic reproduces by hand.

> [!WARNING]
> `pipeFlow.ts` is the exception in a way that creates a small display/compute mismatch: it **computes** with `Math.PI / 4` but **displays** `0.7854 × d²` in its shown work. The displayed factor is π/4 rounded to four places, so reproducing the printed step by hand gives a very slightly different last digit than the value shown. Nowhere near enough to matter hydraulically, but it is a genuine discrepancy between the step text and the computation, not a rounding artifact.

## Rounding

All numbers reaching the screen pass through `formatNumber` in `dosage.ts`:

```ts
export function formatNumber(value: number, fixedDigits?: number): string {
  const abs = Math.abs(value);
  const digits = fixedDigits ?? (abs >= 1000 ? 0 : abs >= 10 ? 1 : abs >= 1 ? 2 : 3);
  return value.toLocaleString("en-US", {
    minimumFractionDigits: 0,
    maximumFractionDigits: digits,
  });
}
```

**Precision scales with magnitude:**

| Magnitude | Max decimals | Example |
| --- | --- | --- |
| ≥ 1000 | 0 | `5,871` |
| ≥ 10 | 1 | `44.7` |
| ≥ 1 | 2 | `3.81` |
| < 1 | 3 | `0.222` |

This keeps significant figures roughly constant instead of printing `5871.359999` next to `0.2`. Callers override with `fixedDigits` where a field has a conventional precision — `pipeFlow.ts` passes `4` for pipe areas, which are genuinely small numbers where the default 3 decimals would lose resolution.

Two consequences worth knowing:

1. **Rounding is display-only.** Every intermediate value is carried at full float precision; nothing is rounded and fed forward. Shown-work steps are formatted independently of the computation.
2. **`minimumFractionDigits: 0` means trailing zeros are dropped.** A result of exactly 8.30 renders as `8.3`, and 160.0 renders as `160`. Column alignment will not always be decimal-aligned, which is deliberate — it reads like a written answer rather than a report field.

## Unit discipline

The calculators do **not** guess units. Each field is labeled with the unit it expects, and the arithmetic assumes it. The one place conversion is offered is flow, where `dosage.ts` exports a `flowUnits` table so MGD / gpm / gpd can be entered directly.

Everywhere else, the pie-wheel rule applies: **convert first.** The [Conversion Factors](https://wastewater.jasonchance.com/operator-reference/conversion-factors/) page exists for exactly this.

## Related pages

- [Calculator Architecture](Calculator-Architecture) — the shared module contract
- [Reference Data](Reference-Data) — the conversion and formula tables
- [Verification and Contributing](Verification-and-Contributing) — how these numbers get checked
