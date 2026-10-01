# Davidson Pie Chart

**Site page:** [/operator-math/davidson-pie-chart/](https://wastewater.jasonchance.com/operator-math/davidson-pie-chart/)
**Source:** `src/components/operator-math/DavidsonCalculator.astro` (552 lines) · `PieFigure.astro` (154 lines)
Written against app commit `7106fd0`.

## Purpose

The Davidson pie chart is the single most useful memory device in operator math, and this was the first page the site had. It turns one relationship into three formulas without memorizing three formulas.

$$\text{lb/day} = \text{dose (mg/L)} \times 8.34 \times \text{flow (MGD)}$$

Draw a circle. Put **lb/day** on top. Put **dose**, **8.34**, and **flow** in three wedges underneath.

```
        ┌─────────────┐
        │   lb/day    │
        ├──────┬──────┤
        │ dose │ 8.34 │ flow
        └──────┴──────┘
```

Cover the one you want and read what is left:

| Cover | What remains | Formula |
| --- | --- | --- |
| lb/day | dose × 8.34 × flow | multiply the bottom |
| dose | lb/day over (8.34 × flow) | divide |
| flow | lb/day over (dose × 8.34) | divide |

**Items side by side under the line multiply. Across the line, divide.** That is the whole rule, and it is why one picture replaces three formulas.

## Worked examples on the page

Three tabs, one per unknown.

| Solving for | Example | Answer |
| --- | --- | --- |
| **lb/day** | 2.0 mg/L × 8.34 × 0.5 MGD | **8.3 lb/day** |
| **Dose** | 20 lb/day ÷ (8.34 × 1.0 MGD) | **2.4 mg/L** |
| **Flow** | 50 lb/day ÷ (3.0 mg/L × 8.34) | **2.0 MGD** |

Each tab highlights the covered wedge in the SVG, so the picture and the arithmetic stay in sync.

## Why 8.34 works

This is the part most often memorized without being understood, and understanding it is what lets you catch an answer that is wildly wrong.

A milligram per liter is a **ratio by weight** — one part in a million. So:

$$\text{lb of chemical} = \frac{\text{parts}}{1{,}000{,}000} \times \text{lb of water}$$

A gallon of water weighs **8.34 lb**, so a million gallons weighs 8,340,000 lb. One mg/L of that is:

$$\frac{1}{1{,}000{,}000} \times 8{,}340{,}000 = 8.34 \text{ lb}$$

**So 8.34 is not a conversion factor bolted on — it is the weight of a million gallons, divided by a million.** One mg/L in one MGD is 8.34 lb/day, and everything else scales from there.

This also explains the unit constraint that trips people up: **flow has to be in MGD.** The 8.34 already contains the "per million gallons." Feeding it gpm gives an answer off by a factor of 1,440,000.

## The same shape, everywhere

Once you see the pie chart, you see it all over the site. Every one of these is the same picture with different labels:

| Application | Top | Wedges |
| --- | --- | --- |
| Chemical feed | lb/day | dose × 8.34 × flow |
| Loading | lb/day | concentration × 8.34 × flow |
| Solids inventory | lb | concentration × 8.34 × volume (MG) |
| Flow | ft³/sec | area × velocity |
| Force | lb | pressure × area |
| Ohm's law | volts | amps × ohms |

The [Operator Reference formulas page](https://wastewater.jasonchance.com/operator-reference/formulas/) carries twelve such wheels, defined in `src/data/pie-wheels.ts`. Area and volume wheels work the same way — area of a circle is $0.785 \times D^2$ as a two-wedge pie.

The rules printed with them:

1. Multiply the wedges underneath the line to get the quantity on top.
2. Need one of the bottom wedges instead? Put your thumb over it, then divide whatever is still showing below the line into the quantity on top.
3. Your numbers have to already be in the units printed on the wheel — convert first.
4. Metric appears in parentheses wherever it differs from the US value, like (m²).

Rule 3 is the one that causes wrong answers in the field.

## Related pages

- [Three Names, One Formula](Operator-Math-The-Three-Names) — why feed rate, loading, and solids inventory are the same arithmetic
- [Chemical Dosage calculator](Calculator-Chemical-Dosage) — the pie chart with purity and specific gravity added
- [Loading and Removal calculator](Calculator-Loading-and-Removal) — the same formula applied to BOD and TSS

## Implementation notes

`PieFigure.astro` renders the chart as **inline SVG** with a `highlight` prop naming the covered wedge. Inline rather than an image file for three reasons: it scales without blurring, it inherits the theme's colors so light and dark mode both work without a second asset, and screen readers reach the text.

The tab switching is **pure CSS** — hidden radio inputs plus sibling selectors, no JavaScript. The page works with scripting disabled, and there is no interactive-input state to manage because the examples are fixed.

Each equation carries an `aria-label` spelling the math out in words ("2.0 times 8.34 times 0.5 equals 8.3 pounds per day"), because the visual layout of value cards and operator glyphs is meaningless read cell by cell.
