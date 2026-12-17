---
title: Hydrogen Capital Grants
---
Clean hydrogen plants, especially electrolyzers and plants with carbon capture, need much more capital per unit of output than the conventional plants they compete with. A capital grant pays a share of the cost of the equipment, either directly or as an investment tax credit. It lowers the up-front cost and the financing needed. Because a grant is paid when equipment is bought and does not depend on later output, it does not reward a plant for actually running, so it is often paired with a payment for production or a carbon price.

Programs differ in size. In the United States, a clean hydrogen facility can elect the section 48 investment tax credit instead of the 45V production credit. The base rate is 1.2%, 1.5%, 2% or 6% of the property basis, depending on lifecycle emissions, and a facility that meets the prevailing wage and apprenticeship requirements receives five times the base rate, which is 6%, 7.5%, 10% or 30%. The European Union's Innovation Fund pays up to 60% of relevant costs for regular grants. *(Sources: 26 U.S.C. 48(a)(9) and (a)(15), https://www.law.cornell.edu/uscode/text/26/48; European Commission, Innovation Fund, "What is the Innovation Fund," https://climate.ec.europa.eu/eu-action/eu-funding-climate-action/innovation-fund/what-innovation-fund_en, which also states that competitive bidding can cover up to 100% of relevant costs. A claim in the web app help text that the Indian states of Maharashtra and Odisha offer 30% capital subsidies on plant and machinery was removed from this page because the cited document (PIB, "India's Green Hydrogen Revolution," May 2024) could not be fetched.)*

## How the EPS Models It

The lever is 'Perc Subsidy for Hydrogen Production Capital Costs', set separately for each hydrogen production pathway, as a share of the equipment cost from 0 to 1 (default 0). The policy implementation schedule phases it in. It works in any region, and there is no capital grant in the BAU case. See [Hydrogen Supply](hydrogen-supply#subsidies-and-cash-flows) for the full calculation.

* **What it covers.** The grant is a share of the spending on hydrogen production equipment ('Amount Spent on Hydrogen Production Capital Eqpt'), which already includes the equipment's cost reductions from the R&D lever. It does not cover the capture equipment of blue hydrogen or the dedicated off-grid power plants that serve green hydrogen. The capture equipment is costed on the [CCS](ccs) page, and the off-grid plants on the [Hydrogen Supply](hydrogen-supply#capital-expenditures) page using electricity sector costs.
* **Effect on choices.** The grant is converted to a levelized cost per unit of hydrogen in the same way as the equipment cost, and it lowers the modeled cost of new hydrogen from the pathway. New capacity shifts toward the pathway, and the price buyers pay falls. It does not change the running cost of plants that already exist, so it does not make an existing plant run more.
* **Cash flows.** The government pays the grant in the year the equipment is bought, booked under the cash flow type 'hydgn production subsidy' and funded according to 'GRA for Hydrogen Production Subsidy'. The producer's financed amount and loan repayments are not reduced, so the grant reaches the producer once, as cash, and does not also reduce the repayments.

In a U.S. run, a grant on the green pathway adds to the BAU production credit that green hydrogen plants entering service through 2030 receive. In the statute, a facility elects one or the other, so a run that sets a grant in those years overstates support unless the production credit is also removed. (This follows the web app help text.) For the production credit, see [Hydrogen Production Subsidy](hydrogen-production-subsidy).

<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing 'Perc Subsidy for Hydrogen Production Capital Costs'. Suggested filename: hydrogen-capital-grants-Lever.png -->

---
*This page was last updated in version 5.0.0.*
