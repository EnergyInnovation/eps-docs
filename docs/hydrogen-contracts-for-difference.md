---
title: Hydrogen Contracts for Difference
---
A contract for difference (CfD) for hydrogen is an agreement between a government and a producer in which the government pays the producer the gap between an agreed "strike price" and a reference price. The producer therefore does not depend on a high market price or on a carbon price to repay the extra cost of clean hydrogen. In the UK scheme the reference is linked to natural gas, so the subsidy varies with the reference price. The contract runs for a fixed number of years, which gives investors a predictable revenue stream for a new plant. *(Source for the UK description: UK Department for Energy Security and Net Zero, "Hydrogen Production Business Model / Net Zero Hydrogen Fund: HAR1 successful projects," December 2023, https://gov.uk/government/publications/hydrogen-production-business-model-net-zero-hydrogen-fund-shortlisted-projects/hydrogen-production-business-model-net-zero-hydrogen-fund-har1-successful-projects.)*

Several governments use this kind of support. Japan's Hydrogen Society Promotion Act price-gap support covers the gap between the cost of producing and transporting hydrogen and the price of conventional fuels, for 15 years. The UK's first Hydrogen Allocation Round selected 11 electrolytic projects (125 MW) at a weighted average strike price of GBP 241 per MWh, which the source gives as GBP 175 per MWh in 2012 prices. *(Sources: JOGMEC, news release on the subsidy for JERA, February 2026, https://www.jogmec.go.jp/english/news/release/release_00435.html, which describes the price-gap subsidy but does not state its term; IEA, "Hydrogen Society Promotion Act," policies database, https://www.iea.org/policies/28652-hydrogen-society-promotion-act, for the 15-year term; UK Department for Energy Security and Net Zero, HAR1 successful projects, December 2023, link above. The web app help text gave the UK price on a higher heating value basis, but the DESNZ page read does not state the basis, so the basis is omitted.)*

## How the EPS Models It

The lever is 'Hydrogen CfD Strike Price', set separately for each hydrogen production pathway in output currency per kilogram of hydrogen (0 to 15 in the web app, default 0, which means no contract). The policy implementation schedule phases it in. The calculation works in any region. See [Hydrogen Supply](hydrogen-supply#subsidies-and-cash-flows) for the full calculation.

For each pathway with a strike price above zero, the model works out a payment per unit of hydrogen, 'Hydrogen CfD Award per Unit New Hydrogen Production':

* The **reference price** is the cost of new hydrogen from unabated natural gas reforming, before subsidies. It includes the carbon tax on the fuel. The model does not use the modeled price of ordinary hydrogen as the reference, because that price includes the award itself.
* The **gap** is the plant's own cost before subsidies, less any capital grant, less the reference, less the production subsidies the plant already receives (the BAU credit and the production subsidy lever). The model converts it to a payment that, spread over the payment period, would close the gap.
* The award is the gap, but never more than the **strike price less the reference**, and never negative. When the cap does not bind, the plant's modeled cost of new hydrogen after the award equals the reference price; the strike caps what the producer can receive. (Buyers pay the blended cost of the grades they buy, so the award reaches them through that blend.)

The award is added to the plant's production subsidy and is paid in the same way: the rate is fixed in the year the plant is built, and it is paid for the years in 'HPSD Hydrogen Production Subsidy Duration' (10, or 12 for natural gas reforming with CCS, in the U.S. input data) on the hydrogen the plant produces. Payments run one way only: producers never pay back if their costs fall below the reference. The award lowers the modeled cost of new hydrogen on the pathway, so it shifts new capacity toward that pathway and lowers the price buyers pay. The government pays the awards as part of the cash flow type 'hydgn production subsidy', funded according to 'GRA for Hydrogen Production Subsidy'.

Because the award is computed from costs before the award, there is no circular calculation. A contract set on a pathway that is already cheaper than the reference pays nothing.

<!-- TODO: P2 Q15: when the strike price binds, the cap (strike price less reference) does not subtract subsidies the plant already receives, such as 45V, so a plant can receive both its existing subsidy and the full capped award -- prose changes if the fix merges -->
<!-- TODO: for Dan (gaps G17): P2 Q15 says the lever is not in the web app, but WebAppData.xlsx at develop 9858f25e lists 'Hydrogen CfD Strike Price' (0 to 15, step 0.1) with Include in Web App = Yes for the green and blue pathways and No for the other five; the P2 note looks stale -->
<!-- SCREENSHOT NEEDED: View "Hydrogen Supply" in EPS.mdl 5.0.0, showing 'Hydrogen CfD Award per Unit New Hydrogen Production' and its inputs. Suggested filename: hydrogen-contracts-for-difference-Award.png -->

---
*This page was last updated in version 5.0.0.*
