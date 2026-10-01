# Safety Reference and Sourcing

**Site page:** [/operator-reference/safety/](https://wastewater.jasonchance.com/operator-reference/safety/)
**Source:** `src/data/safety.ts` (500 lines)
Written against app commit `7106fd0`. Counts below were produced by importing and measuring the module.

> [!IMPORTANT]
> This wiki page documents **how the safety page was built and sourced**. It is not itself a safety reference. For the content, read the site page; for authority, read the CFR. Nothing here or there replaces your employer's written program.

## Why this page is different

Every other page on the site can be wrong in a way that costs money or an exam question. **This one can be wrong in a way that gets somebody killed.** That asymmetry drove every structural decision in the module.

The governing rule adopted: **say where each statement came from, and say plainly when it came from nowhere in particular.**

## The three-tier provenance model

Every item carries a `tier`, rendered as a badge, with the meanings printed on the page itself:

| Tier | Badge | Meaning as printed on the site |
| --- | --- | --- |
| `rule` | **RULE** | Enforceable text from the Code of Federal Regulations. If OSHA has jurisdiction over your employer, this is law. |
| `guidance` | **GUIDANCE** | Non-mandatory CFR appendices and NIOSH publications. Authoritative and worth following, but not enforceable on its own. |
| `practice` | **PRACTICE** | Common industry practice with no specific citation behind it. Sensible, widely taught, but check it against your own program. |

**The `practice` tier is the important one.** Most safety references blend regulation and folklore into one voice; an operator cannot then tell which sentences would survive a citation. Giving unsourced-but-sensible material its own visibly weaker badge lets it stay on the page without borrowing authority it has not earned.

## What is actually on the page

**37 items across 8 sections: 30 `rule`, 2 `guidance`, 5 `practice`. 33 of 37 carry a specific citation; 3 carry verbatim quotes.**

| Section | Items | Tiers |
| --- | --- | --- |
| Is it a permit space? | 4 | all rule |
| Atmospheric testing | 4 | 3 rule, 1 guidance |
| The ventilation trap | 4 | all rule |
| The attendant | 3 | 2 rule, 1 guidance |
| Rescue | 4 | all rule |
| Lockout/tagout: the sequence | 6 | all rule |
| Lockout/tagout: the rules people get wrong | 7 | all rule |
| Stored energy in a wastewater plant | 5 | all practice |

**All five `practice` items are in one section**, and that section's intro says why:

> The regulation's stored-energy language is generic and names none of these. Applying it to specific plant equipment is interpretation, so treat the list as a prompt for your own walkdown rather than a citation.

That is the model working as intended — the interpretation is still useful, and it is labeled as interpretation.

## Citation format

Citations are stored as the bare CFR path — `1910.146(d)(5)(iii)`, `1910.147(f)(3)(ii)(D)` — at **the subparagraph that actually says the thing**, not at the section level. A reader can go straight to the sentence, which is the only way a citation is checkable in practice.

Where a claim spans two provisions the cite carries both, separated by `·`: `1910.146(i)(4) · (k)(1)`.

## Verbatim quotes

Three items carry a `quote` field, rendered as a blockquote. These are reserved for cases where **paraphrasing would soften something that should not be softened.** The clearest example is the NIOSH Pocket Guide on hydrogen sulfide:

> Sense of smell becomes rapidly fatigued & can NOT be relied upon to warn of the continuous presence of H₂S.

Paraphrasing that as "don't rely on smell" loses the emphasis NIOSH put there deliberately.

## The gas limits table

A separate structure (`gasRows`) covering four gases, with **four columns, because the limits genuinely differ by regime**:

| | General industry | Construction | NIOSH | Sewer alarm |
| --- | --- | --- | --- | --- |
| **H₂S** | 20 ppm ceiling; 50 ppm peak for one 10-min period per shift, only if no other measurable exposure occurs. No 8-hr TWA. | 10 ppm as an 8-hour TWA | REL 10 ppm ceiling [10-min] · IDLH 100 ppm | Alarm at ≥ 10 ppm |
| **CO** | 50 ppm 8-hr TWA | 50 ppm 8-hr TWA (same) | — | Alarm at ≥ 35 ppm |
| **O₂** | Acceptable 19.5%–23.5%; outside that it is a permit space | Must be at least 19.5% | — | Alarm below 19.5% |
| **CH₄** | No PEL. Simple asphyxiant — controlled through the oxygen minimum and the explosion limits. | No PEL. Simple asphyxiant. | Flammable range 5.0%–15.0% in air | Alarm at ≥ 10% LFL (≈ 0.5% by volume) |

Three notes sit under the table, and the structural one matters most: for H₂S the general industry and construction standards **are not just different numbers — they are different shapes.** General industry sets a ceiling you may never exceed; construction sets a time-weighted average. A reading can comply with one framing and not the other, so collapsing them into a single "the limit is…" would be actively misleading. Hence four columns.

The **sewer alarm** column is the practical one and is deliberately the most conservative. It is set-point convention, not a legal limit.

## Jurisdiction: the State Plans problem

A wastewater operator is very often a **public employee**, and federal OSHA does not cover state and local government workers. Whether the rules on this page apply to you depends on your state. The site quotes OSHA verbatim:

> State Plans are OSHA-approved workplace safety and health programs operated by individual states or U.S. territories. There are currently 22 State Plans covering both private sector and state and local government workers, and seven State Plans covering only state and local government workers. State Plans are monitored by OSHA and must be at least as effective as OSHA in protecting workers and in preventing work-related injuries, illnesses and deaths.

The seven covering **only** state and local government workers are listed in `publicOnlyStatePlans`:

> Connecticut · Illinois · Maine · Massachusetts · New Jersey · New York · Virgin Islands

Including this is the difference between a page that is accurate in the abstract and one that is accurate for the person reading it.

## Scope limit, stated up front

One of the four permit-space items exists purely to bound the page: **this covers general industry (1910), not construction (1926 Subpart AA).** Crews doing excavation or new installation are under a different standard. Saying so is cheaper than being quietly wrong for half the audience.

## Primary sources

All five links are on the page, so a reader can go to the source rather than trusting the summary:

| Source | Why |
| --- | --- |
| [29 CFR 1910.146 — Permit-Required Confined Spaces](https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XVII/part-1910/subpart-J/section-1910.146) | The full rule, including Appendix C's worked sample program titled "Sewer entry" and Appendix E on sewer system entry. |
| [29 CFR 1910.147 — The Control of Hazardous Energy](https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XVII/part-1910/subpart-J/section-1910.147) | Lockout/tagout in full. |
| [OSHA State Plans](https://www.osha.gov/stateplans) | Whether your state covers public employees, and who enforces it. |
| [NIOSH Pocket Guide — Hydrogen sulfide](https://www.cdc.gov/niosh/npg/npgd0337.html) | Exposure limits, IDLH, and the note about smell fatigue. |
| [NIOSH Alert 86-110 — Fatalities in Confined Spaces](https://archive.cdc.gov/www_cdc_gov/niosh/docs/86-110/default.html) | The 1986 Alert behind the rescuer statistic. Sixteen case studies. |

**eCFR rather than osha.gov** for the regulations: eCFR is the continuously-updated official text and its anchors address individual subparagraphs, so a citation like `1910.146(d)(5)(iii)` resolves to the sentence.

**The rescuer statistic is attributed to a specific document.** "More than 60% of confined space deaths are would-be rescuers" circulates widely and usually uncited. It is tiered `guidance` and traced to NIOSH Publication 86-110 so a reader can check the basis and the date rather than taking the number on faith.

## Editorial choices worth knowing

- **Sections are organized around what people get wrong**, not around the structure of the CFR. "The ventilation trap" and "the rules people get wrong" are not CFR headings; they are failure modes. The citations still point at the regulation.
- **No procedures are invented.** The page does not write an entry procedure or a LOTO procedure. Those are employer-specific and writing a generic one would invite its use.
- **Content was sourced before it was written.** Research notes were compiled from the primary documents first, and the module was written from those notes.

## Related pages

- [Reference Data](Reference-Data) — the other four reference pages
- [Verification and Contributing](Verification-and-Contributing) — how claims get checked
