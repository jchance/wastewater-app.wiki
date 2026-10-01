# Demand, Strength and Purity

**Site page:** [/operator-math/demand-strength-purity/](https://wastewater.jasonchance.com/operator-math/demand-strength-purity/)
**Source:** `src/components/operator-math/AdjustingTheNumbers.astro` (189 lines)
Written against app commit `7106fd0`.

## Purpose

The pie chart gives you pounds of **pure chemical**. Real work needs two adjustments around it, and the organizing idea of this page is **where each one goes**:

> **Demand is adjusted *before* the chart, on the way in. Strength and purity are adjusted *after* the chart, on the way out.**

Get the order wrong and the arithmetic is right but the answer is useless.

```
demand correction → [ dose × 8.34 × flow ] → strength / purity correction
      (mg/L in)         lb/day of chemical        (lb/day of product)
```

## Demand = dose − residual

Chlorine demand is what got **used up** — consumed by iron, ammonia, and organics — before anything was left to measure.

$$\text{demand} = \text{dose fed} - \text{residual measured}$$

**End of shift.** Feed is set for 3.0 mg/L into 1.0 MGD. Post-contact residual reads 0.5 mg/L. The water ate the difference.

$$3.0 - 0.5 = 2.5\ \text{mg/L of demand}$$

$$2.5 \times 8.34 \times 1.0 = 21\ \text{lb/day consumed}$$

**Demand is a water quality signal, not bookkeeping.** Track it shift to shift. If demand climbs while flow holds steady, something upstream changed — a slug of ammonia, iron breaking through, a line that got stirred up.

Feeding 3.0 and consuming 2.5 is a different plant from feeding 3.0 and consuming 1.0. Identical feed rate on the invoice.

## Strength: your chemical is not pure

The chart tells you pounds of **chlorine**. It does not tell you how much **product** to pump.

**Sizing the day tank.** You need 25 lb/day of chlorine. The tote is 12.5% sodium hypochlorite.

$$25 \div 0.125 = 200\ \text{lb/day of solution}$$

Hypochlorite is only 12.5% chlorine; the rest is water and caustic.

> **Does it make sense?** Weaker product means you feed **more** of it — eight times the weight here. If your answer came out *smaller* than the pounds of chlorine, you multiplied when you should have divided.

That sanity check is the most valuable thing on this page. It catches the single most common dosing error, it needs no calculator, and it works every time.

**On the floor:** size pumps, day tanks, and delivery schedules against the **200**, never the 25. It is also why hypo plants run out faster than the chlorine numbers suggest — and why hypo that has been sitting all summer no longer feeds at label strength.

## Two multipliers stacked

Same rule, run twice. Some products are rated on **purity** and again on how much of the useful ion they carry.

**Fluoride feed.** Holding 0.8 mg/L fluoride in 3.0 MGD using sodium fluorosilicate — 98.5% pure, 60.6% available fluoride.

**Step 1 — pounds of fluoride actually needed:**

$$0.8 \times 8.34 \times 3.0 = 20.0\ \text{lb/day of fluoride}$$

**Step 2 — divide by what fraction is really fluoride:**

$$\frac{20.0}{0.985 \times 0.606} = 33.5\ \text{lb/day of product}$$

> **The rule never changes.** One divisor or two, you always feed **more product** than pure chemical. The answer must come out larger than the pounds you needed. Here: 20.0 needed, 33.5 fed.

## Where the calculator picks this up

[Chemical Dosage](Calculator-Chemical-Dosage) implements the strength correction directly, plus a third step this page does not cover: **specific gravity**, which converts pounds of product to gallons of product. Strength tells you how much product by *weight*; specific gravity tells you what that weighs per gallon, and the pump is set in volume.

The calculator does **not** do the demand correction. Deciding the right dose is judgment informed by your residual data; the calculator assumes you have already made that decision.

## Related pages

- [Davidson Pie Chart](Operator-Math-Davidson-Pie-Chart) — the chart these corrections wrap around
- [Chemical Dosage](Calculator-Chemical-Dosage) — strength and specific gravity, computed
- [Cost and Days of Supply](Operator-Math-Cost-and-Supply) — what the product figure costs you

## Implementation notes

Three CSS-only tabs using hidden radio inputs and sibling selectors — the source comment reads *"Tab switching stays CSS-only so the page works before hydration."* No JavaScript, no lib module; every number is a fixed teaching example. Each equation carries an `aria-label` spelling out the arithmetic in words.
