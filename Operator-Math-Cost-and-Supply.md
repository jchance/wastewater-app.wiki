# Cost and Days of Supply

**Site page:** [/operator-math/cost-and-supply/](https://wastewater.jasonchance.com/operator-math/cost-and-supply/)
**Source:** `src/components/operator-math/CostAndSupply.astro` (71 lines)
Written against app commit `7106fd0`.

## Purpose

Two questions that get asked constantly and are both just the pie chart **plus one more step**:

- What is this chemical costing per day?
- How long does what is on the pad last?

The page exists because of a specific failure mode: **the pounds in the middle look like a finished answer.** They are not. If the question was dollars, keep going to dollars. If it was days, keep going to days.

## Dollars per day

**Budget question.** Alum at 25 mg/L through 3.0 MGD, landing at $0.40/lb. What is coagulation costing per day?

**Pounds first, then dollars:**

$$25 \times 8.34 \times 3.0 = 626\ \text{lb/day}$$

$$626 \times \$0.40 = \$250/\text{day}$$

About **$7,500 a month.** That is the number that makes a jar test worth running — drop the dose 2 mg/L and you have found real money.

## Days of supply

**Inventory check.** Fluoride at 0.8 mg/L into 2.0 MGD, with 600 lb on the pad.

**Pounds first, then divide the shelf by it:**

$$0.8 \times 8.34 \times 2.0 = 13.3\ \text{lb/day}$$

$$600 \div 13.3 = 45\ \text{days}$$

**Forty-five days is when you run *dry*, not when you order.** Back off your lead time and a safety margin — on a two-week delivery, you are placing that order around day 25.

## Running out vs. reordering

If you keep a minimum on the pad, **subtract it before you divide.** 600 lb with a 150 lb floor is 450 usable pounds:

$$450 \div 13.3 = 34\ \text{days, not } 45$$

Eleven days of difference, from one subtraction done in the right place. Same structural point as [Demand, Strength and Purity](Operator-Math-Demand-Strength-Purity): the arithmetic is trivial, the ordering is where people get hurt.

## Running it backwards

**Rising cost, steady dose?** The same logic runs in reverse. If dollars per day climb while the dose and the price stay put, then **flow went up** — or someone changed the setpoint and did not write it down.

This is the most practically useful idea on the page. A daily chemical cost that you actually track becomes a free instrument: it integrates dose and flow into one number, so a change in either shows up without anyone watching for it.

## Where the calculators pick this up

- [Chemical Dosage](Calculator-Chemical-Dosage) gets you the pounds and gallons per day the dollar math starts from.
- [Pumping and Wet Well](Calculator-Pumping-and-Wet-Well) does the same shape of calculation for **electricity** instead of chemical, reporting dollars per day and dollars per million gallons pumped.

Neither calculator does chemical cost directly. The multiply-by-price step is deliberately left to the operator — unit prices move, vary by contract, and go stale faster than anything else on the site.

## Related pages

- [Davidson Pie Chart](Operator-Math-Davidson-Pie-Chart)
- [Demand, Strength and Purity](Operator-Math-Demand-Strength-Purity)
- [Chemical Dosage](Calculator-Chemical-Dosage)

## Implementation notes

The shortest operator-math component at 71 lines. Fully static — two side-by-side panel cards and three callouts, no tabs, no JavaScript, no lib module. Arithmetic is rendered inline rather than as value cards, since each step is a single line.
