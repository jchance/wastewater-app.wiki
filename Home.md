# Wastewater Field Guide — Wiki

A responsive, offline-capable cheatsheet for wastewater treatment operators: reference tables, operator math explainers, and step-by-step calculators.

**Live site:** https://wastewater.jasonchance.com
**Source:** [jchance/wastewater-app](https://github.com/jchance/wastewater-app)

> [!WARNING]
> **Verify everything against your own plant data, permits, and SOPs.**
> The formulas, typical ranges, and default values here are offered for convenience and for study. They are not design criteria, they are not a permit, and they are not a substitute for your plant's own documentation or a licensed operator's judgment. Several values are explicitly flagged as "typical" or "assumed" — those flags are not boilerplate, they are telling you something.

## What this wiki is for

The site itself is written for an operator standing at a panel with a phone. It is deliberately terse: enter numbers, get an answer, see the steps.

This wiki is the other half of that — **why each number is what it is**. Every equation the site uses, where it came from, what it assumes, and where the judgment calls are. If you want to check our math, audit a constant, or port a calculator somewhere else, start here.

Setup, local development, and deployment live in the repository [README](https://github.com/jchance/wastewater-app#readme), not here.

## Start here

| If you want to… | Read |
| --- | --- |
| Understand how the site is organized | [Site Content Model](Site-Content-Model) |
| Check the math behind a calculator | [Calculator Architecture](Calculator-Architecture), then the calculator's own page |
| Know which constants are exact and which are rounded | [Units and Rounding Conventions](Units-and-Rounding-Conventions) |
| Learn the operator math itself | the four **Operator Math** pages |
| See where the safety content comes from | [Safety Reference and Sourcing](Safety-Reference-and-Sourcing) |
| Report a wrong number | [Verification and Contributing](Verification-and-Contributing) |

## The three sections of the site

Ordered by how often a working operator actually reaches for them.

**Calculators** (7) — interactive and step-by-step. Chemical dosage, loading and removal, process control, clarifier and tank loading, pipe flow, pumping and wet well, and the Stank Index. They show their work rather than just an answer, so you can check them or copy the steps onto a log sheet.

**Operator Reference** (5) — lookup tables. Formulas, conversion factors, abbreviations, pie wheels, and an OSHA safety reference covering confined space and lockout/tagout.

**Operator Math** (4) — explainers for the concepts underneath the calculators. The Davidson pie chart, the three names every quantity goes by, demand/strength/purity, and cost and supply.

## Honest status

Some of this is solid and some is awaiting review. This wiki says which is which rather than presenting all of it with equal confidence.

- The **core math** (pounds formula, detention time, Manning, Hazen-Williams, F/M, MCRT, SVI) is standard and widely published.
- The **typical ranges** used to flag an unusual result are broad textbook bands for catching data-entry errors, not design criteria. They are labeled as such in the code and on the pages.
- A few values are **assumed, or compiled from several sources** rather than drawn from one citable standard. Each is called out on the page that uses it — see the "Assumptions and limits" section of every calculator page, and the roundup in [Verification and Contributing](Verification-and-Contributing).
- The **safety page** is sourced to specific OSHA standards, with quoting and paraphrase marked deliberately. See [Safety Reference and Sourcing](Safety-Reference-and-Sourcing).
- **No page has been reviewed by a licensed operator yet.** That review is pending.

## A note on drift

This wiki lives in a separate Git repository from the app (`wastewater-app.wiki.git`). Nothing stops the code from changing while these pages stay still.

So every calculator page records the **app commit it was written against**, and all worked examples were produced by running the real modules rather than by hand arithmetic. If a page's numbers no longer match the live site, the page is stale — trust the site, and please [open an issue](https://github.com/jchance/wastewater-app/issues).

Pages in this wiki were written against app commit **`7106fd0`**.
