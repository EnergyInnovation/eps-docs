---
title: Remanufacturing
---
Remanufacturing takes a used product, disassembles it, cleans it, repairs or upgrades its parts and reassembles it to the performance and warranty of a new product. Engines, transmissions, printers, medical devices and industrial machinery are common examples. A remanufactured product reuses most of the material and much of the manufacturing effort already embodied in the old product, so it is typically sold at a discount to a new one, and making it takes far fewer new parts and materials. Policies that raise remanufacturing include procurement preferences for remanufactured goods, removal of rules that exclude remanufactured parts, right-to-repair and take-back rules that make used products (called "cores") available, and warranty standards that build buyer confidence. The UNEP International Resource Panel's report on the manufacturing revolution reviews the economics of remanufacturing, repair and reuse ([Re-defining Value](https://www.resourcepanel.org/reports/re-defining-value-manufacturing-revolution), 2018).

<!-- TODO: source needed: a Designing Climate Solutions chapter or other policy-design source on remanufacturing policy, if one exists; the policy list above comes from general knowledge, not from a file in the repo. -->

## How the EPS Models Remanufacturing

The EPS has two levers for this policy. Both apply to the industries of any region and are set by industry category. Each has a "This Year" variable ('Share of Remanufacturing Potential Achieved This Year' and 'Share of Remanufacturing Potential Achieved in Government Purchases This Year') on the Policy Implementation Schedule view that multiplies the setting by the implementation schedule ('indst remanufacturing' and 'indst remanufacturing procurement'). Both default to 0 for every industry, and with both at 0 the remanufacturing calculations add nothing.

| Lever | Acts on | Range | Default |
| --- | --- | --- | --- |
| 'Share of Remanufacturing Potential Achieved' | Purchases by all domestic buyers | 0 to 1 | 0 |
| 'Share of Remanufacturing Potential Achieved in Government Purchases' | Government purchases only, on top of the first lever | 0 to 1 | 0 |

The setting is the share of each industry's technical remanufacturing potential that is reached. For government, the two settings are added and the sum is capped at 1. In the web app the levers appear as Remanufacturing and Remanufacturing in Government Procurement.

<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing 'Share of Remanufacturing Potential Achieved' and 'Share of Remanufacturing Potential Achieved in Government Purchases'. Suggested filename: remanufacturing-Levers.png -->

### Inputs

Six inputs describe remanufacturing in a region. Each is read from its own file in the input data folder for industrial inputs (`InputData/indst/REM`), and the data come from one workbook, 'Remanufacturing Data.xlsx'.

| Input | What it holds | Shape |
| --- | --- | --- |
| 'RTPbIC Remanufacturing Technical Potential by Industry Category' | The share of the industry's domestically consumed output that could be remanufactured, beyond what is already remanufactured, with no limit from collecting used products, skilled labor or buyer acceptance | by industry category |
| 'RPDbIC Remanufactured Product Price Discount by Industry Category' | How far below the price of a new product the remanufactured product sells | by industry category |
| 'RDR Remanufacturing Displacement Ratio' | New products not bought per remanufactured product sold | one value |
| 'ISoRP Imported Share of Remanufactured Purchases by Industry Category' | The share of remanufactured products bought in the region that are made abroad, held constant over time | by industry category |
| 'RMIpDoS Remanufacturing Material Inputs per Dollar of Sales' | Manufactured goods a remanufacturer buys per dollar of its sales | by industry category |
| 'SoSRfSP Share of Steel Recovered from Scrapped Products' | The share of the steel in a scrapped product that becomes scrap supply | one value |

Setting the levers for an industry category whose technical potential is zero has no effect. Such an industry can still change as a supplier or buyer when the levers are set for other industries.

In the U.S. input data, the technical potentials come from the model in Energy Innovation's paper on the environmental and economic impacts of remanufacturing (Sawe, Rissman and coauthors; forthcoming). The workbook subtracts 0.7 percent of output, and never goes below zero, because the paper's authors say that about 0.6 to 0.8 percent of output is remanufactured today and that share is already in the baseline data. The resulting potentials are 64 percent for other machinery, 44 percent for computers and electronics, 41 percent for nonroad vehicles, 35 percent for metal products, 32 percent for appliances and electrical equipment, 26 percent for other manufacturing, 23 percent for wood products, 7 percent for road vehicles and 3 percent for rubber and plastic products. All other industry categories are zero. These are technical potentials, not market shares that a policy can be expected to reach. Several metal categories rest on studies of reusing steel structures rather than remanufacturing.

The price discount is 50 percent for every industry (the paper's central case, with 40 and 60 percent as sensitivities, and a typical range of 30 to 60 percent below new). The displacement ratio is 1, which is the paper's assumption; the workbook suggests 0.42 as a sensitivity, from a study of engine remanufacturing in China (Peng and coauthors, 2019). The remanufacturer's inputs are 0.084 dollars of manufactured goods per dollar of sales, taken from the repair and maintenance industry in the paper's data. The imported shares come from the U.S. International Trade Commission's 2012 report on remanufactured goods, which covers 2011 (about 25 percent overall, and 59 percent for computers and electronics). The share of a scrapped product's steel that is recovered is 0.9025: 95 percent of products enter recycling and 95 percent of their metal is recovered, from the Argonne National Laboratory report on end-of-life vehicle recycling that the paper uses. That is a vehicle rate applied to all products, so it may be too high for machinery and electronics. The workbook's About tab gives the full source list.

### What Is Remanufactured

For each industry category and each domestic buyer (government, nonenergy industries, and labor and consumers), the model takes the buyer's business-as-usual purchases of the industry's products, domestic and imported ('BAU Domestic Purchases of Nonenergy Products by Entity'). It multiplies them by the technical potential and by the achieved share, to find the value of remanufactured products bought ('Remanufactured Products Sold at New Product Value', valued at the price of the new products they stand in for). The achieved share is the lever's value this year, capped at 1. For government, it is the sum of the two levers, capped at 1. Exports are left out, because the potential describes domestic buyers. Using business-as-usual purchases keeps the calculation from depending on the policy case's own output.

### Prices, Displaced Purchases and Imports

* Buyers pay the discounted price: 'Remanufactured Product Purchases' is one minus the price discount, times the value at new product prices.
* The new products that are not bought ('New Product Purchases Displaced by Remanufacturing') are the displacement ratio times the value at new product prices. A ratio below 1 means that cheaper remanufactured products raise total purchases, and the extra units are counted as sales of remanufactured products like the rest.
* Part of the remanufactured purchases are made abroad: 'Imported Remanufactured Product Purchases' is the purchases times the imported share. The new products that are not bought are split between domestic production and imports in the business-as-usual domestic share of purchases ('Domestic Share of BAU Domestic Purchases of Nonenergy Products'). 'Change in Imports of Nonenergy Products due to Remanufacturing' is the imported remanufactured products bought, less the imported new products not bought, and it adds to 'Change in Imports of Nonenergy Products'.
* The industry that makes the new product also sells the remanufactured product, because industry classifications count remanufacturing as manufacturing of that product. Its revenue changes by the domestic remanufactured sales, less the domestic new product sales that are lost, including sales tax ('Change in Nonenergy Industry Revenue due to Remanufacturing by Purchasing Entity'). Imported remanufactured products add nothing to domestic revenue.  'Remanufactured Product Sales by Industry Category' is the domestic remanufactured sales before sales tax, and 'Total New Product Purchases Displaced by Remanufacturing' is the displaced purchases summed over buyers.

### What Buyers Save

Buyers keep the savings: the cost of the new products they no longer buy, less what they pay for the remanufactured products that stand in for them ('Net Purchase Savings from Remanufacturing by Purchasing Entity'). When the displacement ratio is below 1, the extra remanufactured products are added consumption, not a lower cost of what buyers produce, so they are left out of the savings and counted as spending only. Government, and labor and consumers, record the saving as lower spending in their cash flows. (The change in spending on imports is divided among all domestic buyers by their shares of total purchases, so a small part of the savings from government purchases is credited to other buyers.) For business buyers, the model spreads the savings across buying ISIC codes in proportion to their purchases of each product ('Remanufacturing Intermediate Cost Savings Share by ISIC Code'). For industry categories, it subtracts them from the expenditures that set how much industries pass on ('Direct Change in Expenditures by Industry Without Most Production Effects'), so they reach customers as lower prices, using the same pass-through share as the material efficiency lever ('SoCiIEPTtB Share of Change in Industry Expenses Passed Through to Buyers', which is 1, the whole saving, in the U.S. input data). The savings of other buyers, such as service industries and utilities, stay with the nonenergy industries cash flow entity. The savings enter the industry's price index together with those from material efficiency ('Material Efficiency Price Index by ISIC Code'; see [Input-Output Model](io-model#material-efficiency-in-intermediate-inputs)).

### What the Remanufacturer Buys

A remanufacturer reuses most of the old product, so it buys far fewer new parts and materials than the maker of a new product. The model compares the manufactured goods that the product industry buys per dollar of its output in the input-output table ('Manufactured Inputs per Dollar of Output by ISIC Code') with the remanufacturer's inputs per dollar of sales, and cuts the difference from the industry's purchases from manufacturing suppliers ('Material Purchases Avoided by Remanufacturing by ISIC Code', on domestic remanufactured sales). The supplier industries are the manufacturing industries other than refined petroleum ('Manufactured Goods ISIC Code'). The cut is divided among them in proportion to what the product industry buys from each, and only the domestic share is lost by domestic suppliers ('Change in Supplier Output due to Remanufacturing by ISIC Code'). It is added to 'Industry Contribution to Change in Domestic Output by ISIC Code', so the suppliers' jobs, value added and supply chain effects fall. The money that is not spent on parts goes to the remanufacturer's labor and margin, so the model adds it to the product industry's value added, and adds the jobs that go with that value added ('Direct Change in Domestic Value Added by ISIC Code' and 'Direct Change in Domestic Jobs by ISIC Code').

### Production, Energy Use and Emissions

The change in the industry's domestic sales (the remanufactured products it sells, less the new product sales it loses) becomes a percent change in its domestic sales ('Percent Change in Domestic Sales due to Remanufacturing'), which enters 'Percent Change in Nonfuel Domestic Sales due to Policies'. The cut in the suppliers' output becomes a percent change in their production ('Percent Change in Production due to Remanufacturing Supplier Savings'), which enters the same variable and the cement module's 'Percent Change in Cement Consumption due to Policies'. Industrial energy use and process emissions follow these percent changes. Because the economic accounts book both changes directly, the model divides them back out of 'Change in Nonenergy Industry Revenue due to Production Changes', so they are not counted twice.

### Steel

Remanufactured products reuse the old product's steel, so the production of new products falls by the new products displaced, in the domestic share ('Percent Change in New Product Production due to Remanufacturing'). Steel use by each end use falls with it, in proportion to each buying industry's share of steel use ('Steel Remanufacturing Multiplier by End Use', which multiplies each end use in 'Steel Use by End Use'). Remanufactured products are not counted in this fall, because they reuse the old steel. Domestic scrap supply falls as well, because old products stay in use instead of being scrapped: the lost scrap is the share of steel recovered from scrapped products, times the steel in the displaced products, domestic and imported ('Steel Scrap Supply Lost to Remanufacturing'). It lowers domestic scrap supply and maximum scrap supply by the same percentage ('Perc Change in Steel Scrap Supply due to Remanufacturing'); see [Steel Scrap Supply and Use](steel-scrap-supply) and [Industry - Steel](industry-steel). The calculation (which uses 'Remanufacturing Displaced Purchases as Share of BAU Output,' the displaced purchases as a share of BAU output) assumes that imported products hold as much steel per dollar as domestic ones, and the scrap is lost in the year the replacement would have been bought.

<!-- SCREENSHOT NEEDED: Views "Industry - Cash Flow" and "Industry - Steel" in EPS.mdl 5.0.0, showing the remanufacturing blocks ('Remanufactured Share of Purchases by Purchasing Entity', 'Remanufactured Product Purchases', 'Net Purchase Savings from Remanufacturing by Purchasing Entity', 'Material Purchases Avoided by Remanufacturing by ISIC Code', 'Steel Remanufacturing Multiplier by End Use'). Suggested filename: remanufacturing-Structure.png -->

### What the EPS Does Not Model

* **Supply of used products, labor and buyer acceptance.** The potential assumes no limit from collecting cores, skilled labor or buyer acceptance, and the model has no separate cost for collecting cores.
* **Changes over time.** The technical potential, the imported share, the price discount and the displacement ratio are held constant over the model run.
* **Energy use of remanufacturing itself.** The product industry's energy use and process emissions follow its sales in dollars, so a dollar of remanufactured sales is treated like a dollar of new product sales.
* **Exports.** Foreign buyers' purchases are left out.
* **Design differences between products.** One discount, one displacement ratio and one remanufacturer input value are used for all industries in the U.S. input data, because the sources give no separate values for most products.

<!-- TODO: verify the U.S. potentials quoted above against RTPbIC.csv if the REM workbook changes; they are rounded from the 5.0.0 file -->

## Related Pages

* [Material Efficiency, Longevity, and Re-Use](material-efficiency-longevity-reuse): the material efficiency levers, which share the price index and pass-through treatment
* [Input-Output Model](io-model): how remanufacturing enters jobs, value added and supply chain effects
* [Steel Scrap Supply and Use](steel-scrap-supply): the scrap loss

---
*This page was last updated in version 5.0.0.*
