---
title: Increased Retrofitting
---
Retrofitting is the process of evaluating and replacing or modifying existing building components when they are no longer efficient or operating correctly.  More efficient building components and processes reduce energy consumption, and often improve occupant comfort and safety.  Because well-designed buildings can last for decades, retrofitting is an effective measure for improving efficiency and achieving energy savings without incurring the high costs of new construction.

A *standard retrofit* takes a “measure-by-measure” approach to building upgrades.  This type of retrofit typically involves evaluating which modifications or replacements are the most economical, and only undertaking a list of individual changes.  This tends to favor retrofitting projects that are cost-effective, have short payback periods, and are a low risk to building owners.

A *deep retrofit* takes a more integrated approach, considering the whole building when determining the best retrofit opportunities for energy savings.  This type of retrofit looks beyond the cost-effectiveness of individual component upgrades.  Instead, a deep retrofit takes a systems-level approach, examining interactions between equipment and other dynamics of the building systems and processes, grouping many upgrades into a single project.  Deep retrofits are more intensive and expensive than standard retrofits, but can achieve much higher levels of energy savings in the long run.

A first step in building retrofitting is conducting a building energy audit, in which an experienced professional determines the best energy saving opportunities.  Building owners may also use an Energy Service Company (ESCO), which goes beyond auditing to offer a comprehensive retrofit plan that typically incorporates design, financing, installation, and operational elements.  After the retrofit, ESCOs will monitor and verify that the installations and other updates are performing as expected.

## How the EPS Models It

### The Lever and Energy Savings

The lever 'Share of Preexisting Buildings Subject to Retrofitting' sets the share of buildings that existed in the start year that are retrofitted, for each building type (urban residential, rural residential, commercial, and data centers). It is phased in over time by the policy implementation schedule, and the default is zero. The share is applied to the start-year buildings that are still standing each year, which falls over the lifetime of the building envelope. The percentage reduction in energy use per retrofit, by building component, is the input 'BRESaC Percent Energy Savings from Retrofitting by Component'. In the U.S. input data, retrofits cut heating and cooling energy only, and have no effect on data centers. Retrofit savings add to the effects of the other buildings policies. See [Buildings Sector (main)](buildings-sector-main#retrofitting).

### Cost and Financing

Each year, the energy saved by new retrofits is multiplied by an input cost per unit of energy saved ('BRESaC Retrofitting Cost per Unit Energy Saved') to give retrofit spending. The building component R&D lever lowers this cost. The government pays a share of it ('SoBRCBbG Share of Building Retrofit Costs Borne by Government'; 10% in the U.S. input data). Retrofit spending is financed: a lender advances the money and owners repay it in equal annual payments over a repayment period (15 years in the U.S. input data), net of the government share.

Retrofit spending is not included in the model's total capital expenditure. The retrofit money goes to the industries that do the work, split by an input of shares by industry ('SoBRCbIC'). Retrofits are mostly envelope work and installation, so most of the money goes to construction, and smaller shares go to equipment makers, wholesale and retail trade, and freight. See [Buildings Sector (cash flow)](buildings-sector-cash).

<!-- TODO: P1 row 20 and N44: retrofit saving fractions and cost basis (end uses in the BRESaC denominator; multifamily versus single-family basis) are undecided -->
<!-- TODO: G18 (settled: confirmed in equations; fix not on develop): retrofit spending is not counted in 'Total Change in Capital Expenditures' or the O&M total (measured on 9858f25e under Climate Ambition: $7.4 billion in 2030, $4.2 billion in 2040, $1.3 billion in 2050; zero in default runs); prose below says so and changes if the fix merges -->
<!-- TODO: G53 (settled): retrofit spending is charged whenever the cumulative retrofit energy reduction grows, including growth from rising energy use, and the 10% government share also applies to government-owned buildings; prose follows the equations -->

---
*This page was last updated in version 5.0.0.*
