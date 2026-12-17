---
title: Industry - Steel
---
## General Notes

The Industry sector represents most industries with a shared set of equations (see [Industry & Agriculture Sector (main)](industry-ag-main)). Iron and steel (ISIC 241) is the exception. Steel is made by a small number of very different production routes, each with its own feedstocks, furnaces, and emissions. A fuel-by-fuel equipment model cannot represent the difference between making iron in a blast furnace and making it with hydrogen. So the EPS tracks iron and steel as tons of crude steel produced on each of several production pathways. This page describes that steel module, which is drawn on the "Industry - Steel" view of the model.

The module works in physical tons. Policy steel demand is built bottom-up from what steel is used for. Capacity is tracked by pathway, and each year the model decides how much capacity to reline, replace, retire, or build. From the tons produced on each pathway, we compute fuel and feedstock use, process and combustion CO<sub>2</sub>, captured CO<sub>2</sub>, capital spending, and policy payments. The results are handed to the generic Industry sector chains for fuel use, emissions, cash flow, and the input-output (IO) model.

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, showing the whole view at reduced zoom with the policy, BAU, and cash flow bands visible. Suggested filename: industry-steel-Overview.png -->

### Production Pathways

The 'Steel Production Pathway' subscript has seven elements:

| Pathway | What it represents |
| --- | --- |
| traditional BF BOF | Blast furnace and basic oxygen furnace, the coal-based integrated mill. |
| BF BOF with CCS | A blast furnace route built with carbon capture on the mill's CO<sub>2</sub>. |
| natural gas DRI | Direct reduced iron made with natural gas, melted in an electric arc furnace. |
| hydrogen DRI | Direct reduced iron made with hydrogen, melted in an electric arc furnace. |
| molten oxide electrolysis | Iron made by electrolysis of molten oxide. |
| aqueous electrolysis | Iron made by electrolysis in an aqueous solution. |
| scrap EAF | Electric arc furnace that melts scrap (the secondary route). |

The two direct reduced iron (DRI) routes include the electric arc furnace that melts the iron, so each is a complete route from ore to liquid steel. A second subscript, 'ore based steel pathway', is every pathway except scrap EAF. We use it wherever scrap limits apply only to the scrap route.

Production is not an input for any pathway. The only exogenous quantities are the start-year production on each pathway ('SYSPbP Start Year Steel Production by Pathway'), the preexisting capacity schedule, and the demand drivers. After the start year, the split among pathways emerges from the capacity decisions described below.

Other subscripts used in the module are 'Steel End Use' (steel for vehicles, steel for power plants, steel for oil and gas, steel for construction and other), 'Steel Iron Feed' (iron ore, DR grade pellets, scrap), 'Steel Scrap Share Basis' (no scrap, all scrap), and 'Furnace Fuel Shift Destination' (to natural gas, to hydrogen, to biomass).

### What the Module Replaces

The module owns iron and steel's process energy, feedstock use, and process CO<sub>2</sub>. These are computed from the pathways instead of from the generic industrial equipment structure. Iron and steel's nonprocess energy (facility HVAC, lighting, and other nonprocess uses) stays in the generic structure. Non-CO<sub>2</sub> process pollutants also stay on the generic process emissions input. The section "How Steel Connects to the Rest of the Industry Sector" lists exactly which generic variables carry a steel branch.

### Region Notes

The equations are the same in every EPS region. A region supplies its own steel data in `InputData/indst/_steel`, as listed in the "Input Data" section below. In the U.S. EPS, those inputs are calibrated to the United States. The code refers to the `iron and steel 241` element of 'Industry Category' by name, to `industry sector` when it reads the carbon tax rate, and to the `heat above 1000 C` element when it reads the repayment period for financed capital. A region that renames these elements will need matching edits.

## Steel Demand

Steel demand is built from four end uses plus a trade block. Total demand is a quantity of crude steel produced in the region, which includes any steel sold outside the region.

### Demand by End Use

'Steel Use by End Use' has one value for each element of 'Steel End Use'. Each uses a driver from elsewhere in the model. For vehicles and for oil and gas, the driver is divided by its start-year value so that steel use moves in proportion to it; steel for power plants is computed directly in tons; construction and other uses input indices:

* **Steel for vehicles:** 'Start Year Steel Use' times the start-year share for this end use ('SUSbEU Steel Use Share by End Use'), times last year's 'Steel in New Vehicles' relative to its start-year value ('SYSiNV Start Year Steel in New Vehicles'). 'Steel in New Vehicles' sums 'New Vehicles' by vehicle type, cargo type, and technology times 'SpNV Steel per New Vehicle'.
* **Steel for power plants:** last year's 'Steel in New Generating Capacity'. This sums 'New Generation Capacity Excluding Retrofit Capacity' by electricity source times 'SpMoNGC Steel per MW of New Generating Capacity'.
* **Steel for oil and gas:** the start-year share times last year's 'Oil and Gas Production for Steel Demand' (crude oil plus natural gas fuel production, in BTU) relative to its start-year value ('SYOaGP Start Year Oil and Gas Production').
* **Steel for construction and other:** the start-year share times two input indices ('SCOAI Steel Construction and Other Activity Index' and 'SCOUII Steel Construction and Other Use Intensity Index'), times one plus 'Perc Change in Sectoral Energy Use due to Exogenous GDP Adjustment' for the industry sector.

We use last year's values for the vehicle, power plant, and oil and gas drivers. This breaks loops that would otherwise run through steel's own electricity and fuel demand.

Each end use is also multiplied by three policy terms. 'Steel Material Efficiency Multiplier by End Use' is one minus the weighted average of the material-efficiency reductions in the industries that buy that end use's steel (the weights are 'SUSbBI Steel Use Share by Buying Industry'). 'Steel Buy In Region Multiplier by End Use' raises steel use when the Buy In-Region Products policy shifts imported output to in-region suppliers of the buying industries. Vehicle sales in the model already include imported vehicles, so without this term, reshoring vehicle production would not add steel demand. 'Steel Remanufacturing Multiplier by End Use' is one plus the same weighted sum of 'Percent Change in New Product Production due to Remanufacturing' (a drop in the domestic output of new products, so the multiplier falls), floored at zero. It lowers steel use when remanufactured products displace new ones, because a remanufactured product reuses the steel of the old one.

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, section "Steel Use by End Use", showing 'Steel Use by End Use', its drivers, and the two policy multipliers. Suggested filename: industry-steel-UseByEndUse.png -->

### Price and Policy Effects on Steel Use

'Apparent Steel Consumption' is the sum of 'Steel Use by End Use' times 'Steel Use Multiplier from Prices and Demand Policies'. That multiplier is:

* one plus the percent change in nonenergy industry product demand caused by changes in passthrough expenses for iron and steel (the same price response the generic Industry chain uses; see [Industry & Agriculture Sector (main)](industry-ag-main)), times
* one minus the percent reduction in nonenergy, nonagriculture industry product demand for iron and steel (the demand-reduction policy lever).

So policies move steel tons through the end-use drivers, the material-efficiency lever, the buy in-region lever, and these price and demand terms. They do not move tons through the dollar-based industry output chain, which still sets iron and steel's dollar cash flows and jobs.

### Net Imports and the Trade Response

'BFoSDMbNI BAU Fraction of Steel Demand Met by Net Imports' is the BAU net import share of apparent consumption. In the policy case, we adjust it in three steps:

1. **Buy in-region.** 'Steel Net Import Share after Buy In Region' is the BAU share times one minus the fraction of imported iron and steel output shifted to in-region suppliers.
2. **Price attractiveness.** 'Steel Import Attractiveness Ratio' compares the import price change with the change in domestic costs, raised to the power of minus 'SITR Steel Import Substitution Elasticity'. The import price change is the perceived change in import prices due to border measures plus the steel border fee per ton imported divided by 'SIDP Steel Import Delivered Price'. The domestic price change is the change in passthrough expenses affecting imports and exports. 'Steel Target Import Share' converts the ratio into a share, so the share can never leave the range from 0 to 1.
3. **Adjustment over time.** 'Steel Import Share Response Factor' is a smoothed version of the ratio of the target share to the share after buy in-region, using 'SITR Steel Import Share Adjustment Time' (floored at one year). 'Fraction of Steel Demand Met by Net Imports' is the share after buy in-region times this factor, capped at 1.

'Steel Net Imports' is apparent consumption times that fraction. 'Total Steel Demand' is apparent consumption times one minus the fraction met by net imports, plus 'SSOR Steel Sales Outside Region'. The sales-outside-region input is zero in the U.S. EPS, where trade is expressed through the net import share. It is meant for regions whose mills mainly serve other regions.

The module's trade response feeds the dollar-based chain. 'Steel Category Import Share Shift' (the 'Percent of Purchases of Domestically Produced Goods Shifted to Purchases of Imports' for iron and steel) weights the module's own import share shift by 'SSoIO Steel Share of Industry 241 Output' (the share of the category the module covers) and the generic price-signal shift by the remainder. So the trade response in the dollar-based imports, domestic production, IO output, and jobs for iron and steel follows the physical module. 'Change in Foreign CO2 from Steel Import Response' equals the change in net imports from BAU times 'SIEI Steel Import CO2 Intensity'. 'Change in Foreign CO2 from Category 241 Imports' adds the generic leakage calculation for the part of the category the module does not cover. It feeds 'Change in Foreign CO2e Emissions from Trade'.

The steel border fee is a policy lever that adds to the import price change and raises revenue on imported tons ('Steel Border Fee Rate Applied', 'Steel Border Fee Rate Net of Carbon Border Adjustment', 'Steel Border Fee per Ton Imported', 'Steel Border Fee Revenue'). 'Steel Border Fee Rate' is entered in the region's output currency per metric ton of CO<sub>2</sub>e, and 'Steel Border Fee Rate This Year' converts it to model dollars with 'OCCF Dollars per Small Output Currency Unit'. If the economy-wide carbon tax border adjustment is also on, the fee rate is reduced by the amount that adjustment already charges, so imports are not charged twice. The control setting 'Boolean Steel Border Fee Follows Carbon Tax Rate' makes the fee rate equal the industry carbon tax rate instead of a separate lever value. The lever itself is described in the 'Steel and Cement Border Fees' section of the [Border Fees and Tariffs](border-fees-and-tariffs) policy page.

By default the fee applies only to the part of the import CO<sub>2</sub> intensity above the domestic fleet's intensity last year ('Last Year Steel Fleet CO2 Intensity'); 'Boolean Steel Border Fee Charges Full Import Intensity' charges the full import intensity instead.

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, section "Steel Demand, Price Response and Imports", showing 'Apparent Steel Consumption', 'Steel Import Attractiveness Ratio', 'Fraction of Steel Demand Met by Net Imports', 'Total Steel Demand'. Suggested filename: industry-steel-DemandAndImports.png -->

## Capacity by Pathway

Capacity is nameplate capacity in metric tons of crude steel per year. We track two stocks for each pathway. 'Preexisting Steel Production Capacity by Pathway' starts at start-year production divided by 'SYSCU Start Year Steel Capacity Utilization' (so that start-year utilization matches the input) and only declines. 'Steel Production Capacity Added During Model Run by Pathway' starts at zero and grows with new builds. 'Steel Production Capacity by Pathway' is the sum.

### Reline Decisions at Campaign End

A blast furnace or other plant runs for a campaign and then needs a major rebuild (a reline). At that point the owner can reline it, or retire it and build something new. The module decides this for each pathway each year.

The input 'SPRS Steel Preexisting Capacity Reline Decision Schedule' says how much preexisting capacity reaches a decision in each year. The schedule fixes when decisions happen. The outcome is endogenous. 'Steel Capacity Facing Reline Decision by Pathway' is the smaller of the remaining preexisting capacity and the sum of three terms:

* the scheduled capacity from 'SPRS';
* capacity that was relined one campaign ago ('Steel Capacity Relined One Campaign Ago by Pathway'), which comes back to the decision pool after 'SPPL Steel Pathway Plant Lifetime' years (the campaign length); and
* any below-standard capacity that the furnace performance standard forces to decide early.

We split this capacity by 'Steel Reline Share at Decision'. 'Steel Capacity Relined by Pathway' is facing capacity times the reline share. 'Steel Capacity Retired at Reline Decision by Pathway' is the rest. 'Steel Capacity Replaced at Reline Decision by Pathway' equals the retired amount: capacity that does not reline is rebuilt, and capacity that is no longer needed leaves through the closure rule below.

The cost-driven reline share, 'Cost Driven Steel Reline Share at Decision', is a logit between continuing and replacing. The weight on continuing is 'SRSW Steel Reline Shareweight' times the ratio of 'Steel Reline Continuation Cost per Ton' to 'Average New Steel Capacity Cost per Ton', raised to 'PMLE Production Pathway Logit Exponent'. The weight on replacing is one. So the share is the continuing weight divided by the sum of the two weights. A cheaper reline raises the share relined. The reline shareweight is a stickiness factor calibrated so that BAU blast furnace production follows an outside outlook in the U.S. input data (see "Input Data").

'Steel Reline Continuation Cost per Ton' is the reline capital cost ('SRCC Steel Reline Capital Cost per Unit Annual Capacity', after any R&D reduction) times 'Steel Reline Capital Recovery Factor', divided by start-year utilization, plus 'Steel Pathway Operating Cost per Ton' times one minus the relined-furnace efficiency improvement. The reline capital recovery factor amortizes over the campaign length (SPPL), not the site's asset life. A reline buys one more campaign. 'Average New Steel Capacity Cost per Ton' averages the pathways' levelized costs using the cost-driven shares from the new-capacity choice (not the mandated shares), which keeps the calculation free of loops, because mandates depend on this year's capacity need, which depends on this decision. <!-- TODO: P2 S1: 'Steel Reline Continuation Cost per Ton' applies the efficiency improvement to the whole operating cost, including non-energy O&M, iron feed and free allocation, which biases toward relining — prose changes if the equation is corrected -->

The reline moratorium lever caps the share relined: 'Steel Reline Share at Decision' is the smaller of the cost-driven share and one minus 'Fraction of Steel Pathway Relines and New Builds Barred This Year'. See "Policy Levers".

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, section "Relining, Replacing or Retiring Capacity at Campaign End", showing 'Steel Capacity Facing Reline Decision by Pathway', 'Steel Reline Share at Decision', relined/retired/replaced capacity and the preexisting capacity stock. Suggested filename: industry-steel-RelineDecision.png -->

### Retirement and Replacement

'Preexisting Steel Capacity Retirements by Pathway' has two parts: capacity retired at the reline decision, plus 'Additional Preexisting Steel Capacity Retired for Capacity Replacement'. The additional part is the smaller of (a) the preexisting capacity that remains after the reline-decision retirements and (b) the sum of the following terms:

* the capacity replacement ratio lever (minus one) times new capacity, spread across pathways in proportion to their preexisting capacity;
* capacity displaced by purchase commitments and blast furnace conversions (blast furnaces only, via 'Steel Pathway Displaced by Procurement Builds'); and
* surplus capacity closed for low utilization.

A capacity replacement ratio above 1 therefore retires extra preexisting capacity, which the capacity-need calculation replaces with new builds in the following year, once the lower capacity stock shows up as a gap against demand.

'Model Run Steel Capacity Retirements by Pathway' is the stock of capacity added during the model run divided by 'SPAL Steel Pathway Asset Life'. We keep asset life (SPAL, how long a site lasts through several campaigns) separate from campaign length (SPPL). Using one number for both overstates blast furnace greenfield capital cost.

### Closing Surplus Capacity

If demand is far below what capacity can serve at start-year utilization, plants close. 'Steel Capacity Need Ratio at Reline Decision' is total demand divided by capacity times start-year utilization. 'Steel Capacity Closing for Low Utilization' is 'SCRU Steel Capacity Closure Response to Utilization' times start-year utilization times the shortfall (one minus the need ratio, if positive) times total preexisting capacity. We allocate closures among pathways in proportion to preexisting capacity times the ratio of the pathway's operating cost to the traditional BF BOF operating cost, raised to 'Steel Closure Cost Exponent' (6 by default). That targets the pathways with the highest cash cost.

### Converting Blast Furnaces

When a clean pathway is cheaper than the running cost of a blast furnace by enough, preexisting blast furnace capacity can be converted before its reline. 'Steel Entry Cost Advantage by Pathway' is one minus a pathway's levelized cost divided by the traditional BF BOF operating cost. The levelized cost here includes the CCfD and production credit reductions but not the procurement premium reduction, because purchase commitments build their own plants (see "Low Carbon Procurement"). A pathway 'Steel Pathway Qualifies for Entry' if its shareweight after the moratorium is above zero and its advantage exceeds 'Steel Entry Cost Advantage Hurdle'. 'Steel Conversion Rate' rises from zero at the hurdle to 'Steel Maximum Conversion Rate' once the best qualifying advantage reaches 'Steel Entry Cost Advantage for Full Conversion Rate'. 'Steel Capacity Conversions Sought by Pathway' is the conversion rate times preexisting blast furnace capacity, split among qualifying pathways by choice weight. Scrap EAF conversions are limited by the scrap headroom. Plants take 'Steel Conversion Construction Lead Time' years to build ('Steel Capacity Conversions in Construction by Pathway'); when completed, they add to new capacity and retire blast furnace capacity one for one.

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, sections "Closing Surplus Capacity" and "Converting Blast Furnaces When Clean Plants Win on Cost". Suggested filename: industry-steel-ClosureAndConversion.png -->

## Choosing Pathways for New Capacity

### Levelized Cost per Ton

'Steel Pathway Levelized Cost per Ton before Clean Production Support' is capital cost per unit of annual capacity (after R&D reduction and subsidy) times 'Steel Pathway Capital Recovery Factor', divided by start-year utilization (because capacity is not run flat out), plus 'Steel Pathway Operating Cost per Ton'. 'Steel Pathway Levelized Cost per Ton' subtracts the per-ton value of clean production support (the CCfD, production credit, and procurement premium described under "Policy Levers").

The capital recovery factor annuitizes capital over 'SPAL' at 'Steel Pathway Cost of Capital', which is the industry's weighted average cost of capital times one minus the clean-steel cost-of-capital lever (for pathways that qualify). We leave out the hurdle-rate premium used for small equipment purchases, because it is calibrated for small purchases and would not describe the investment criterion for a plant. Greenfield capital cost per ton is 'SPCC' (plus capture equipment capital for pathways with capture; 'Steel Capture Equipment Capital Cost per Unit Annual Capacity').

'Steel Pathway Operating Cost per Ton' sums these parts:

* fuel costs: energy per ton by fuel (after any extra converter scrap and furnace fuel shift) times 'Industrial Fuel Cost per Unit Energy'. Feedstock fuel is costed net of the fuel-price carbon tax. Feedstock carbon is priced through the process term instead, so it is not taxed twice;
* process CO<sub>2</sub> times the process carbon tax rate ('Steel Process Emissions Carbon Tax Rate') times 'Marginal Carbon Price Factor for Steel' times one minus the capture share;
* non-energy costs ('Steel Pathway Non Energy Operating Cost per Ton': 'SPOC Steel Pathway Other Operating Cost per Ton' plus iron feed intensity times iron feed prices);
* capture operating costs ('Steel Pathway Capture Operating Cost per Ton': O&M, transport and storage, and capture energy for the captured share, net of CCS subsidies). The transport and storage cost is 'CCS Transportation and Storage Costs after Storage Limit': the base cost times a multiplier that rises as stored CO<sub>2</sub> nears the year's injection capacity, never below the base cost and capped at a backstop cost;
* minus the clean-heat production subsidy per ton and minus the value of free permits earned per ton ('Steel Free Allocation Value per Ton by Pathway').

The iron feed price is 'SIFP Steel Iron Feed Price' times a multiplier. The multiplier is one for ore and pellets, and 'Steel Scrap Price Multiplier' for scrap (see "Scrap Supply and Price").

### The Logit Choice

'Steel Pathway Choice Weight' is 10,000 times the pathway's shareweight after the moratorium ('SPSW Steel Pathway Shareweight' times one minus the share barred this year), times the ratio of the pathway's levelized cost to 'Minimum Eligible Steel Pathway Cost per Ton', raised to 'PMLE Production Pathway Logit Exponent'. 'Cost Driven Share of New Steel Production Capacity by Pathway' is each choice weight divided by the sum of weights. The exponent is a control setting. In the U.S. data it is -3, GCAM's exponent between steel routes, which is less negative than the -6 the U.S. data uses for industrial process choices such as the cement kiln choice ('IELC Industrial Equipment Logit Coefficient for Process Choice'), because steel routes are whole plants with different feedstocks.

'SPSW' acts as an entry gate. A pathway whose shareweight is zero gets no cost-driven share. In the U.S. input data, shareweights are zero in every year for traditional BF BOF and BF BOF with CCS. They are nonzero from the start for natural gas DRI and scrap EAF, and they turn on in 2028 for hydrogen DRI, in 2031 for aqueous electrolysis, and in 2032 for molten oxide electrolysis. A mandate, procurement, or intensity-standard floor can still assign capacity to a pathway with zero shareweight.

<!-- TODO: P1 note: SPSW workbook is marked "DRAFT placeholder ramps, not yet calibrated" in the .mdl comment; confirm the entry-year ramps before publishing the U.S. values -->

### Floors from Mandates and Standards

Three instruments assign minimum shares of new capacity. 'Steel Capacity Share Floor by Pathway' is the largest of: 'Minimum Share of New Steel Capacity by Pathway This Year' (the pathway mandate lever), 'Low Carbon Steel Procurement Share Floor by Pathway', and 'Steel Intensity Standard Share Floor by Pathway'. 'Mandated Share of New Steel Capacity by Pathway' divides each floor by the larger of 1 and the sum of floors. 'Share of New Steel Production Capacity by Pathway' is then the mandated share plus one minus the total mandated share, times the cost-driven share. The cost-driven shares fill whatever the floors leave.

### How Much Capacity Is Built

'Unmet Steel Production Capacity Need' is the larger of: (a) the capacity replaced at reline decisions (converted to output at start-year utilization), and (b) total steel demand minus the output that the capacity left after reline-decision retirements could produce. 'Steel Capacity Need with Procurement' is the larger of the unmet need and 'Low Carbon Steel Procurement Shortfall' (when a qualifying pathway exists). Commitments larger than the unmet need build their own qualifying capacity. 'Steel Capacity Built for Procurement beyond Need' records the excess, and blast furnaces give way to it in the next year.

'Preliminary New Steel Production Capacity by Pathway' is the pathway's share times the capacity need divided by start-year utilization. 'New Steel Production Capacity by Pathway' then applies the scrap limit: scrap EAF capacity is capped at 'Scrap EAF New Capacity Headroom'. Any excess is reassigned to ore-based pathways in proportion to their choice weights. Completed conversions are added to both.

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, sections "Choosing Pathways for New Capacity" and "Building New Capacity and Producing Steel". Suggested filename: industry-steel-NewCapacityChoice.png -->

## Producing Steel

'Steel Output Available by Pathway' is capacity minus capacity retired at reline decisions plus new capacity, times start-year utilization (all floored at zero). 'Total Steel Output Available' sums the pathways.

'Steel Production by Pathway' serves demand as follows. Buyers' committed volume under low carbon procurement runs first: 'Low Carbon Steel Output Served First' is the smallest of the committed volume ('Low Carbon Steel Procurement Committed Volume'), total demand, and the output available on pathways that qualify for procurement. The remaining demand is shared across all remaining output in proportion, so every pathway runs at the same utilization on the remainder. Production never exceeds output available. 'Unserved Steel Demand This Year' is a diagnostic for demand the module could not serve. It should be zero in a healthy run.

'Low Carbon Steel Production' is production on pathways that qualify for the procurement test. 'Output Steel Production by Pathway' converts production to million metric tons for the web app.

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, section "Producing Steel: Committed Low Carbon Output First", showing 'Steel Output Available by Pathway', 'Low Carbon Steel Output Served First', 'Steel Production by Pathway'. Suggested filename: industry-steel-Production.png -->

## Scrap Supply and Price

Scrap is the main input to the scrap EAF route and a smaller input to the other routes ('SIFIbP Steel Iron Feed Intensity by Pathway' gives tons of iron ore, pellets, and scrap per ton of steel). 'Steel Scrap Demand' sums scrap per ton of steel times production. The scrap per ton comes from 'Steel Iron Feed Intensity by Pathway after Converter Scrap', which adds the extra scrap of the converter scrap lever (see "Scrap in the Converter"). 'Steel Scrap Demand Outside Scrap EAF' counts only the ore-based pathways.

We apply a merit order to scrap supply: domestic scrap at the base price first, then imports, then extra domestic collection at a higher price. 'Domestic Scrap Supply for Steel at Base Price after Policy' is 'DSSfSaBP' times one plus the scrap supply lever plus 'Perc Change in Steel Scrap Supply due to Remanufacturing', floored at zero. 'Maximum Domestic Scrap Supply for Steel after Policy' is 'MDSSfS' times the same factor. 'Maximum Imported Scrap Supply for Steel after Policy' is 'MISSfS' times one minus the scrap import lever. 'Steel Scrap Imports' is the smaller of the maximum imports and the scrap demand not met by domestic scrap at the base price. 'Domestic Scrap Used by Steelmaking' is scrap demand minus imports.

'Perc Change in Steel Scrap Supply due to Remanufacturing' is minus 'Steel Scrap Supply Lost to Remanufacturing' divided by 'DSSfSaBP'. The lost scrap is 'SoSRfSP Share of Steel Recovered from Scrapped Products' times the BAU steel in the products that remanufacturing displaces: BAU steel use by end use, split among the buying industries by 'SUSbBI', times each industry's displaced purchases as a share of its BAU output. Old products that stay in use are not scrapped, and the loss is counted in the year the replacement would have been bought. It is zero when no remanufacturing policy is on.

'Steel Scrap Price Multiplier' is one while last year's scrap use fits within base-price domestic scrap plus the import maximum. Above that, extra domestic collection follows a constant-elasticity supply curve ('SSSPE Steel Scrap Supply Price Elasticity'), capped at the domestic maximum. We use last year's scrap use to avoid a loop through new scrap furnace capacity.

The scrap limit on new scrap EAF capacity is 'Scrap EAF New Capacity Headroom': maximum domestic plus imported scrap, less last year's scrap used outside scrap EAF, divided by 'SSCT Steel Scrap Charge per Ton of Scrap EAF Steel' (tons of scrap per ton of steel) and by start-year utilization, less existing scrap EAF capacity, plus scrap EAF capacity retired at reline decisions (floored at zero). The scrap used outside scrap EAF includes the extra scrap of the converter scrap lever. The cap limits new scrap furnace capacity. It does not retire existing furnaces.

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, sections "Pricing Scrap on a Supply Curve" and "Scrap Used by Routes Other Than Scrap EAF". Suggested filename: industry-steel-ScrapSupply.png -->

## Energy and Feedstock Use

### Energy Intensity by Pathway and Fuel

'SEIbPaF Steel Energy Intensity by Pathway and Fuel' gives BTU per metric ton of crude steel for each pathway and each industrial fuel. It includes energy and feedstock uses, with coking coal counted as a feedstock. The input gives pathway differences from the literature and is level-calibrated to the region's start-year iron and steel fuel use.

'Steel Energy Intensity by Pathway and Fuel with BAU Trend' reduces each intensity by the annual rate in 'SBEIT Steel BAU Energy Intensity Improvement Rate' compounded since the start year. Every use of the intensities reads this variable or one built on it, so the trend lowers fuel use, process CO<sub>2</sub> from feedstock carbon, and energy costs together. 'Steel Energy Intensity by Pathway and Fuel after Converter Scrap' then lowers the part of each fuel that goes to making hot metal when the converter scrap share rises (see "Scrap in the Converter"). 'Steel Energy Intensity by Pathway and Fuel after Furnace Fuel Shift' applies the fuel shift lever (below) to that result. In the policy branch, fuel use, CO<sub>2</sub> and operating costs all read the after-shift variable. The one exception is capture equipment capital ('Steel Capture Equipment Capital Cost per Unit Annual Capacity'), which is sized on CO<sub>2</sub> per ton with the BAU trend only, so converter scrap and the fuel shift do not change it. The BAU branch reads the intensity with the BAU trend only.

'Steel Fuel Feedstock Share' is each fuel's feedstock share of its total iron and steel use, computed once at the start from the generic BAU feedstock and energy data. 'Steel Combustion Energy per Ton by Pathway and Fuel' is the intensity times one minus the feedstock share. 'Steel Feedstock Energy per Ton by Pathway and Fuel' is the intensity times the feedstock share. 'Steel Energy Intensity Multiplier by Pathway' (one minus the relined-furnace efficiency improvement, scaled by the share of the pathway's capacity that was relined while that efficiency lever was on) multiplies the energy, process CO<sub>2</sub>, and combustion CO<sub>2</sub> of each pathway.

'Steel Module Energy Use by Fuel Type' sums production times intensity (after shift) times the multiplier across pathways, for each industrial fuel. 'Steel Module Energy Use Ratio to Existing Structure' compares this with the generic fuel use for energy purposes. It is a diagnostic.

### Scrap in the Converter

In a blast furnace mill, molten iron from the blast furnace (hot metal) and scrap are charged together into a converter, which blows oxygen through them to make steel. The two blast furnace routes therefore already use some scrap, and raising the scrap share of the converter's charge cuts the hot metal, and the ore, coke and coal behind it, needed per ton of steel. 'Steel Pathway Converter Flag' marks the two routes with a converter, traditional BF BOF and BF BOF with CCS. On the other five routes the hot metal ratio below is exactly 1.

**Scrap share.** 'Start Year Steel Converter Scrap Share by Pathway' is the route's scrap per ton of steel in 'SIFIbP Steel Iron Feed Intensity by Pathway' divided by 'SCMCpT Steel Converter Metal Charge per Ton' (the metal charged, hot metal plus scrap, per ton of crude steel). 'Steel Converter Scrap Share by Pathway' is the larger of the start share and the smaller of two values: the ceiling ('SMCSS Steel Maximum Converter Scrap Share') and the start share plus 'Additional Steel Converter Scrap Share This Year'. A start share that is already above the ceiling is kept, so the ceiling limits only what the lever adds. The lever 'Additional Steel Converter Scrap Share' is in percentage points of the converter's charge (0 to 0.3, default 0) and follows the 'indst steel converter scrap' implementation schedule entry. It applies to all production on the two routes, not only to new capacity.

**Hot metal ratio.** 'Steel Hot Metal Ratio by Pathway' is one minus the scrap share, divided by one minus the start share. It scales three things:

* *Iron feed.* The ore and pellet rows of 'Steel Iron Feed Intensity by Pathway after Converter Scrap' are the input intensities times the ratio. The scrap row is the input plus 'Steel Converter Extra Scrap per Ton by Pathway', which is the scrap share minus the start share, times the metal charge per ton.
* *Energy.* 'Steel Energy Intensity by Pathway and Fuel after Converter Scrap' is the intensity with the BAU trend times one minus 'SHMESbF Steel Hot Metal Energy Share by Fuel' times one minus the ratio. 'SHMESbF' is the share of each fuel's energy per ton on the blast furnace routes that goes to making hot metal. The rest is downstream energy, such as rolling and finishing, that every route uses.
* *Non-fuel process CO<sub>2</sub>.* 'SNFPC Steel Non Fuel Process CO2 per Ton by Pathway' is multiplied by the ratio in 'Steel Process CO2 Intensity per Ton by Pathway after Furnace Fuel Shift'. The CO<sub>2</sub> from feedstock fuel follows the lower coal automatically, because it is computed from feedstock energy by fuel.

**Heat for extra scrap.** A converter gets no outside heat, so its own heat melts only so much scrap. Past the balanced share ('SBCSS Steel Balanced Converter Scrap Share'), the mill adds fuel. 'Steel Converter Extra Heat Coal per Ton by Pathway' is 'SCECpTS Steel Converter Extra Coal per Ton of Scrap' times the amount by which the scrap share exceeds both the balanced share and the start share, times the metal charge per ton. It is added to the hard coal row of 'Steel Energy Intensity by Pathway and Fuel after Converter Scrap'. The term is zero at or below the balanced share.

**What it feeds.** The extra scrap enters 'Steel Scrap Demand', so it is bought through the merit order and price curve described under "Scrap Supply and Price". It also raises the scrap used outside scrap EAF, which cuts the headroom for new scrap furnace capacity. 'Steel Pathway Non Energy Operating Cost per Ton' prices the extra scrap and the ore saved, and the fuel saving appears in the energy cost, so the pathway choice and the reline decision see the lower cost or higher cost of the blast furnace routes. The scrap purchases are not booked as cash flows, as with the other iron feed purchases. 'Steel Pathway Scrap Share' for the two blast furnace routes is the converter scrap share. It places the route on the sliding scale of the low carbon credit and procurement thresholds. 'Steel Hot Metal Production' (production times the metal charge times one minus the scrap share, for the flagged routes) and its BAU twin feed 'Blast Furnace Steel Production for Slag Supply' in the cement module, so more converter scrap means less slag. The furnace fuel shift lever acts on the energy intensity after this adjustment, including the coal added for heat. Equipment changes in the mill are not counted.

**Defaults.** With the lever at zero the scrap share equals the start share, the hot metal ratio is exactly 1, and the extra scrap and the extra coal are zero. The BAU branch reads the start share only, so the lever does not move BAU results.

In the U.S. input data, the start share is about 13.5 percent (0.148 tons of scrap per ton of steel divided by 1.093 tons of metal per ton of steel, which is one over a melt yield of 0.915). The ceiling is 30 percent, from the World Steel Association's statement that converters can take as much as 30 percent scrap. The balanced share is 25 percent, and the coal for extra heat is about 11.0 million BTU per ton of scrap past it. 'SHMESbF' is 1 for coal, about 0.25 for natural gas, about 0.39 for electricity and zero for the other fuels. The sources are listed in the "Input Data" section.

<!-- TODO: verify: the coal added per ton of scrap past the balanced share comes from a heat balance in the SCS workbook (not from a published plant figure); the workbook says it has not been checked against plant data and leaves out ash, moisture and flux heat, so the true figure may be higher -->

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, showing 'Steel Converter Scrap Share by Pathway', 'Steel Hot Metal Ratio by Pathway', 'Steel Converter Extra Scrap per Ton by Pathway', 'Steel Converter Extra Heat Coal per Ton by Pathway', 'Steel Energy Intensity by Pathway and Fuel after Converter Scrap' and 'Steel Hot Metal Production'. Suggested filename: industry-steel-ConverterScrap.png -->

### Shifting Blast Furnace Fuels

The furnace fuel shift lever replaces a share of the fossil fuels used on blast furnace routes with natural gas, hydrogen, or biomass. This represents injecting these fuels into the furnace. 'Furnace Energy Shifted per Ton by Pathway Destination and Fuel' is the lever value this year times the pathway's intensity after converter scrap (which includes any coal added for converter heat), times 'SFIS Steel Furnace Injectable Fuel Share' (the share of each fuel's energy that injection can replace), times a flag for fossil fuels ('Steel Furnace Fossil Fuel Flag'), times 'Steel Pathway Fuel Shift Eligibility' (traditional BF BOF and BF BOF with CCS only), times 'SFFSR Steel Furnace Fuel Shift Recipient Fractions' (how the shifted energy is divided among the destinations). The shift is made on an energy-equivalent basis. 'Steel Energy Intensity by Pathway and Fuel after Furnace Fuel Shift' removes the shifted energy from the source fuel and adds it to the destination fuels ('Furnace Fuel Shift Destination Fuel Flag').

Because the shift acts on a fuel's total energy per ton, it removes carbon from both the combustion and the feedstock (process CO<sub>2</sub>) accounts. 'Steel Process CO2 Intensity per Ton by Pathway after Furnace Fuel Shift' and the combustion CO<sub>2</sub> intensity both use the shifted intensities.

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, section "Shifting Blast Furnace Fuels and Energy per Ton", showing 'Furnace Energy Shifted per Ton by Pathway Destination and Fuel' through 'Steel Energy Intensity by Pathway and Fuel after Furnace Fuel Shift'. Suggested filename: industry-steel-FuelShift.png -->

### Handing Energy to the Industry Sector

We hand the module's results to the generic Industry sector at three places:

* **Process energy.** In 'Industrial Equipment Energy Use by Fuel Type and Process before Waste Heat Recovery', the iron and steel row for the process end uses is the module's energy by fuel times one minus the feedstock share, spread over the process end uses by 'Steel Energy Use Process Shares' (the model's own start-year split of iron and steel fuel use across processes). We splice in at this point so that the generic waste heat recovery and process efficiency measure multipliers still act on steel's energy. <!-- TODO: G44: those measure multipliers scale the module's process energy after it is spliced in, on top of the module's own efficiency lever, and the captured CO2 is subtracted from the pre-measure total, so the two can double count (confirmed small, a design question) -->
* **Feedstock.** 'Industrial Fuel Use for Non Energy Purposes' for iron and steel is the module's energy by fuel times the feedstock share. The generic feedstock shifting and chemicals feedstock changes do not act on it.
* **BAU twins.** The BAU equivalents ('BAU Industrial Equipment Energy Use by Fuel Type and Process' and 'BAU Industrial Feedstock Use after Adjustments') take the BAU module energy in the same way.

From there, steel fuel use flows through the same chain as every other industry: fuel spending, fuel taxes, the carbon tax, energy-related emissions, and electricity and hydrogen demand. Hydrogen used by the hydrogen DRI route also appears in 'Output Steel Sector Hydrogen Demand' (iron and steel's total hydrogen use, converted to MMT). The hydrogen supplied to steel must be low-carbon when clean steel support is active ('Steel Clean Production Support Active'): 'Required Low Carbon Share of Hydrogen Demand by Industry Including Chemicals Injection This Year' for iron and steel is then 1 (less any required green share).

<!-- TODO: verify: hydrogen heating use by process. Under the fallback process split the module's hydrogen is classed by the generic fallback process shares, which affects the clean hydrogen buyer credit, NOx charge and efficiency/waste heat multipliers (KB steel-pathway-module.md, 2026-11-10, verified against the 4.2/develop 95cfc078 US build, not re-checked against 9858f25e) -->

## Process and Combustion CO<sub>2</sub> Emissions

**Process CO<sub>2</sub>.** The module computes steel's process CO<sub>2</sub> from the carbon in its feedstock fuels (coking coal, natural gas used as a reductant, and so on), plus non-fuel process carbon. 'Steel Process CO2 Intensity per Ton by Pathway after Furnace Fuel Shift' is the sum of feedstock energy by fuel times 'Steel Fuel CO2 Emissions Intensity' (grams of CO<sub>2</sub> per BTU, from the generic CO<sub>2</sub> intensity by fuel), plus 'SNFPC Steel Non Fuel Process CO2 per Ton by Pathway' (electrodes, flux, and sinter and pellet production). Carbon retained in the steel product is not netted out. 'Steel Process CO2 Emissions' sums production times intensity times the energy multiplier, and replaces the exogenous BAU process emissions input for iron and steel CO<sub>2</sub> in 'Process Emissions before CCS'. Non-CO<sub>2</sub> process pollutants remain on the generic input.

**Combustion CO<sub>2</sub>.** 'Steel Combustion CO2 Intensity per Ton by Pathway' is combustion energy times the CO<sub>2</sub> intensity of each fuel. 'Steel Combustion CO2 Emissions' sums production times intensity times the multiplier. The emissions the model reports come from the generic energy-related emissions chain, which applies iron and steel's own fuel emission factors to steel's fuel use; the module's total is used to separate steel's CO<sub>2</sub> from the nonprocess remainder for CCS and in the output-based allocation test. 'Steel Fuel CO2 Emissions Intensity', which the module uses for both process and combustion CO<sub>2</sub>, comes from the economy-wide 'CO2 Emissions Intensity by Fuel for All Fuels' (electricity, transportation and other industries' factors), not from iron and steel's own factors, so the module's combustion total and the reported energy-related emissions can differ. <!-- TODO: G35: steel fuel CO2 factors come from the economy-wide table, not from iron and steel's own factors, so electricity and transportation factors reach steel; the cement module reads the industry 239 factors -->

**Total direct intensity.** 'Steel Total Direct CO2 Intensity per Ton by Pathway' is process plus combustion intensity times one minus the pathway's capture share. Every policy that tests whether a pathway is "clean" (the CCfD, production credit, procurement, intensity standard) reads this value. The output-based allocation benchmarks are input data and do not depend on it. 'Steel Fleet CO2 Intensity' is total net CO<sub>2</sub> (process plus combustion minus captured) divided by total production.

### Carbon Capture

There are two capture mechanisms, both counted once in the CCS sector.

* **The capture route.** 'Steel Pathway CO2 Capture Share' is zero for every pathway except BF BOF with CCS, which captures 'SCSoMC Steel Capture Share of Mill CO2' of its CO<sub>2</sub> (the share of a blast furnace mill's direct CO<sub>2</sub> that capture removes, below 90 percent because lower-concentration sources are not captured). The route's capital includes capture equipment. 'Steel Module CO2 Captured by Pathway Capture' multiplies production, intensity, the energy multiplier, and the capture share, for process and energy-related emissions.
* **Blast furnace retrofits.** Existing traditional BF BOF capacity can be retrofitted with capture. 'Steel Retrofit Net Value of Capture' is the value of CCS for iron and steel process emissions ('Value of CCS') less capture energy cost ('Steel Capture Energy Cost per Ton CO2') and the same storage-limit-adjusted transport and storage cost. 'Cost Effective Share of Blast Furnace Capacity for Capture Retrofit' looks up that value in 'SCRSbVoC Steel CCS Retrofit Share by Value of Capture' (zero when the value is not positive). 'Blast Furnace Capacity Share Retrofitted with Capture This Year' moves the retrofitted share toward the cost-effective share at the pace of 'SoCECRCSiaY Share of Cost Effective CCS Retrofit Construction Started in a Year'. 'Share of Blast Furnace Capacity Retrofitted with Capture' accumulates it and never falls. 'Steel Module CO2 Captured by Retrofits' applies the retrofitted share times 'SCSoMC' to the traditional BF BOF route's CO<sub>2</sub>.

'Steel Module CO2 Captured by Emissions Type' sums the two. The generic 'This Year Process Pollutants Sequestered by Industry Sector' and 'This Year Energy Related Pollutants Sequestered by Industry Sector' add it to iron and steel's sequestered CO<sub>2</sub> (the generic capture fraction acts only on the nonmodule remainder). 'This Year Increase in Pollutants Sequestered by Industry Sector' leaves out this year's change in capture from the capture route ('Steel Module Change in CO2 Captured by Pathway Capture'), because that route's own capital pays for the equipment. The stock it compares against ('Last Year Potential Pollutants Sequestered by Industry Sector') grows only by that reduced increase, so it never takes in the capture route's tons. In the following year those tons count as an increase, and the CCS sector books capture equipment for them at the generic cost. The CCS sector books transport and storage, subsidies, O&M, capture energy, and the carbon tax rebate on all of it.

<!-- TODO: P2 K3: the generic CCS capital cost is charged again, one year late, on the module's capture increment (steel and cement), confirmed from the 9858f25e equations; not intended, per the variable comments. Delete the two sentences above about the following year if the equation is corrected -->
<!-- TODO: P2 item s2b#128: 'Output Steel CO2 Emissions by Pathway' does not net blast furnace capture retrofits although its comment says "after capture" -->
<!-- TODO: P2 V10: steel capture capex reads the raw CCS cost, not the learned cost -->

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, sections "Steel Energy Use and CO2 Emissions" and "Capturing Steel CO2: Capture Route and Blast Furnace Retrofits". Suggested filename: industry-steel-EnergyAndCO2.png -->

## Steel Cash Flows and Costs

### Capital Spending and Financing

New capacity and relines are paid for in the year they happen. 'New Industrial Equipment Capital Cost' for iron and steel is the generic cost for the nonprocess end uses plus 'New Steel Production Capacity by Pathway' times 'Steel Pathway Capital Cost per Unit Annual Capacity after RnD', plus 'Steel Capacity Relined by Pathway' times 'Steel Reline Capital Cost per Unit Annual Capacity after RnD'. The booking is gross of subsidies. 'SPCC' and 'SRCC' are the greenfield and reline capital cost inputs; the R&D lever reduces both, and capture equipment capital is added for pathways with capture.

The financed share of capital ('SoICETAF Share of Industry Capital Expenditures That Are Financed' for iron and steel) is repaid over the repayment period set for financed industrial capital. The code reads this repayment period at the `heat above 1000 C` element. 'Annual Financing Repayment for Newly Purchased Steel Pathway Equipment' is the annuity factor times capital, times the financed share. The ladder has the same shape as the generic equipment financing ladder: 'Last Year Financing Repayments for Steel Pathway Equipment' is a stock that adds the new annual repayment and drops repayments expiring after the repayment period ('Annual Steel Pathway Equipment Financing Repayments Expiring After Repayment Period'). The ladder is added to iron and steel's 'This Year Financing Repayments for Industrial Equipment'. A twin ladder at the unsubsidized rate ('... at Unsubsidized Rate') is kept so the interest-rate subsidy value can be computed.

'Steel Pathway Financing Annuity Factor' uses the industry's financing interest rate and is deliberately not taken from the generic fuel-by-process annuity factor. That generic factor carries the generic clean-equipment cost-of-capital lever, which would subsidize all steel capital including coal blast furnace relines. Instead, 'Steel Pathway Financing Annuity Factor by Pathway' applies the clean-steel cost-of-capital lever only to pathways that qualify ('Steel Pathway Financing Interest Rate'), and the difference from the base factor times each pathway's capital is added to the repayment.

### Cash Flows Booked Elsewhere

The module's physical results feed the Industry cash flow chains in these ways:

* **Fuel spending, fuel taxes, carbon tax, and electricity and hydrogen purchases** come from steel's fuel use in the generic chains (see [Industry & Agriculture Sector (cash flow)](industry-ag-cash)).
* **Capital spending and financing** are described above.
* **Pathway investment subsidies.** 'Steel Pathway Investment Subsidy Amount Paid' is the pathway's capital subsidy rate times capital after R&D times new capacity, summed over pathways. Relines are not subsidized. 'Change in Steel Pathway Investment Subsidies Paid' is the policy value less the BAU value. It enters 'Industry Sector Change in Government Subsidy Payments by ISIC Code' and 'Industry Sector Change in Government Subsidy Amount Paid'.
* **Production support payments** ('Steel Production Support Payments by ISIC Code'): the change from BAU in the clean heat production subsidy (which is production times 'Steel Pathway Clean Heat Production Subsidy per Ton' times 'Steel Energy Intensity Multiplier by Pathway'), CCfD payments, low carbon production credit payments, and the government's share of the procurement premium. They enter the same subsidy variables and 'Change in Government Cash Flow by Cash Flow Type'.
* **Procurement premium paid by buyers.** 'Low Carbon Steel Procurement Premium Paid by Buyers' is a miscellaneous expenditure, and a revenue to the steel industry. 'Clean Production Premium Paid by Buying Industry' allocates it to buying industries using the end-use shares, and 'Clean Production Premium Received by Industry' credits it to the producing industry. 'Net Clean Production Premium Cost by Industry' (paid less received) enters 'Direct Change in Expenditures by Industry Without Most Production Effects'. The premium pays for the clean production cost gap, so it is credited in the unit-cost price signal to avoid passing the gap to every buyer through price and charging it again to the committed buyers. Steel not matched to a buying industry (power plants and other markets) is not allocated.
* **Carbon price rebates from output-based allocation** enter 'Industry Sector Carbon Tax Rebate from Free Allocation'.
* **Border fee revenue** enters 'Change in Total Border Charge Receipts', 'Industry Sector Change in Miscellaneous Expenditures by Entity', and the industry tax revenue totals.
* **Unit cost change.** 'Change in New Industrial Equipment Capital Costs due to Change in Cost per Unit Output' for iron and steel multiplies 'Total Steel Demand' by the change in capital cost per ton of steel from BAU. It excludes the volume component, which is booked in 'Direct Change in Expenditures by Industry Without Most Production Effects'.

Iron ore, pellet, and scrap purchases and other non-energy operating costs enter the pathway choice only. Like iron ore purchases in the generic industry chain, they are not booked as cash flows.

<!-- TODO: P2 M3: border fees and the steel buyer premium are missing from the ISIC expenditure ledger — prose changes if the equation is corrected -->
<!-- TODO: P2 S3: capital recovery factors return 0 at a zero interest rate (written as ZIDZ); unreachable from the web app -->

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, sections "Financing Steel Capital Expenditures" and "Government Support Payments for Steel". Suggested filename: industry-steel-CashFlows.png -->

### Rebating the Carbon Price by Output-Based Allocation

Where the free allocation share for iron and steel is above zero, the module rebates part of the carbon tax using per-ton benchmarks. 'SABI Steel Allocation Benchmark Intensity' gives benchmark allowances per ton for each pathway. 'Steel Benchmark Allowances for Output Based Allocation' is benchmark intensity times production. 'Steel Taxed CO2 for Output Based Allocation' is 'Steel Process CO2 Emissions' (left out if the carbon tax exempts process emissions) plus 'Steel Combustion CO2 Emissions', each less the CO<sub>2</sub> captured of that type. It counts only if 'Industry Pollutants Taxed by Carbon Pricing' marks CO<sub>2</sub> from iron and steel as a taxed pollutant. Both emissions variables include the energy intensity multiplier. 'Steel Carbon Tax Rebate from Output Based Allocation' is the free allocation share times the smaller of the benchmark allowances and the taxed CO<sub>2</sub>, times the carbon tax rate and the fraction of iron and steel subject to the carbon tax. The rebate only lowers the industry's tax bill and the government's revenue. The pathway choices keep the full carbon price (times 'Marginal Carbon Price Factor for Steel'), and 'Steel Free Allocation Value per Ton by Pathway' enters the operating cost, since permits are earned per ton produced and lost when a plant closes. The generic free allocation acts on iron and steel emissions outside the module's taxed CO<sub>2</sub> ('Industry Emissions Eligible for General Free Allocation').

<!-- SCREENSHOT NEEDED: View "Industry - Steel" in EPS.mdl 5.0.0, section "Rebating the Carbon Price by Output Based Allocation". Suggested filename: industry-steel-OutputBasedAllocation.png -->

## Policy Levers Acting on Steel

The steel module has its own policy levers on the Policy Control Center. Most levers have a "This Year" variable on the Policy Implementation Schedule view (lever times the selected implementation schedule), and the module reads the "This Year" values; the contract and credit durations, the switches, the government premium share and 'Marginal Carbon Price Factor for Steel' are used as set. Several levers act on the pathway choice by changing costs or floors; others change the stocks and timing of capacity. The sections below explain what each lever changes inside the module. The Policy Design Guide pages describe how to use them.

| Lever | Acts through | Mechanism |
| --- | --- | --- |
| 'Perc Subsidy for Steel Pathway Capital Cost' (by pathway) | 'Steel Pathway Capital Subsidy Rate' | Lowers capital in the levelized cost used for the choice; government pays rate times capital on new capacity. |
| 'Perc Decrease in Cost of Capital for Clean Steel Pathway Capital' | 'Steel Pathway Cost of Capital', 'Steel Pathway Financing Interest Rate' | Lowers the discount rate and the financing rate for pathways that qualify. |
| 'RnD Steel Pathway Capital Cost Perc Reduction' (by pathway) | 'SPCC' and 'SRCC' capital costs | Lowers greenfield and reline capital. |
| 'Minimum Share of New Steel Capacity by Pathway' | 'Steel Capacity Share Floor by Pathway' | Mandates a share of new capacity. |
| 'Steel CO2 Intensity Standard' | 'Steel Intensity Standard Share Floor by Pathway' | Floors new capacity so that the fleet meets the standard. |
| 'Steel CCfD Strike Price', 'Steel CCfD Contract Length', 'Boolean Steel CCfD Is Two Sided' | 'Steel CCfD Payment per Ton by Pathway' | Pays per ton abated against a carbon price. |
| 'Low Carbon Steel Production Tax Credit', 'Low Carbon Steel Credit Duration' | 'Low Carbon Steel Credit Levelized Cost Reduction per Ton by Pathway' | Pays a per-ton credit for a fixed period. |
| 'Fraction of Steel Demand Purchased under Low Carbon Procurement', 'Share of Low Carbon Steel Premium Paid by Government', 'Boolean Steel Procurement Threshold Relative to Fleet' | 'Low Carbon Steel Procurement Committed Volume' | Commits buyers to low-carbon steel, who pay (or the government pays) the cost gap. |
| 'Fraction of Steel Pathway Relines and New Builds Barred' (by pathway) | 'Steel Reline Share at Decision', 'Steel Pathway Shareweight after Moratorium' | Bars relining and new building. |
| 'Fraction of Below Standard Steel Capacity Forced to Decide Each Year' | 'Below Standard Steel Capacity Forced to Decide by Pathway' | Forces below-standard capacity to a reline decision. |
| 'Percent Improvement in Relined Furnace Energy Intensity' | 'Steel Energy Intensity Multiplier by Pathway' | Lowers the energy of capacity relined while the lever is on. |
| 'Steel Capacity Replacement Ratio' | 'Additional Preexisting Steel Capacity Retired for Capacity Replacement' | Retires extra preexisting capacity when new capacity is built. |
| 'Fraction of Fossil Furnace Energy Shifted' | 'Furnace Energy Shifted per Ton by Pathway Destination and Fuel' | Injects natural gas, hydrogen, or biomass into blast furnaces. |
| 'Perc Change in Steel Scrap Supply', 'Perc Reduction in Maximum Scrap Imports' | 'Scrap EAF New Capacity Headroom', scrap supply variables | Scales scrap supply. |
| 'Additional Steel Converter Scrap Share' | 'Steel Converter Scrap Share by Pathway' | Adds scrap to the converter charge on the two blast furnace routes, in place of hot metal. |
| 'Marginal Carbon Price Factor for Steel' | 'Steel Carbon Price Faced by Pathways', operating cost | Discounts the carbon price seen by the pathway choice. |

The next subsections give the details. The border fee lever (a pollution fee on imported steel) is described under "Net Imports and the Trade Response" and is described on the [Border Fees and Tariffs](border-fees-and-tariffs) policy page.

### Capital Subsidy, Cost of Capital, and R&D

'Steel Pathway Capital Subsidy Rate' is the sum of the BAU subsidy input ('BSPCS BAU Steel Pathway Capital Subsidy'), the lever ('Perc Subsidy for Steel Pathway Capital Cost This Year'), and the clean heat investment credit rate for the pathway, capped at 1. The clean heat credit is the generic clean-industrial-heat investment credit. It applies to pathways whose main fuel ('Steel Pathway Main Fuel Flag') is a type that qualifies for the credit ('Steel Pathway Clean Heat Investment Credit Qualification'). Hydrogen DRI does not qualify, because its hydrogen is booked on the plain hydrogen fuel element that the qualification input does not list. The subsidy lowers capital cost in the levelized cost (pathway choice only). Booked capital stays gross, and the government pays the subsidy separately (see "Cash Flows").

The cost-of-capital lever reduces the weighted average cost of capital and the financing interest rate by the lever fraction, for pathways with 'Steel Pathway Qualifies for Clean Capital Support' equal to 1 (in the model, every pathway except traditional BF BOF and natural gas DRI). The lever sits outside the generic clean-equipment cost-of-capital lever by design.

The R&D lever reduces greenfield and reline capital costs per ton for the pathway by the lever fraction. It does not reduce capture equipment capital.

### Pathway Mandate and Carbon Intensity Standard

The mandate lever sets a floor on the share of new capacity for each pathway. The floor applies to new capacity only, not to the preexisting fleet.

The intensity standard lever sets a ceiling on the fleet's CO<sub>2</sub> per ton. 'Steel CO2 Intensity Standard This Year' moves from 'Start Year Steel Fleet CO2 Intensity' to the standard following the implementation schedule. A pathway qualifies if its total direct intensity is below the standard. 'Steel Intensity Standard Required Share of New Capacity' is the share of new capacity that must go to the cheapest qualifying pathway so that last year's fleet intensity (for existing production) combined with this year's builds meets the standard. It is zero if the standard is met by the cost-driven mix or if no capacity is needed. The floor goes to the pathway or pathways within one thousandth of a dollar of the cheapest qualifying cost. The rule is myopic (one year at a time).

<!-- TODO: P2 item 29 (steel levers): the intensity standard assigns its whole floor to the single cheapest qualifying pathway, which can crowd out other qualifying clean routes (at 0.5 t/t scrap EAF displaces hydrogen DRI and the electrolysis routes) — prose changes if the design is revised -->

### Carbon Contract for Difference

The CCfD pays producers per ton of CO<sub>2</sub> abated relative to a reference. 'Steel CCfD Reference CO2 Intensity per Ton' is the total direct intensity of the traditional BF BOF route. 'Steel CCfD Abatement per Ton by Pathway' is the reference minus the pathway's direct intensity, if positive, for pathways with 'Steel Pathway Qualifies for CCfD' equal to 1 (ore-based pathways other than traditional BF BOF in the model's default flags; scrap EAF is excluded so the cheapest route does not collect payments for business as usual). 'Steel CCfD Payment per Ton by Pathway' is abatement per ton times the strike price less the carbon price the pathway faces ('Steel Carbon Price Faced by Pathways'). By default the payment cannot go negative. If 'Boolean Steel CCfD Is Two Sided' is 1, producers pay back when the carbon price exceeds the strike.

New capacity enters a contract in the year it is built ('Steel Capacity Entering CCfD Contract by Pathway') and leaves after 'Steel CCfD Contract Length' years (a stock, 'Steel Capacity under CCfD Contract by Pathway'). 'Steel CCfD Payments' is contracted production times the payment per ton. For the pathway choice, 'Steel CCfD Levelized Cost Reduction per Ton by Pathway' discounts the payment at the pathway cost of capital, over the contract length as a fraction of the asset life, so a time-limited payment counts at its present value.

'Steel CCfD Strike Price' is entered in the region's output currency per metric ton of CO<sub>2</sub>e, and 'Steel CCfD Strike Price This Year' converts it to model dollars with 'OCCF Dollars per Small Output Currency Unit'.

<!-- TODO: G34: 'Steel CCfD Payment per Ton by Pathway' uses this year's strike price for all contracted capacity, so a strike price that changes over time changes the payment on contracts signed earlier; the cement CCfD pays the average strike of the cohorts under contract -->

### Low Carbon Production Tax Credit

'Low Carbon Steel Production Tax Credit This Year' pays a per-ton credit for 'Low Carbon Steel Credit Duration' years to capacity placed in service while the credit is above zero ('Steel Capacity Entering Credit Period by Pathway', 'Steel Capacity in Credit Period by Pathway'). A pathway qualifies if its total direct CO<sub>2</sub> intensity is at or below a threshold that slides with the pathway's scrap share ('Steel Pathway Scrap Share': the converter scrap share for the two blast furnace routes, 1 for scrap EAF, 0 for the others), from 'LCST Low Carbon Steel Credit Intensity Threshold' at no scrap to the threshold at all scrap. The sliding scale keeps the scrap route, which has low direct emissions, from collecting the credit for business as usual. The levelized cost reduction for the choice discounts the credit over its duration relative to the asset life ('Low Carbon Steel Credit Levelized Cost Reduction per Ton by Pathway').

'Low Carbon Steel Production Tax Credit' is entered in the region's output currency per metric ton of steel, and 'Low Carbon Steel Production Tax Credit This Year' converts it to model dollars with 'OCCF Dollars per Small Output Currency Unit'.

### Low Carbon Procurement

'Fraction of Steel Demand Purchased under Low Carbon Procurement This Year' times total demand is the committed volume. A pathway qualifies if its direct CO<sub>2</sub> per ton is at most 'LSPTS Low Carbon Steel Procurement Threshold as Share of Start Year Fleet CO2 Intensity' times the start-year fleet intensity (the default, modeled on Buy Clean limits), or, if 'Boolean Steel Procurement Threshold Relative to Fleet' is 0, below the IEA-based sliding scale ('LSPT Low Carbon Steel Procurement Intensity Threshold'). The test uses direct CO<sub>2</sub> only, though product declarations in practice include electricity and upstream emissions.

The committed volume is served first (see "Producing Steel"). The premium per ton ('Low Carbon Steel Procurement Premium per Ton by Pathway') is the pathway's levelized cost before clean production support less the minimum eligible cost on the same basis, if positive, for qualifying pathways. 'Low Carbon Steel Procurement Coverage' is the committed volume relative to last year's low-carbon production (capped at 1), and 'Low Carbon Steel Procurement Premium Paid' is coverage times premium times production. The share set by 'Share of Low Carbon Steel Premium Paid by Government' goes to the government and the rest to buyers. If the commitment exceeds last year's low-carbon production, the shortfall raises the capacity need ('Steel Capacity Need with Procurement'). 'Low Carbon Steel Procurement Required Share of New Capacity' is the shortfall as a share of that need. The floor goes to the cheapest qualifying pathway that is open this year. The commitment builds clean plants, and blast furnaces give way as described under "Retirement and Replacement".

### Reline Moratorium and Furnace Standard

The reline moratorium ('Fraction of Steel Pathway Relines and New Builds Barred') does two things for the pathway. It caps the reline share ('Steel Reline Share at Decision' cannot exceed one minus the barred fraction this year). It also cuts the pathway's new-build shareweight ('Steel Pathway Shareweight after Moratorium'). Both are needed. If only relines were barred, greenfield capacity of the same pathway could still be built through the logit. It is the only lever that stops furnaces from relining. The intensity standard and mandate act on new capacity only. Other levers retire furnaces indirectly: the capacity replacement ratio retires preexisting capacity as new capacity is built, and procurement commitments larger than the capacity need build clean plants that blast furnaces give way to. A pathway barred in full is not the reference in 'Minimum Eligible Steel Pathway Cost per Ton'.

The furnace performance standard works through timing. Input 'SSBS Steel Share of Start Year Capacity Below Standard' sets how much start-year capacity is below the standard for each pathway ('Below Standard Preexisting Steel Capacity Not Yet Decided'). The lever 'Fraction of Below Standard Steel Capacity Forced to Decide Each Year' brings that fraction of the undecided stock to a reline decision each year ('Below Standard Steel Capacity Forced to Decide by Pathway'), earlier than the schedule would. The below-standard capacity that reaches its scheduled decision ('Below Standard Steel Capacity Reaching Scheduled Decision by Pathway') is drawn from the same stock net of this year's forced decisions, so the stock cannot be counted twice or go negative. The outcome of the decision remains cost-driven. In the U.S. input data the below-standard shares are zero. The standard was modeled on China and India standards, which have no U.S. counterpart.

'Percent Improvement in Relined Furnace Energy Intensity' is the companion lever, with its own implementation schedule. It lowers energy and CO<sub>2</sub> by the lever fraction for capacity relined while it is on ('Steel Capacity Relined Under Standard This Year by Pathway', the stock 'Preexisting Steel Capacity Relined Under Standard by Pathway', and 'Steel Energy Intensity Multiplier by Pathway'). Relines count toward the stock in any year the lever is above zero (only the part of the preexisting capacity not already counted), and the stock shrinks in proportion to preexisting retirements. The multiplier applies the current lever value to the whole stock. It also lowers the continuation cost of relining.

### Capacity Replacement Ratio and Scrap Supply

'Steel Capacity Replacement Ratio' (at least 1) retires extra preexisting capacity in proportion to new capacity. It models policies that require old plants to close when new ones open, such as capacity swap rules.

The scrap supply lever scales the base-price domestic supply and the domestic maximum. The scrap import lever scales the import maximum. The scrap supply only matters through two channels: the cap on new scrap EAF capacity, and the scrap price, which rises above the base price only when last year's scrap use exceeded base-price domestic scrap plus the import maximum. A setting does nothing when neither binds. Whether they bind depends on the region's scrap data. <!-- TODO: verify: in U.S. runs made on develop bf9a28e2 plus the converter lever (after the P1 and P2 fixes, before the units fixes and the later lever builds), the scrap price multiplier stayed at 1 and scrap imports at 0 in every run, including the converter scrap lever at its 30 percent ceiling, which suggests the supply levers do nothing in the U.S. input data; not re-run on 9858f25e. Restate as an input data fact once confirmed -->

### Converter Scrap Share

'Additional Steel Converter Scrap Share' raises the scrap share of the converter's metal charge on the two blast furnace routes, up to the region's ceiling. The mechanism is described under "Scrap in the Converter". It draws the extra scrap from the same supply as the scrap EAF route, so it can raise the scrap price and leave less room for new scrap furnace capacity. It can stand for recycled-content rules or incentives aimed at existing blast furnace mills. Its cost is not counted beyond the change in the route's operating cost: equipment changes and scrap collection programs are not modeled.

### Marginal Carbon Price Factor and Fuel Shift

'Marginal Carbon Price Factor for Steel' (default 1) scales the carbon price that the pathway choice sees. One represents a carbon tax or a trading system with output-based allocation, where the marginal signal survives free allocation. A smaller value represents rules where the marginal price is weakened. The factor applies to the policy case only.

The furnace fuel shift lever is described under "Shifting Blast Furnace Fuels".

### Levers Defined Elsewhere That Act on Steel

Several generic levers act on iron and steel through other variables: the carbon tax (through fuel costs, the process carbon tax rate, and the free allocation share), material efficiency and nonenergy product demand reductions (through the demand multipliers), Buy In-Region Products (through trade and the steel buy in-region multiplier), waste heat recovery and process efficiency measures (through the splice upstream of their multipliers), clean industrial heat investment and production credits, CCS subsidies, and the industrial hydrogen low-carbon requirements. The generic fuel switching, equipment efficiency standards, early retirement, and thermal battery levers do not act on steel's process end uses, because the module's pathway choice and its capacity decisions take their place. <!-- TODO: verify against the 5.0 .mdl before publishing: each generic lever disposition above is taken from the design memo (Steel_1b_Carveout_Memo.md, table of lever dispositions) and equation comments; spot-checked: 'Thermal Battery Choice Weight' is zero for iron and steel 241 per its comment -->

## How Steel Connects to the Rest of the Industry Sector

The module replaces the generic treatment for iron and steel's process end uses, and the generic chains still compute everything the module does not. Specifically:

**What the module replaces for iron and steel**

* Process energy by fuel (spliced in 'Industrial Equipment Energy Use by Fuel Type and Process before Waste Heat Recovery' and its BAU twin).
* Feedstock use (spliced in 'Industrial Fuel Use for Non Energy Purposes' and its BAU twin).
* Process CO<sub>2</sub> ('Process Emissions before CCS' and its BAU twin, for CO<sub>2</sub> only).
* Production change ('Percent Change in Production due to Policies' for iron and steel is 'Total Steel Demand' over 'BAU Total Steel Demand' minus one, instead of the dollar-based result).
* Import share shift ('Percent of Purchases of Domestically Produced Goods Shifted to Purchases of Imports').
* New equipment capital, financing repayments, subsidies, and capture of CO<sub>2</sub> (the iron and steel branches of the variables named in "Cash Flows" and "Carbon Capture").
* Free allocation for the module's taxed CO<sub>2</sub> ('Module Free Allocation Benchmark Allowances', 'Industry Sector Carbon Tax Rebate from Free Allocation').
* Thermal battery entry (the generic 'Thermal Battery Choice Weight' is zero for iron and steel).

**What still flows through the generic machinery**

* Nonprocess energy use (facility HVAC, lighting, and other nonprocess), with all the generic levers.
* Non-CO<sub>2</sub> process pollutants, from the BAU process emissions input.
* Fuel prices, fuel spending, fuel taxes, the carbon tax on fuel, energy-related emissions factors, and electricity and hydrogen demand. These are computed from steel's fuel use like any other industry's.
* Waste heat recovery and process efficiency measures, which act on the module's energy at the splice.
* Dollar-based industry output, cash flows by entity, the IO model, and jobs. These take iron and steel's import share shift from the module; the module's production change ('Percent Change in Production due to Policies') feeds the unit-cost and process-emissions calculations, not the dollar output change.
* The generic free allocation, for iron and steel emissions outside the module's taxed CO<sub>2</sub>.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing the iron and steel branches of 'Industrial Equipment Energy Use by Fuel Type and Process before Waste Heat Recovery', 'Industrial Fuel Use for Non Energy Purposes', 'Process Emissions before CCS' and 'Percent Change in Production due to Policies'. Suggested filename: industry-steel-IndustryMainSplice.png -->

## The BAU Twin

As elsewhere in the model, every variable the policies affect has a BAU twin (names begin with 'BAU '). The "BAU" bands of the Industry - Steel view repeat the pathway choice, capacity decisions, production, scrap pricing, energy, emissions, and capture, driven by BAU demand and BAU costs. The BAU copies read the unshifted energy intensity input and the BAU subsidy input, and they ignore the policy levers. At default settings the policy and BAU chains see the same inputs, so steel's "change" variables are zero.

## Input Data

The inputs are in `InputData/indst/_steel`, one folder per variable. Source information below comes from the About tab of each workbook. Workbooks marked as DRAFT in their units line should be verified against primary sources before the values are used for published analysis.

| Variable | What it holds | Source (as listed in the About tab) |
| --- | --- | --- |
| 'SYSPbP Start Year Steel Production by Pathway' | Production on each pathway in the start year | Global Energy Monitor (GEM), Global Iron and Steel Tracker, June 2026 V1; coverage partial, reconciled to USGS totals. |
| 'SYSCU Start Year Steel Capacity Utilization' | Utilization of nameplate capacity | American Iron and Steel Institute (AISI), industry data, average of 2024 and 2025 capability utilization (retrieved through a search summary; marked for verification); USGS Mineral Commodity Summaries 2026 capacity as a cross-check. |
| 'SPRS Steel Preexisting Capacity Reline Decision Schedule' | Capacity reaching a reline-or-replace decision each year | GEM Global Iron and Steel Tracker, June 2026 V1 (unit-level relining history and announced relines). |
| 'SPAL Steel Pathway Asset Life' | Asset life of a site, across campaigns | GEM Global Iron and Steel Tracker, June 2026 V1. |
| 'SPPL Steel Pathway Plant Lifetime' | Campaign (reline cycle) length | Condensed research synthesis in `Steel_Breakout_Research_Notes.md` and GEM June 2026 V1; placeholder lifetimes for some routes. |
| 'SPSW Steel Pathway Shareweight' | Entry gates by pathway and year | Condensed research synthesis (company announcements, e.g. Stegra's Boden plant); placeholder ramps. |
| 'SRSW Steel Reline Shareweight' | Reline stickiness weight | Calibrated to the EIA AEO 2026 Industrial Demand Module blast furnace production path (file supplied by EIA, 2026-10-30), with reline timing from GEM. |
| 'PMLE Production Pathway Logit Exponent' | Pathway choice exponent | Joint Global Change Research Institute (PNNL), GCAM v9.1, `iron_steel.xml` (between-route exponent). |
| 'SEIbPaF Steel Energy Intensity by Pathway and Fuel' | Energy per ton by pathway and fuel | IEA Iron and Steel Technology Roadmap; Mission Possible Partnership; Midrex Technologies; Vogl, Åhman and Nilsson (2018), Journal of Cleaner Production 203 (https://doi.org/10.1016/j.jclepro.2018.08.279). Levels calibrated to U.S. start-year fuel use (EIA AEO 2026 iron and steel fuel use; EIA 2022 Manufacturing Energy Consumption Survey, Table 5.2, for the process shares). The hydrogen DRI hydrogen use is 51 kg per ton (Vogl et al.) times the model's hydrogen heat content. |
| 'SHMESbF Steel Hot Metal Energy Share by Fuel' (in the SEIbPaF workbook) | Share of each fuel's energy per ton on the blast furnace routes that goes to making hot metal | Derived in the SEIbPaF workbook from its calibration adjustments: all of the coal, about 25 percent of the natural gas and about 39 percent of the electricity. |
| 'SCMCpT', 'SMCSS', 'SBCSS', 'SCECpTS' (folder 'SCS') | Metal charge per ton of steel in the converter; ceiling on the converter scrap share; scrap share the converter's own heat can melt; coal per ton of scrap past that share | Metal charge: one over a melt yield of 0.915, the midpoint of the 0.90-0.93 range in the SSCT workbook (also used by SIFIbP). Ceiling: World Steel Association, Steel Facts (June 2026 update), pp. 16-17. Balanced share and heat balance: Madhavan, Brooks, Rhamdhani and Bordignon (2022), Metals 12(5): 797 (doi 10.3390/met12050797), with the heat content of iron from the NIST Chemistry WebBook (SRD 69) and the carbon content of coal from U.S. EPA 40 CFR Part 98, Subpart C, Table C-1. |
| 'SBEIT Steel BAU Energy Intensity Improvement Rate' | Annual BAU intensity decline by pathway and fuel | U.S. DOE Advanced Manufacturing Office, Bandwidth Study on Energy Use and Potential Energy Saving Opportunities in U.S. Iron and Steel Manufacturing (2015); EIA AEO 2025 Industrial Demand Module documentation. |
| 'SNFPC Steel Non Fuel Process CO2 per Ton by Pathway' | Non-fuel process CO<sub>2</sub> per ton | Center for Global Sustainability, University of Maryland (Hedger et al.), Greenhouse Gas Inventory and Analysis for the United States: 1990-2024 (2026), doi 10.13016/g1xw-qftw; U.S. EPA, Inventory of U.S. Greenhouse Gas Emissions and Sinks 1990-2022, section 4.18. |
| 'SIFIbP Steel Iron Feed Intensity by Pathway' | Ore, pellets and scrap per ton of steel | International Council on Clean Transportation (ICCT), Estimating green steel production costs in the United States, Working Paper 634 (2026), Table A1. https://theicct.org/wp-content/uploads/2026/08/ID-634-US-green-steel-working-paper-letter-70177-v4.pdf |
| 'SIFP Steel Iron Feed Price' | Prices of ore, pellets and scrap | USGS Mineral Commodity Summaries 2026, Iron Ore (https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-iron-ore.pdf). |
| 'SPOC Steel Pathway Other Operating Cost per Ton' | Non-energy, non-iron operating cost | ICCT Working Paper 634 (2026); Institute for Energy Economics and Financial Analysis (IEEFA), Electrifying ironmaking: The potential of direct electrolysis for iron ore (Basirat, 2026), using the BloombergNEF Steel Production Valuation Model; Jaramillo et al. (NBER) for the capture add-on. |
| 'SPCC Steel Pathway Capital Cost per Unit Annual Capacity' | Greenfield capital cost | IEA Iron and Steel Technology Roadmap (2020); ArcelorMittal Dofasco announcement; Steelonthenet (Gent project); DIW Berlin Discussion Paper 2082; Jaramillo et al. (NBER conference paper); other company announcements listed in the About tab. |
| 'SRCC Steel Reline Capital Cost per Unit Annual Capacity' | Reline capital cost | IEA Iron and Steel Technology Roadmap (2020); Cleveland-Cliffs Middletown Works announcement (August 2026). |
| 'BSPCS BAU Steel Pathway Capital Subsidy' | BAU capital subsidy by pathway and year | U.S. DOE Office of Clean Energy Demonstrations, Industrial Demonstrations Program selections (March 2024); Canada Revenue Agency, CCUS investment tax credit rates. Zero in the U.S. input data. |
| 'SCSoMC Steel Capture Share of Mill CO2' | Share of mill CO<sub>2</sub> removed by capture | National Energy Technology Laboratory, Cost of Capturing CO2 from Industrial Sources, DOE/NETL-2023/3907 (2023), section 6.3. |
| 'SCRSbVoC Steel CCS Retrofit Share by Value of Capture' | Retrofit share as a function of value of capture | Stored in `InputData/ccs/CECRCbI` (export tab SCRSbVoC of the generic industry CCS retrofit workbook): share of U.S. blast furnace capacity whose capture cost, excluding energy and transport and storage, is at or below each value. National Energy Technology Laboratory, Cost of Capturing CO2 from Industrial Sources, DOE/NETL-2023/3907 (2023), and its Industrial Carbon Capture Retrofit Database; U.S. EPA Facility Level Information on Greenhouse Gases Tool (FLIGHT), 2023; Global Energy Monitor, Global Iron and Steel Tracker (plant capacities). |
| 'SSBS Steel Share of Start Year Capacity Below Standard' | Below-standard share by pathway | China NDRC energy-efficiency benchmark and baseline levels for key energy-intensive industries (2021 edition); India Ministry of Steel, Perform, Achieve and Trade scheme. Zero in the U.S. input data. |
| 'SFIS Steel Furnace Injectable Fuel Share' | Share of each fuel an injection can replace | thyssenkrupp Steel press release "World first in Duisburg" (11 November 2019), plus the workbook's derivation. |
| 'SFFSR Steel Furnace Fuel Shift Recipient Fractions' | Division of shifted energy among destinations | Mission Possible Partnership, Net-Zero Steel Sector Transition Strategy (2021), technical appendix Table 1; conference abstract, University of Wollongong Research Online (2021). |
| 'SABI Steel Allocation Benchmark Intensity' | Free-allocation benchmark by pathway | European Commission Implementing Regulation (EU) 2021/447 for 2021-2025 (https://eur-lex.europa.eu/eli/reg_impl/2021/447/oj) and Implementing Regulation (EU) 2026/1412 for 2026-2030 (https://eur-lex.europa.eu/eli/reg_impl/2026/1412/oj); Government of Canada Output-Based Pricing System Regulations (SOR/2019-266), Schedule 1. |
| 'LCST Low Carbon Steel Credit Intensity Threshold' | Credit threshold, sliding with scrap share | IEA, Definitions for near-zero and low-emissions steel and cement (2024). |
| 'LSPT Low Carbon Steel Procurement Intensity Threshold' | Procurement threshold (IEA form) | IEA (2024), as above; California Department of General Services, Buy Clean California Act (2025). |
| 'LSPTS Low Carbon Steel Procurement Threshold as Share of Start Year Fleet CO2 Intensity' | Procurement threshold relative to the fleet | U.S. General Services Administration, Interim IRA Low Embodied Carbon Material Requirements (May 16, 2023), steel table. |
| 'SCRU Steel Capacity Closure Response to Utilization' | Closure response to low utilization | Board of Governors of the Federal Reserve System via FRED, G.17 industrial capacity, iron and steel products (CAPG3311A2S), downloaded 13 November 2026. |
| 'BFoSDMbNI BAU Fraction of Steel Demand Met by Net Imports' | BAU net import share | USGS Mineral Commodity Summaries 2026, Iron and Steel (https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-iron-steel.pdf). |
| 'SIDP Steel Import Delivered Price' | Import price | UN Comtrade (U.S. imports of steel mill products, HS 7206-7229 and 7301-7306), accessed 2026-10-17. |
| 'SIEI Steel Import CO2 Intensity' | CO<sub>2</sub> per ton of imported steel | UN Comtrade imports by origin, 2024-2025 (accessed 2026-10-17), combined with origin-country intensities: Climate TRACE country emissions (API v6, iron and steel CO<sub>2</sub>, 2022-2024) combined with World Steel Association crude steel production by country (2023-2024). |
| 'SITR Steel Import Substitution Elasticity' and 'SITR Steel Import Share Adjustment Time' | Trade response | U.S. International Trade Commission, Economic Impact of Section 232 and 301 Tariffs on U.S. Industries, Pub. 5405, Appendix F, Table F.4 (2023) for the elasticity; the adjustment time is chosen from the import penetration data in Appendix E of the same publication (Tables E.16 and E.18). <!-- TODO: P1 N15 notes the elasticity value 1.49 may be back-solved rather than read from the table; the About tab says it is the Table F.4 point estimate — reconcile with P1 --> |
| 'SSoIO Steel Share of Industry 241 Output' | Share of the category covered by the module | U.S. Bureau of Labor Statistics industry productivity output for NAICS 3311 and 3312, via FRED (2023 values). |
| 'SSfS' folder: 'DSSfSaBP', 'MDSSfS', 'MISSfS' | Base-price domestic, maximum domestic, and maximum import scrap | USGS Mineral Commodity Summaries 2026, Iron and Steel Scrap (https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-iron-steel-scrap.pdf); USGS Open-File Report 01-224 (Fenton, 2001) as a check. |
| 'SoSRfSP Share of Steel Recovered from Scrapped Products' (folder 'REM') | Share of the steel in scrapped products that becomes scrap supply (0.9025 in the U.S. data) | The remanufacturing workbook's About tab: 95 percent of scrapped products entering recycling times 95 percent of their metal recovered, taken from Argonne National Laboratory, End-of-Life Vehicle Recycling: State of the Art of Resource Recovery from Shredder Residue (2010), https://publications.anl.gov/anlpubs/2011/02/69114.pdf. It applies the vehicle rate to all products, which likely overstates recovery for machinery and electronics. |
| 'SSCT Steel Scrap Charge per Ton of Scrap EAF Steel' | Scrap per ton of scrap EAF steel | USGS Minerals Yearbook, Iron and Steel Scrap tables (2021-2023) and Mineral Commodity Summaries 2026, Iron and Steel Scrap. |
| 'SSSPE Steel Scrap Supply Price Elasticity' | Scrap supply price response | Industry Commission (Australia), An Analysis of the Factors Affecting Steel Scrap Collection (Working Paper 1, 1991); Söderholm and Ekvall (2020), Mineral Economics 33. |
| 'SUbEU' folder: 'SUSbEU', 'SUSbBI', 'SpNV', 'SpMoNGC', 'SYSiNV', 'SYOaGP', 'SSOR', 'SCOAI', 'SCOUII' | End-use steel demand inputs | USGS Mineral Commodity Summaries 2026 and Minerals Yearbook (AISI shipments by market); EIA AEO 2026; Argonne National Laboratory GREET vehicle specifications (Burnham, 2012) and Gaines, Stodolsky and Cuenca (1998); NREL, Materials Used in U.S. Wind Energy Technologies (Eberle et al., 2023); EIA Form EIA-860 (2024); EIA oil and gas production series. |

A few steel parameters are constants set in the model file rather than read from input files: 'Steel Closure Cost Exponent', 'Steel Entry Cost Advantage Hurdle', 'Steel Entry Cost Advantage for Full Conversion Rate', 'Steel Maximum Conversion Rate', and 'Steel Conversion Construction Lead Time' are constants set in the model file. 'PMLE' is on the Control Settings view.

<!-- TODO: P1 notes that the steel inputs are partly DRAFT: the units lines of SPPL, SSBS and SYSPbP carry DRAFT labels, the model comment on SPSW says "DRAFT placeholder ramps", and the SYSCU units line says "verify"; keep input labels consistent with the final P1 sign-off before publishing -->

---
*This page was last updated in version 5.0.0.*
