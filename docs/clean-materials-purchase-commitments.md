---
title: Clean Materials Purchase Commitments
---
A purchase commitment creates guaranteed demand for a low-carbon version of a basic material, such as cement, steel or chemicals. Low-carbon production usually costs more than the conventional route, and producers hesitate to build new plants without buyers who will pay for the product. A commitment gives them those buyers. It can come from governments, which buy low-carbon materials for roads, buildings and other public projects, or from private buyers who agree in advance to buy low-carbon material.

A commitment specifies which products qualify, typically through a limit on the CO<sub>2</sub> emitted per ton of material, and which emissions count (for example, emissions from the production process itself as well as from fuel use). The limit can be an absolute number, or it can be set relative to what typical plants emit today. Governments can also add a "shadow price" on carbon to the price of each bid, so that lower-emission products win without a hard cutoff. California's Buy Clean Act is an example of public procurement that accounts for the emissions of the materials bought.

Who pays the extra cost is a design choice. If the government buys, taxpayers cover the premium. If private buyers make the commitment, the premium is passed to them, and through them to their own customers. Commitments work best alongside other policies that lower the cost of clean production, such as capital support, production credits or contracts for difference.

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-process-emissions-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design. The chapter covers government procurement, including shadow prices and California's Buy Clean Act; it does not cover private commitments.*

## How the EPS Models It

The EPS has one purchase commitment lever for each of three materials. Each applies to the material's industry in any region, and each sets the share of the material that buyers commit to buy as low-carbon. The mechanics are described in the module pages, so here we describe the levers. Except where noted, each lever has a "This Year" variable on the Policy Implementation Schedule view that multiplies the setting by its implementation schedule, and the module reads the "This Year" variable.

### Steel

* 'Fraction of Steel Demand Purchased under Low Carbon Procurement' sets the share of total steel demand (0 to 1, default 0, which is off) that buyers commit to buy as low-carbon steel.
* 'Share of Low Carbon Steel Premium Paid by Government' (0 to 1, default 1) sets who pays the cost gap. The government's share is a government payment. The buyers' share is allocated to the buying industries according to their shares of steel use. This lever has no "This Year" twin.
* 'Boolean Steel Procurement Threshold Relative to Fleet' (0 or 1, default 1) chooses the qualifying test. At 1, a pathway qualifies if its direct CO<sub>2</sub> per ton is at most a set share of the start-year fleet's intensity, in the style of Buy Clean limits. At 0, it qualifies under a sliding limit taken from input data. Either way the test counts direct CO<sub>2</sub> only. This lever has no "This Year" twin.

The committed volume is served first, and any commitment larger than existing low-carbon production builds new qualifying capacity. See [Industry - Steel](industry-steel#low-carbon-procurement) for the mechanism and [Industry - Steel](industry-steel#how-much-capacity-is-built) for the capacity build.

### Cement

* 'Fraction of Cement Demand Purchased under Low Carbon Procurement' sets the share of cement demand (0 to 1, default 0) bought as cement at or below a CO<sub>2</sub> limit per ton of cement. The limit is an input ('LCPL Low Carbon Procurement CO2 Limit per Ton of Cement').
* 'Share of Low Carbon Cement Premium Paid by Government' (0 to 1, default 1) sets the government's share of the premium. The government's share is a government payment. The rest is a transfer among cement buyers and makers inside the nonenergy industries and is not booked separately. This lever has no "This Year" twin.

Cement can meet the limit by making cleaner clinker or by blending in more substitute materials, so the commitment also raises clinker substitution. See [Industry - Cement](industry-cement#policy-levers-and-how-they-act-in-the-module).

### Chemicals

* 'Share of Chemicals Process CO2 Covered by Purchase Commitments' (0 to 1, default 0) sets the share of the process CO<sub>2</sub> that the chemicals abatement options can reach, which buyers commit to purchase as low-carbon production. For bio and recycled feedstock, the reachable tons are the CO<sub>2</sub> the region's inventory credits for the feedstock they replace, so they fill none of a commitment where the inventory gives no credit. The EPS does not model individual chemical products, so the volume is set in tons of process CO<sub>2</sub> avoided, not tons of product.
* 'Share of Chemicals Commitment Premium Paid by Government' (0 to 1, default 0) sets who pays: 0 means buyers pay (an advance market commitment), 1 means the government pays (procurement), and values between split it. Buyers' shares go to the buying industries in proportion to their purchases from chemicals in the input-output table. This lever has no "This Year" twin.

See [Industry - Chemicals](industry-chemicals#mandates-and-commitments) and [Chemicals Abatement Options](chemicals-abatement-options).

### Comparing the three materials

The settings are not interchangeable. For steel and cement the setting is a share of the material's demand, while for chemicals it is a share of reachable process CO<sub>2</sub>. The defaults for who pays also differ (government for steel and cement, buyers for chemicals), so set the government share deliberately when comparing materials.

Government payments from all three commitments are recorded under the government cash flow type 'indst clean materials support'. The control setting 'GRA for Industry Clean Materials Support' gives relative weights to the revenue mechanisms (regular spending, deficit spending and the tax types) that pay for this support. In the U.S. EPS input file, all of the weight is on deficit spending.

<!-- TODO: P2 M3 / V8: the steel buyer premium and the chemicals commitment premium are missing from the by-ISIC expenditure ledger ('Industry Sector Change in Nonenergy Industry Expenditures by ISIC Code'), and the chemicals buyers' premium is also missing from the by-ISIC revenue ledger, which has a steel term only. Not fixed on 9858f25e — prose changes if the ledgers are fixed -->
<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing the steel, cement and chemicals purchase commitment levers and premium-share levers. Suggested filename: clean-materials-purchase-commitments-Levers.png -->

---
*This page was last updated in version 5.0.0.*
