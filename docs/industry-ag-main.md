---
title: Industry & Agriculture Sector (main)
---
## General Notes

### Included Industries

In the Energy Policy Simulator (EPS), the Industry Sector tracks emissions from the following specific industries or industry categories:

| Industry category | ISIC code(s) | U.S. model NAICS mapping |
| --- | --- | --- |
| agriculture and forestry | 01-03 | 111–113, 1151–1153 |
| coal mining | 05 | 2121 |
| oil and gas extraction | 06 | 211 |
| other mining and quarrying | 07-08 | 2122, 2123 |
| food, beverage, and tobacco | 10-12 | 311, 312 |
| textiles, apparel, and leather | 13-15 | 313, 314, 315, 316 |
| wood products | 16 | 321 |
| pulp, paper, and printing | 17-18 | 322, 323 |
| refined petroleum and coke | 19 | 324 (refining, 32411, modeled separately in AEO's LFMM) |
| chemicals | 20 | 325 |
| rubber and plastic products | 22 | 326 |
| glass and glass products | 231 | 3272 |
| cement and other nonmetallic minerals | 239 | 327 except glass (e.g. 3271, 3273, 3274, 3279) |
| iron and steel | 241 | 3311, 3312, ferrous foundries 331510 (and merchant coke ovens, 324199) |
| other metals | 242 | 3313, 3314, nonferrous foundries 331520 |
| metal products except machinery and vehicles | 25 | 332 |
| computers and electronics | 26 | 334 |
| appliances and electrical equipment | 27 | 335 |
| other machinery | 28 | 333 |
| road vehicles | 29 | part of 336 (e.g. 3361–3363) |
| nonroad vehicles | 30 | part of 336 (e.g. 3364–3366, 3369; includes motorbikes) |
| other manufacturing | 31-33 | 337, 339, and asphalt (324121, 324122, 324191) |
| energy pipelines and gas processing | 352-353 | natural-gas processing and pipeline transport (≈ 2212, 486210) |
| water and waste | 36-39 | 2213, 562 |
| construction | 41-43 | 23 |

The ISIC codes are the EPS `Industry Category` subscript identifiers used throughout the model. The NAICS codes show the approximate North American Industry Classification System correspondence for the U.S. EPS: the industry breakdown largely follows the [AEO Industrial Demand Module (IDM) categories](https://www.eia.gov/outlooks/aeo/assumptions/pdf/IDM_Assumptions.pdf) (IDM Table 1), with a few categories combined or split to align AEO energy data with the U.S. Bureau of Economic Analysis (BEA) and Bureau of Labor Statistics (BLS) economic data the EPS uses. In particular:

* **food, beverage, and tobacco**, **textiles, apparel, and leather**, and the **printing** portion of pulp/paper/printing are separated out of AEO's "Miscellaneous finished goods" category (NAICS 312–316, 323) and reallocated by economic output.
* **iron and steel** versus **other metals** splits AEO's iron-and-steel, aluminum, and "other primary metals" categories — including ferrous (331510) versus nonferrous (331520) foundries — by output shares.
* **road vehicles** versus **nonroad vehicles** splits AEO's transportation-equipment manufacturing (NAICS 336) by output shares; "nonroad vehicles" here includes motorbikes.
* **other manufacturing** is the residual of AEO's "Miscellaneous finished goods" (furniture, NAICS 337; miscellaneous, 339; asphalt, 324121/324122/324191) after the reallocations above.
* **oil and gas extraction** additionally absorbs natural-gas lease and plant fuel, while **energy pipelines and gas processing** and **water and waste** are not standalone AEO IDM manufacturing industries and are derived from other sources, so their NAICS correspondence is approximate.

Note that 'agriculture and forestry' is treated as a specific industry.  Though this industry category does include the economic activity related to forestry, it is distinct from the emissions and cash flow calculations in the Land Use, Land Use Change, and Forestry (LULUCF), which is handled on its own [LULUCF Sector](lulucf) page.

Not every industry category listed above will be used in every region depending on data availability. Where data for not all 25 industries is available, data for multiple categories may be grouped together (for example, some regions may group 'road vehicles' and 'nonroad vehicles' together into a single 'vehicles' category).

Two industry categories have dedicated modules. Iron and steel (ISIC 241) is not modeled with the generic fuel-by-process equipment structure described on this page. Its process energy, feedstock use, and process CO<sub>2</sub> come from the steel production-pathway module, which tracks tons of crude steel produced on each production pathway (see [Industry - Steel](industry-steel)). The cement part of 'cement and other nonmetallic minerals' (ISIC 239) is modeled in a cement module with its own kiln fleet, fuel use, process and combustion CO<sub>2</sub>, carbon capture and policy levers (see [Industry - Cement](industry-cement)); the rest of that category (lime, gypsum, ceramics) follows the generic structure on this page. Where this page describes calculations for category 239, they apply to that residual unless noted. The generic machinery on this page still handles the steel and cement categories' fuel prices and taxes, dollar-based output, cash flow, and jobs effects. The chemicals industry (ISIC 20) uses the generic structure with an added module for its process CO<sub>2</sub> and feedstock abatement options (see [Industry - Chemicals](industry-chemicals)).


### Types of Emissions

Two types of emissions are tracked in the Industry Sector: energy-related emissions and process emissions.  Energy-related emissions are similar to emissions from other sectors in the model; they come from the combustion of fuel to generate energy that is used to provide specific services (in this case, to manufacture industrial products).  It does not matter if the fuel is combusted to create usable heat, on-site electricity, or some other form of energy: this is considered fuel use by industry.  This means that the electricity use by industry shown in the EPS refers to electricity obtained from the grid, not electricity generated on-site using fuels, waste heat, or other means.  The one link is industrial combined heat and power (CHP).  The electricity that CHP systems make stays outside the electricity total, but when a policy changes how much CHP makes, the model adds the change in what plants buy from the grid to industry electricity use (see [Industrial Combined Heat and Power](industry-chp)).

Process emissions refer to the emissions of any of the twelve tracked pollutants that occur as a result of industry operations and which were not related to the combustion of fuel for energy.  For example, when limestone is chemically broken down as part of the cement-manufacturing process, the CO<sub>2</sub> that is released is an example of process emissions.  Similarly, when methane leaks from wells or pipes, the leaked methane is process emissions.  Sometimes a high-GWP gas is itself an industrial product, such as various hydrofluorocarbons (HFCs) that are used as solvents, fire suppressants, refrigerants, and propellants; these also count as process emissions.

Iron and steel process CO<sub>2</sub> is calculated from the feedstock carbon of each production pathway rather than read from input data (see [Industry - Steel](industry-steel)), and cement process CO<sub>2</sub> comes from the cement module (see [Industry - Cement](industry-cement)). The chemicals industry has its own detailed process emissions and feedstock module, described on the [Industry - Chemicals](industry-chemicals) page.

### Foreign Leakage

The EPS considers policies only on a regional scale.  A policy in the modeled region that lowers emissions from industry can raise emissions in other regions.  This happens when imports replace domestic goods, and when the region's exports fall and foreign producers supply the buyers who lost them.

The EPS estimates these emissions from the changes in imports and exports that the trade response calculates, multiplied by the emissions intensity of foreign production (see [Industry - Trade and Border Measures](industry-trade-and-border-measures)).  It reports them as 'Change in Foreign CO2e Emissions from Trade' and 'Total Change in Foreign CO2e Emissions from Trade'.  These emissions are not added to the region's totals, since those totals are meant to reflect only emissions from the modeled region.  The estimate does not include changes in global prices or fuel trade, which can raise or lower foreign emissions.

## Changes in Industrial Production Levels

### Changes in Imports and Production for Nonfuel Industries

The EPS reads in input data on industrial production, imports, and exports to help construct its BAU case.  However, it is important to track any policy-induced changes to these amounts, particularly for domestic production (which causes changes in domestic fuel consumption and industrial emissions).  The model allows policies to influence the level of industrial production via several mechanisms. The first mechanism works by changing nonenergy industrial production in response to changes in industry expenses due to policy. When an industry's expenses increase or decrease, it will often "pass through" those expenses to buyers, either increasing or decreasing the cost of industrial goods to reflect the new cost to produce those goods. Policy-induced changes in industrial expenses in the EPS are due to changes in spending on fuels (through policies like industrial efficiency that lead to reduced fuel consumption or policies that adjust fuel prices like a carbon or fuel tax), carbon taxes on process emissions, capital expenses due to efficiency or fuel shifting policies, implementation costs of process emissions policies, carbon capture equipment and O&M costs, and any carbon tax rebates from carbon capture and free allocation. (The carbon tax rebate on exported goods does not enter this cost signal; it acts on the export price signal described below.) Because prices respond to what it costs to make each unit of a product rather than to an industry's total spending, we express these changes as a change in unit cost relative to BAU output. For fuels, we compare fuel spending per unit of output in the policy case with fuel spending per unit of output in the BAU case, so that lower fuel spending that only reflects lower production is not treated as a price reduction. The remaining cost changes (capital, O&M, and implementation costs, carbon tax on process emissions, and other direct costs, net of carbon tax rebates and subsidies, and net of the savings that material efficiency and remanufacturing bring in purchases of intermediate inputs) are divided by BAU output. We multiply the result by the share of changes in industry expenses that is passed through to buyers ('SoCiIEPTtB Share of Change in Industry Expenses Passed Through to Buyers'), which is read in as input data.  In the U.S. EPS input data, it is 1 for every industry, to represent full passthrough of changes in expenses to buyers based on the literature. If an industry's production falls to a small fraction of its BAU level (5%), we hold its unit-cost change at the prior year's value ('This Year Change in Industry Unit Costs as Share of BAU Output with Hold at Minimum Production', which reads its own one-year delay, 'Last Year Change in Industry Unit Costs as Share of BAU Output with Hold at Minimum Production'), since per-unit costs are not meaningful at near-zero production. Because our input data on industrial output does not include value-added tax (VAT) or sales tax, we remove any VAT or sales tax from the resulting share. 

![change in passthrough costs as a share of output by ISIC code](/img/industry-ag-main-PassthroughCostsISIC.png)

![change in industry unit costs as a share of BAU output](/img/industry-ag-main-UnitCostChange.png)

We then map the changes in expenses for each ISIC code onto the relevant industry category. In general, the industry categories tracked in the EPS align directly with one of the tracked ISIC codes. However, the full list of ISIC codes is broader than the tracked industries, since ISIC codes include services such as education and human health and social work. 

![change in passthrough costs as a share of output by industry category](/img/industry-ag-main-PassthroughCostsInd.png)

Industry cost changes are measured per unit of output, as described above.  Carbon prices are part of these costs.  Carbon taxes on fuels and process emissions raise the cost signal, and rebates from carbon capture and free allocation lower it.  The carbon tax rebate on exported goods lowers the export price signal instead (see the exports section below).  We do not remove the carbon tax from the signal.  Instead, imports get their own price signal, which includes any carbon border charge, pollution border fee, tariff, and carbon price paid by foreign producers, so that domestic and imported goods compete on costs that both include carbon.  We lag the cost signal by one year, because the current year's carbon tax depends on current-year fuel use, which depends on the production change we are calculating.  We then smooth it over 'Smoothing Time for Passthrough Expense Impacts on Industrial Production' (four years by default) and remove sales tax, which gives 'Change in Passthrough Expenses as Share of Nonenergy Industry Output by Industry Category'.  The price signals, the carbon border charge, the pollution border fee, tariffs, and free allocation are described on the [Industry - Trade and Border Measures](industry-trade-and-border-measures) page.

<!-- TODO: screenshot may need replacement — the image shows the removed carbon tax effects on expenditures structure ('Carbon Tax Effects on Expenditures by Nonenergy Industries ...'); the carbon tax is no longer removed from the passthrough signal -->
![change in carbon tax levied on industrial fuels](/img/industry-ag-main-CarbonTax.png)

<!-- TODO: screenshot may need replacement — the image shows the removed carbon tax effects on expenditures structure passed through to buyers; the carbon tax is no longer removed from the passthrough signal -->
![change in carbon tax levied on industrial fuels passed through to buyers](/img/industry-ag-main-CarbonTaxPassthrough.png)

<!-- TODO: screenshot may need replacement — the image shows the removed 'Change in Passthrough Expenses ... After Carbon Tax Border Adjustment' check; the border adjustment toggle and coverage now sit on the carbon border charge structure on the Industry - Main view -->
![check for carbon tax border adjustment](/img/industry-ag-main-CBAMToggle.png)

<!-- TODO: screenshot may need replacement — the image shows the removed border adjustment coverage adjustment; the coverage now sits on the carbon border charge structure on the Industry - Main view -->
![check for carbon tax border adjustment](/img/industry-ag-main-CBAMAdj.png)

Next, we calculate the effect of the Buy In-Region Products policy.  This policy shifts the specified fraction of imported industrial output to in-region suppliers (its direct effect on output is calculated on the [Input-Output Model](io-model) sheet).  Before we calculate the effect of import substitution due to changes in price, we scale any cost increase by one minus the fraction of imports shifted in-region; cost decreases are left unchanged.  The result is 'Portion of Change in Passthrough Expenses as Share of Nonenergy Industry Output Affecting Imports and Exports', which feeds both the import and the export calculations below.

![calculating effect of buy in-region policy](/img/industry-ag-main-BuyInRegion.png)

We now apply 'IESE Import Export Substitution Elasticities,' also known as Armington elasticities.  These are set for each nonenergy industry.  They describe how strongly the ratio of imports to domestic goods changes when their relative prices change.  We divide the domestic cost signal by the import price signal and raise the result to the power of minus the elasticity ('Domestic Product Attractiveness Ratio for Imports').  We then use the ratio to recalculate the domestic share of the market, keeping that share between 0 and 100 percent.  The change in that share is 'Percent of Purchases of Domestically Produced Goods Shifted to Purchases of Imports.'  Because it works on market shares, a category with a small import share shifts less than a category with a large import share, for the same price change.  For cement and iron and steel, the shift combines the production module's own response to trade (weighted by the module's share of the category's output) with this generic response (weighted by the remainder); see [Industry - Cement](industry-cement) and [Industry - Steel](industry-steel).  We will use the shift below when calculating the total change in imports and production.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Perceived Change in Import Prices due to Border Measures', 'Domestic Product Attractiveness Ratio for Imports', 'Import Share Shift from Price Signals' and 'Percent of Purchases of Domestically Produced Goods Shifted to Purchases of Imports'. Suggested filename: industry-ag-main-ImportShareShift.png -->
<!-- TODO: screenshot may need replacement — import substitution now uses the attractiveness ratio and share-shift variables -->
![applying import export substitution elasticities](/img/industry-ag-main-IESE.png)

For our next step, we calculate the 'Weighted Average Percent Change in Cost of Goods by Industry Category.'  It weights the domestic cost signal by the domestic content share, and the import price signal ('Perceived Change in Import Prices due to Border Measures') by the import share.  Border charges and tariffs therefore reduce demand for a product through the import price, even when domestic costs have not changed.

<!-- TODO: screenshot may need replacement — the weighted average now uses the import price signal in place of the prior year's carbon tax effects -->
![weighted average change in cost of goods](/img/industry-ag-main-WghtChangeCosts.png)

We can now calculate the change in overall product demand, which will flow through to both the demand for domestically produced and imported goods.  Here, we use a separate set of elasticities that reflect the change in demand for industrial products in response to price (rather than the elasticity that reflects import substitution for domestic products to meet demand). As above, the elasticity is applied in constant-elasticity form.

![applying elasticity of demand for industrial products](/img/industry-ag-main-ElasDemand.png)

We then use this calculated change in demand along with the percent of domestically produced purchases shifted to imports to find the change in imports and the change in production.  We assume that reductions in demand affect domestic production and imports equally (meaning each is reduced by the same percentage).

![calculating change in imports and production](/img/industry-ag-main-CngImportsProd.png)

We now have the information we need to calculate the total imports of nonenergy products.  We calculated the change in imports as a share of domestic production above, so we can multiply by last year's domestic output to find the total change in imports in dollar terms.  We can also add that to BAU imports to find 'Imports of Nonenergy Products.'

![calculating change in imports](/img/industry-ag-main-Imports.png)

However, there are a few more required steps before finalizing the total change in domestic production.  First, we adjust production for macroeconomic effects from the [Input-Output Model](io-model) (see the [Macroeconomic Feedbacks page](macro-feedbacks) for a detailed discussion).  This step implements a one-year time delay to avoid circularity when adjusting demand for nonenergy products by indirect and induced economic contribution to Gross Domestic Product.  The 'BDMFL Boolean Disable Macroeconomic Feedback Loops' control setting shown below can be used for debugging purposes, but most users will not need to disable this feature and will want to include its effects.  The feedback changes physical production, and with it energy use and emissions, one year late.  The revenue that the Industry sector sends to the input-output model uses the same percent change without the feedback term ('Percent Change in Nonfuel Domestic Sales due to Policies for Revenue').  The input-output model already counts the supply-chain and household effects, so adding the feedback to revenue as well would count them twice and compound them from year to year.

![incorporating macroeconomic feedbacks](/img/industry-ag-main-MacroFeedbacks.png)

We then apply two policies that affect demand for nonenergy industrial products.  The first is the Shift to Non-Animal Products policy, which works by setting a percentage shift away from animal products and toward plant-based replacements.  This involves both a reduction in animal agriculture and an increase in other agricultural goods to replace that lost nutrition.  To account for this, we use input data on the share of the agriculture industry made up of animal products and the 'RoNEPtAPPpULA Ratio of Nutritionally Equivalent Plant to Animal Products Produced per Unit Land Area.'  This input data will vary by region, as it uses historical data on the types of animal products produced and a study that reports the opportunity food loss from production to final consumption for the five major animal product categories and their plant-based replacement diets. 

![incorporating macroeconomic feedbacks](/img/industry-ag-main-AnmlProducts.png)

The final adjustment is for the Material Efficiency, Longevity, and Re-Use policy, which has two levers (see [Material Efficiency, Longevity, and Re-Use](material-efficiency-longevity-reuse)).  The first lowers demand for an industry's products by a percentage that the user sets by industry category ('Percent Reduction in Nonenergy Nonagriculture Industry Product Demand'); we apply it on top of the production change calculated above.  The second lowers the intermediate inputs that each industry buys from other industries ('Percent Reduction in Nonenergy Intermediate Inputs from Material Efficiency').  It applies only to purchases from the supplier industries that the input data count as materials.  Part of the gross saving pays for design and engineering work, so only the rest lowers the buyer's costs.  Its effect on suppliers' output and on costs is calculated in the [Input-Output Model](io-model), and it enters here as 'Percent Change in Production due to Material Efficiency by Industry Category', the change in output divided by BAU output.  For cement, the part of that change that comes from the cement content lever is left out here, because the cement module applies it (see [Industry - Cement](industry-cement)).  The Remanufacturing policy also acts here: remanufactured products displace purchases of new products, so it changes domestic sales ('Percent Change in Domestic Sales due to Remanufacturing'), the output of supplier industries ('Percent Change in Production due to Remanufacturing Supplier Savings') and imports ('Change in Imports of Nonenergy Products due to Remanufacturing'); see [Remanufacturing](remanufacturing).  These adjustments apply to nonfuel industries; fuel industries follow fuel production, as described below.  The policy is most relevant for industries like cement and iron and steel, which provide the raw materials for a large portion of construction and have significant potential for material efficiency.

![calculating percent change in production due to policies](/img/industry-ag-main-CngProd.png)

'Percent Change in Nonfuel Domestic Sales due to Policies' collects the changes above for sales within the region (the production change after macroeconomic feedbacks, the demand reduction, and the material efficiency and remanufacturing changes).  'Percent Change in Nonfuel Production due to Policies' then weights the change in domestic sales by one minus the export share of production ('BESoP BAU Export Share of Production') and the change in exports (calculated in the next section) by the export share.  The demand and substitution responses above apply to domestic sales only, and exports respond once.  The final variable will be used later in the Industry and Agriculture - Main sheet to adjust industrial energy use and emissions in response to policy.

### Changes in Exports and Domestic Consumption for Nonfuel Industries

The same elasticities apply to exports, because a change in the price of exported goods changes foreign demand for them.  We raise one plus the domestic cost signal, less the perceived carbon tax rebate on exports, plus the perceived effect of foreign border measures, to the power of minus the elasticity ('Domestic Product Attractiveness Ratio for Exports').  We then convert the ratio into a change in exports using 'EMSbIC Export Market Share by Industry Category,' the region's share of world exports of the product.  A region that supplies much of the world market sees a smaller change in exports for the same price change.  The result is the 'Percent Change in Exports of Nonenergy Products.'  We have input data on the amount of BAU exports by industry category, which allows us to calculate the change in exports in dollar terms as well as the total amount of exports.

<!-- TODO: screenshot may need replacement — exports now use the attractiveness ratio and the export market share -->
![calculating change in exports](/img/industry-ag-main-Exports.png)

Finally, we know that domestic consumption of goods will always equal domestic production + imports - exports.  We have already calculated changes in production, imports, and exports, meaning we have enough information to calculate both Domestic Consumption of Nonenergy Products and the Change in Domestic Consumption of Nonenergy Products.  Note that the variables for production shown in the screenshot below are sourced from the [Input-Output Model sheet](io-model), where a full accounting of changes in output by ISIC code occurs. 

![calculating change in domestic consumption](/img/industry-ag-main-Consumption.png)

### Change in Production for Fuel Industries

The [Fuels page](fuels) includes a detailed accounting of production, imports, and exports of each fuel type tracked by the model.  We want to add the calculated change in domestic fuel production to our calculated changes in nonenergy production so that we have a variable that tracks all 25 industry categories, which we label 'Percent Change in Production due to Policies.'  The screenshot below shows the relevant structure.  Note that the 'Percent Change in Domestic Fuel Production by Fuel' variable also contains the change in electricity production, although the industry categories below do not use it, and no other part of the model reads that element.

![percent change in domestic fuel production by fuel](/img/industry-ag-main-CngFuelProd.png)

We then map the changes in production by fuel type to the relevant fuel producing industry categories, which are coal mining, oil and gas extraction, refined petroleum and coke, and energy pipelines and gas processing.  For refined petroleum and coke, the change follows both refinery products and ethanol, weighted by the share of refining fuel use that occurs at ethanol plants ('SoRFUaEP Share of Refining Fuel Use at Ethanol Plants'). 

![percent change in domestic fuel production by industry](/img/industry-ag-main-CngFuelProdbyInd.png)

Because changes in production by fuel industries affect electricity demand and therefore which plant type are built in the [Electricity Sector](electricity-sector-main), they also affect domestic fuel use.  We resolve this circularity with a one-year delay in this feedback, using 'Last Year Percent Change in Domestic Fuel Industry Production.'  We add this to the 'Percent Change in Nonfuel Production due to Policies' to find 'Percent Change in Production due to Policies' for all 25 industry categories.  For iron and steel, the change in production instead comes from the steel module, as the ratio of 'Total Steel Demand' to its BAU value; this is the steel made in the region (apparent consumption net of imports, plus sales outside the region, which are input data), so the generic export response above does not enter it (see [Industry - Steel](industry-steel)). 

![percent change in domestic production by industry](/img/industry-ag-main-CngProdbyInd.png)

The one exception is for the "energy pipelines and gas processing industry," where we base changes in production on the change in demand for natural gas (domestic use plus exports), not the change in production of natural gas.  The change is the change in domestic use plus the change in exports, divided by BAU domestic use plus BAU exports ('Percent Change in Domestic Plus Exported Natural Gas Demand').  This is because there are EPS regions (such as U.S. states) which produce little or no gas, but can still have methane leaks from natural gas transmission systems.  Using changes in natural gas demand better reflects changes in leakage from these transmission systems.  As above, we institute a one-year time delay for this feedback. 

![tracking change in natural gas demand](/img/industry-ag-main-NGDemand.png)

## Policies Affecting Fuel Use

Now that we understand any policy-induced changes in industrial production, we can calculate industrial fuel use and emissions from that production.  The EPS does this by tracking the equipment that industries use, rather than by adjusting a total quantity of fuel.  Each year, an industry buys the new equipment it needs to meet its output, and that equipment chooses a fuel.  Equipment bought in earlier years keeps its fuel until it retires.  Policies therefore change fuel use by changing what is bought, and their effect grows as equipment turns over.

First, we establish the BAU fuel use.  There are two types of industrial fuel use: fuel use for energy purposes and fuel use for non-energy purposes (or feedstocks).  We track these two quantities separately so that we can correctly calculate emissions from fuels that are combusted for energy purposes later, as opposed to feedstocks which are not combusted (for example, petrochemicals that are incorporated into plastic products).  We take in separate data for fuel used for energy and fuel used as feedstock.  The fuel used for non-energy purposes is multiplied by the percent change in production, the calculation of which is described above.  The fuel used for energy purposes is divided among industrial processes, such as the five heat temperature bands, cooling, machine drive and facility lighting, using input data.  We then track the equipment that serves each process, its retirement, and the fuel it uses, as described on the [Industry - Efficiency Measures and Equipment](industry-efficiency-measures) sheet.  Changes in production reach the energy calculation through the output that this equipment must make: the equipment is sized to the previous year's output of each industry.  This section also adjusts BAU fuel use for the 'Exogenous GDP Adjustment,' which the U.S. model does not use.  This feature can adjust energy and service demand for the COVID-19 recession or other economic shocks that are not reflected in collected input data.  The U.S. EPS input data already reflects COVID-19, so the U.S. model does not rely on this adjustment.  Some international EPS models use it.

<!-- TODO: screenshot may need replacement — fuel use for energy purposes is now built from the equipment stock, not from a percent change in production applied to input data -->
![fuel use for energy purposes before fuel shifting](/img/industry-ag-main-FuelUseEnergyPurposes.png)

For iron and steel and for cement kilns, the energy by fuel comes from their own modules, not from the input-data split above.  For iron and steel, the steel module's process energy replaces the generic process energy, and nonprocess energy (facility heating and cooling, lighting and similar uses) stays in the generic structure ([Industry - Steel](industry-steel)).  For cement and other nonmetallic minerals (239), the fuel policies on this page (shifting to electricity or alternative fuels, efficiency standards, early retirement) act on the non-cement residual of the category (lime, gypsum, ceramics).  The fuel used by cement kilns is calculated by the cement module and added to the category's fuel use after these calculations.  Policies reach the kilns through the cement levers described on the [Industry - Cement](industry-cement) page.  The waste heat recovery and process efficiency measures described below are applied after the module energy is added, so their savings for categories 239 and 241 also scale the cement module's kiln fuel and the steel module's process energy.

<a id="fuel-switching"></a>

Fuel switching happens when industries buy new equipment.  The various fuel-consuming processes carried out in industry have heterogeneous demand for fuels and differing potential for shifting to lower-carbon alternatives.  For example, for low-temperature heat, industrial heat pumps are the most efficient and cost-effective option.  Higher temperature processes may require other electric heating technologies, such as electric resistance or induction, or the combustion of a zero-emissions fuel such as green hydrogen.  Other end-uses like electrochemical processes can only use electricity.  Accordingly, we choose the fuel separately for each industry and each industrial process.  The processes are five heat temperature bands, cooling, machine drive, other processes, and three facility-level (nonprocess) uses (see [Industrial Processes and Temperature Bands](industry-efficiency-measures#industrial-processes-and-temperature-bands)).

<!-- TODO: screenshot may need replacement — the process list changed from boilers and three nonboiler heat categories to five temperature bands -->
![fuel use by process](/img/industry-ag-main-HeatDemand.png)

For each, we weigh the cost of each fuel (equipment, fuel, taxes, carbon price, and subsidies, over the equipment's lifetime) against a calibrated shareweight, using a relative-cost logit.  The result is the share of new equipment that uses each fuel.  That choice uses the industry's cost of capital, a hurdle premium on future savings, clean heat investment and production credits, and a thermal battery option for process heat; these parts are described on [Industry - Fuel Choice and Equipment Costs](industry-fuel-choice), [Industry - Financing and Cost of Capital](industry-financing) and [Industry - Thermal Batteries](industry-thermal-batteries).  Two policy levers then move shares directly: 'Fraction of Eligible Industrial Energy Use Shifted to Electricity' and 'Fraction of Eligible Industrial Energy Use Shifted to Alternate Fuel' (a shift to hydrogen in the U.S. input data).  Both apply to new equipment only.  Industrial electricity generally needs less energy than fuel-burning equipment for the same service, so a percentage industry fuel use reduction ('PIFURfE Percentage Industry Fuel Use Reduction for Electricity'), subscripted by process, converts between fuels on a common electricity-equivalent basis.

<!-- TODO: screenshot may need replacement — fuel shifting now acts on the shares of new equipment, not on a fuel use total -->
![industrial fuel shifting](/img/industry-ag-main-FuelShifting.png)

<a id="early-ret"></a>

Subsequently, the model tracks the effect of policies that lead to greater energy efficiency.  These policies act on the equipment stock described on the [Industry - Efficiency Measures and Equipment](industry-efficiency-measures) sheet, so we summarize each here and leave the detail to that sheet.

The early retirement policy causes a minimum share of the equipment that was in place at the start of the model run to retire sooner than it otherwise would.  It applies to equipment that runs on qualifying fuels (in the U.S. input data, all fuels except electricity, purchased heat and hydrogen), and it is set by industry and by process.  It does not affect production: the retired capacity is replaced by new equipment bought with the current fuel mix and efficiency.  See [Early Retirement of Preexisting Equipment](industry-efficiency-measures#early-retirement-of-preexisting-equipment).

<!-- TODO: screenshot may need replacement — early retirement is now a minimum share of start-year equipment retired, not a fraction of potential fuel use reduction -->
![early retirement policy](/img/industry-ag-main-EarlyRetirement.png)

<a id="eff-stds"></a>

The industrial equipment efficiency standards policies set a required improvement in the efficiency of newly bought equipment, relative to BAU.  There are two levers, one for equipment that runs on electricity and one for equipment that runs on other fuels, and each is set by industry and by process.  A standard changes the energy use of the equipment bought while it is in effect, and not the equipment already installed.  More efficient equipment costs more, so the standard also raises the price of new equipment.  The standard works together with the response of buyers to fuel prices.  See [Efficiency of New Equipment](industry-efficiency-measures#efficiency-of-new-equipment).

<!-- TODO: screenshot may need replacement — standards now act on the energy intensity of new equipment by process and fuel -->
![industrial energy efficiency standards](/img/industry-ag-main-Standards.png)

<a id="measures"></a>
<a id="system-integ"></a>
<a id="cogen"></a>

Waste heat recovery and process efficiency are modeled as measures.  Each industry has a list of measures with savings potentials, costs and lifetimes.  Firms adopt a measure when its payback is short enough, and the user can require a minimum amount of deployment or subsidize the measures.  Waste heat recovery measures reduce energy use in the heat temperature bands, and process efficiency measures reduce energy use in all processes.  See [Waste Heat Recovery and Process Efficiency Measures](industry-efficiency-measures#waste-heat-recovery-and-process-efficiency-measures).

Industrial combined heat and power (CHP) has its own view, 'Industry - CHP'.  Existing CHP keeps its start-year share of the heat fuel that it can serve, so its electricity output falls when a policy electrifies or shrinks that heat, and the plant buys the lost electricity from the grid.  Steam boilers can also be converted to CHP when conversion pays back or a policy requires it.  See [Industrial Combined Heat and Power](industry-chp) and [Industrial Combined Heat and Power Policies](industrial-chp-policies).

<!-- TODO: screenshot may need replacement — the two images below (industry-ag-main-SystemInteg.png, industry-ag-main-CogenWHR.png) show system integration and cogeneration structures that are no longer in the model: the measures are now the structure on the Industry - Main view and CHP is on the Industry - CHP view; staff to decide whether to replace or retire the files -->
![system integration policy](/img/industry-ag-main-SystemInteg.png)
![cogeneration and waste heat recovery policy](/img/industry-ag-main-CogenWHR.png)

<!-- TODO: P2 D1: the R&D lever 'RnD Industry Fuel Use Perc Reduction' has no consumer in the model, so no R&D fuel use paragraph is given here; R&D reductions in equipment capital cost act through 'RnD Industry Capital Cost Perc Reduction This Year' (see Industry - Fuel Choice and Equipment Costs) -->
<!-- TODO: screenshot may need replacement — the R&D policy no longer reduces fuel use; it lowers equipment capital cost by process and fuel -->
![R&D policy](/img/industry-ag-main-RnD.png)

The equipment structure and the measures together give the energy use of each industry by fuel and process.  We sum the energy use across processes to find the industrial fuel use for energy purposes, not including any fuel used for CCS or methane capture, both of which are handled later on ('Industrial Fuel Use for Energy before CCS and Methane Capture').  Industrial CHP adds to this total: the extra fuel that boilers converted to CHP burn, and the change in the electricity that plants buy from the grid when CHP output differs from BAU ('Change in Industrial Fuel Use due to CHP').  The natural gas total nets off the part of the cracker off-gas, freed in the chemicals industry when its heat is electrified, that is burned in place of purchased gas ('FoOGDNG Fraction of Freed Off Gas Displacing Purchased Natural Gas'), with a floor of zero.  Any off-gas left over at the floor is surplus gas, which is handled with the byproduct fuels below.

<!-- TODO: screenshot may need replacement — fuel use before CCS is now the sum of equipment energy use across processes -->
![fuel use for energy purposes before CCS and methane capture](/img/industry-ag-main-EnergyBeforeCCS.png)

## Process Emissions

<a id="clinker"></a>

<a id="avoid-f-gases"></a>

<a id="methane-capture"></a>

<a id="methane-destr"></a>

<a id="cropland"></a>

<a id="livestock"></a>
### Policies

Most policies affecting process emissions are represented as a fraction of the total potential abatement from that policy that is achieved (based on the user's policy setting and policy implementation schedule), so they are handled via a similar calculation flow, as shown in the following screenshot.  The Shift to Non-Animal Products policy is applied to livestock emissions as described below, and clinker substitution and the chemicals abatement options act through their own modules.

<!-- TODO: screenshot may need replacement — the variables are renamed 'This Year Decrease in Process Emissions by Policy and Industry' and 'Decrease in Process Emissions due to Policies' -->
![process emissions policies](/img/industry-ag-main-ProcEmisPols.png)

Each policy setting at its current year value is multiplied by the total potential reduction (in CO<sub>2</sub>e terms) in that year to obtain reductions due to that policy (in CO<sub>2</sub>e).  The total potential reduction is defined by the input file 'PERAC Mass CO2e Avoidable by Marginal Cost', which projects the process emissions that can be abated by policy in the BAU. 

Emissions reductions are disaggregated by industry and by policy.  We include a helper variable 'Industry Process Emissions Policy to Pollutant Mappings' to assign the emissions abatement from each policy to the correct pollutant. Generally, each process emissions policy targets a single pollutant, for example substitution of f-gases in the chemicals industry or methane capture for natural gas and petroleum systems.  The exceptions are the agricultural policies targeting cropland and rice and livestock, which include abatement of both CH<sub>4</sub> and N<sub>2</sub>O.  We apportion emissions reductions between these pollutants based on their share of BAU agricultural emissions.

Our sources for potential reductions also break down the abatement potential into cost buckets, and the cheapest options are implemented first (see the [Industry - Cash Flow sheet](industry-ag-cash)).  If a carbon tax applies to a source of emissions, we also calculate the process emissions abated due to the tax.  A tax applies when the carbon tax does not exempt process emissions for the industry (the control setting 'BEPEfCT Boolean Exempt Process Emissions from Carbon Tax' and the policy lever 'Toggle Whether Carbon Tax Affects Process Emissions') and when the carbon tax covers the pollutant ('Industry Pollutants Taxed by Carbon Pricing').  We compare the cost of each bucket with the increase in the carbon price over the baseline price ('Incremental Carbon Tax from Policy'), which already includes the fraction of the industry subject to the tax and any price from the chemicals carbon-intensity standard.  We assume that any abatement potential with a positive cost below that increase is implemented in full.  Cost-saving potential (zero or negative cost) is available only through the policy lever.  Emissions abated due to the carbon tax are added to 'This Year Decrease in Process Emissions by Policy and Industry,' and each policy lever then applies to the potential that remains.

<!-- TODO: P2 Part B (process-emissions carbon tax toggle): un-exempting agriculture and water and waste can do nothing, because 'Incremental Carbon Tax from Policy' multiplies by a covered fraction of 0 for them — prose changes if the lever text or the equation changes -->

<!-- TODO: screenshot may need replacement — the carbon tax coverage now uses 'Industry Pollutants Taxed by Carbon Pricing' -->
![process emissions abated due to carbon tax](/img/industry-ag-main-ProcEmisCarbonTax.png)

The clinker substitution policy for cement does not use this calculation.  It acts through the clinker-to-cement ratio in the cement module, which lowers calcination CO<sub>2</sub> and kiln fuel use directly; see [Cement Clinker Substitution](cement-clinker-substitution) and [Industry - Cement](industry-cement).

Next, we implement the Shift to Non-Animal Products policy.  We multiply the user's setting for the percent of animal products shifted to non-animal products in each year by the share of agricultural process emissions from animals (specified via input data).  Any emissions increases due to additional production of non-animal products is already covered in the Changes in Industrial Production Levels section above.

![reduction in agriculture process emissions from shifting to non-animal products](/img/industry-ag-main-AnimalProdShifting.png)

### Calculation of Process Emissions

Now that we have calculated the change in process emissions from all relevant policies, we calculate the total change subscripted by industry category, process emissions policy, and pollutant.  We ensure that reductions do not exceed BAU process emissions of a given pollutant for a given industry, which can happen if input data for BAU process emissions and abatement potential use different sources.  The exception is the Improved Soil Measures policy, which can sequester CO<sub>2</sub> in soils and therefore result in negative emissions.  The relevant structure is shown below.

<!-- TODO: screenshot may need replacement — variable names and the oil and gas production weighting changed -->
![change in process emissions in CO2e](/img/industry-ag-main-CngProcessCO2e.png)

We then use global warming potential (GWP) factors to convert BAU Process Emissions in CO<sub>2</sub>e to BAU process emissions in units of each specific pollutant.  (Here, we use the 100-year GWP timeframe, rather than the user-selected GWP timeframe, because the EPA source used 100-year GWP values when converting to CO<sub>2</sub>e, and we are simply undoing their conversion.)

![change in process emissions in grams pollutant](/img/industry-ag-main-CngProcessPollutant.png)

Next, we account for changes in process emissions from the chemicals abatement options.  While all fuel-related policies to this point have tackled the impact of fuel use for energy purposes, the chemicals module acts on process CO<sub>2</sub> that comes from feedstocks: venting from syngas, burning cracker off-gas, and the oxidation of feedstock carbon in products.  The module is described on the [Industry - Chemicals](industry-chemicals) page.  Here we add the variable 'Change in Process Emissions due to Chemicals Levers', which is zero for every industry except chemicals (and the water and waste industry, which gains CO<sub>2</sub> from making oil out of recycled plastic and loses CO<sub>2</sub> from waste that is no longer burned, where the region's inputs credit that).

<!-- TODO: screenshot may need replacement — the feedstock shifting structure was replaced by 'Change in Process Emissions due to Chemicals Levers' -->
![total change in process emissions](/img/industry-ag-main-ProcEmisFeedstockShift.png)

Then, we explicitly calculate non-BAU process emissions from input data, which can be enabled if a boolean policy lever is turned on by the user. This allows the user to explore differing projections of process emissions from various sources or the rollback of policies included in a BAU projection that would otherwise have lowered emissions and is subscripted by process emissions policy. 

![alternative process emissions](/img/industry-ag-main-AlternativePEAAC.png)

Finally, we apply the change in production to the abatement and to the emissions.  'Decrease in Process Emissions due to Policies' is the decrease at BAU production levels times one plus 'Percent Change in Process Emissions Abatement due to Production Changes.'  'Process Emissions before CCS' is process emissions at BAU levels (plus non-BAU additions, and the change from the chemicals abatement options) times one plus the percent change in production.  For most industries, both percent changes are 'Percent Change in Production due to Policies.'  For oil and gas extraction, oil and natural gas have separate changes in production, so we weight the change in crude oil production and the change in natural gas production by the share of baseline process emissions that comes from oil ('BPE Share of Oil and Gas Extraction Process Emissions from Oil') and, for abatement, the share of abatement potential from oil ('PERAC Share of Oil and Gas Extraction Abatement Potential from Oil').  We use last year's change in fuel production to avoid a loop.  Process emissions are floored at zero, except agricultural CO<sub>2</sub>, which can be negative when the Improved Soil Measures policy sequesters more CO<sub>2</sub> than the sector emits.  'Total Change in Process Emissions' adds the non-BAU additions (scaled the same way); its methane capture element sets the quantity of captured methane that offsets natural gas use (see Fuel Use below).  The 'Process Emissions before CCS' variable is used later on this sheet as a component of total Industry sector emissions, while 'Decrease in Process Emissions due to Policies' is used on the [Industry - Cash Flow sheet](industry-ag-cash) to find the abatement achieved and its cost.

For cement and other nonmetallic minerals (239), the calculation above applies to the non-cement residual (lime and other carbonate sources).  The cement module's own process CO<sub>2</sub> is added to the result; it already reflects changes in cement production through the module's demand chain.  For iron and steel, process CO<sub>2</sub> is the steel module's 'Steel Process CO2 Emissions', and the other process pollutants follow the calculation above.

<!-- TODO: screenshot may need replacement — variable names and the oil and gas production weighting changed -->
![total change in process emissions](/img/industry-ag-main-ProcEmisTotal.png)

### Baseline Process Emissions and Abatement Data

Baseline process emissions come from the input 'BPE BAU Process Emissions,' and the abatement potential and costs come from 'PERAC Mass CO2e Avoidable by Marginal Cost' (built in the "Proc Emis Reductions and Costs" workbook).  Each is built in a workbook with a country selector.  For non-CO<sub>2</sub> gases the global data are the U.S. Environmental Protection Agency's *Global Non-CO<sub>2</sub> Greenhouse Gas Emission Projections & Mitigation Potential: 2020-2080* (2025), which covers all countries.  The workbooks scale these data to match the region's own greenhouse gas inventory in the start year.  In the U.S. input data, the inventory is the 1990-2023 edition of the EPA inventory as released by the Environmental Defense Fund after a public-records request (not an official EPA release), extended to 2024 with the University of Maryland's U.S. inventory.  Oil and gas extraction is one industry that combines oil and natural gas, so two inputs give the share of baseline emissions and of abatement potential that comes from oil.  Process CO<sub>2</sub> comes from PRIMAP-hist, scaled by industry production or population trends.  See the About tab of each workbook for the sources and the method.

<!-- TODO: verify against the BPE workbook: that the EDF copy of the 1990-2023 EPA inventory is extended to 2024 with the University of Maryland inventory (the About tab lists both sources but does not say how they are combined); the share of oil and gas extraction from oil is time-varying in 'BPE-SoOaGEPEfO.csv' and 'PERAC-SoOaGEAPfO.csv'. The EPA report edition (2025, 2020-2080; PERAC data pulled 2/25/2026) was confirmed in the About tabs. -->

## Totaling Fuel Use and Emissions

### Fuel Use

First, we find the total industrial fuel use for energy purposes.  The calculations for most industrial fuel use are outlined above, but we need to add in two additional components.  One is to add in the fuel (including electricity) used to power carbon capture and sequestration equipment in the industry sector, which is calculated separately on the [Carbon Capture and Sequestration](ccs) sheet from the CO<sub>2</sub> captured the year before.  We also subtract out any methane captured through the Methane Capture policy (part of the process emissions calculations), since captured methane can be used to reduce that industry's non-feedstock natural gas usage (to a minimum of zero). 

![fuel use for energy purposes](/img/industry-ag-main-FuelForEnergy.png)

We then add back in the industrial fuel use for non-energy purposes (feedstocks).  For each industry, BAU feedstock use is adjusted for the percent change in production due to policies, and the chemicals levers add or remove feedstock ('Change in Industrial Feedstock Use due to Chemicals Levers', which is zero except for the chemicals industry; see the [Industry - Chemicals](industry-chemicals) page).  Iron and steel feedstock comes from the steel module.  For cement and other nonmetallic minerals, the cement module's feedstock is added to the residual's feedstock, which follows the change in production as above.  Corn for ethanol, which the input data counts in refining, follows ethanol production instead of refinery output.  This gives us our total 'Industrial Fuel Use.'

Not all of the fuel used for energy is bought.  Some industries burn byproduct fuels that they make themselves, such as refinery still gas, pulping liquor, and chemical plant waste gas.  The byproduct available to each industry is a fixed share of its BAU fuel use for energy, scaled by its change in production, and the byproduct it uses is limited to that amount.  The industry pays the fuel price and fuel taxes only on the fuel it buys, but any carbon tax applies to byproduct fuel as well.  When an industry uses less byproduct than it makes (for example, after switching equipment to electricity), the unused amount of fuels that are disposed of by burning ('BBDiC Boolean Byproduct Disposal is Combustion') is counted as flared, except for the natural gas that the industry sells (see below): its emissions are included in the industry's emissions and it pays any carbon tax.  See the [Industry - Fuel Choice and Equipment Costs](industry-fuel-choice#byproduct-and-secondary-fuels) page.

Three kinds of surplus gas can be sold instead of lost: unused byproduct natural gas, cracker off-gas that is freed when chemicals furnaces are electrified and is more than the natural gas the industry would otherwise burn, and methane captured by the Methane Capture policy beyond the industry's own gas use.  The input 'SoSBGS Share of Surplus Byproduct Gas Sold' (by industry; 1 for every industry in the U.S. input data) sets the share that is sold into the region's gas supply.  Sold gas supplies part of the region's gas demand, so it lowers the gas that production and imports must provide or raises exports (see [Fuels](fuels)).  Sold off-gas (its methane only; its hydrogen is still flared) and sold byproduct gas earn the industry's pretax gas price, which lowers its fuel spending.  Captured methane earns nothing extra, because the methane capture cost curves already count the value of the recovered gas.  Byproduct gas that is not sold is flared as described above.  Off-gas that is not sold is also flared, and its carbon dioxide stays in the chemicals industry's process emissions.  Captured methane that is not sold is destroyed.

<!-- TODO: screenshot may need replacement — the feedstock shifting inputs were replaced by the chemicals levers and the module feedstock branches -->
![industrial fuel use](/img/industry-ag-main-FuelUse.png)

### Electricity Demand

From the total industrial fuel use, we separate out the electricity demand and convert it to MWh.  This refers to the electricity drawn from the grid (electricity that is generated and consumed on-site is not tracked as part of the "electricity" total because it does not require more power to be generated by the electricity sector).  The exception is the change in on-site generation by industrial CHP.  When CHP makes less or more electricity than in BAU, the difference is added to or taken from the electricity the plants buy, in the annual total and as a flat block in hourly demand, and the part of CHP output that plants sell to the grid is taken off the hourly demand that the grid serves ([Industrial Combined Heat and Power](industry-chp)).  Thermal battery charging is not part of 'Industrial Fuel Use'.  Charging from the grid is added separately to total electricity demand and to hourly demand ([Industry - Thermal Batteries](industry-thermal-batteries)), and charging from dedicated clean generation does not draw on the grid.  Each industry category buys electricity at its own price, which is the industry sector price plus a category-specific difference (see the [Electricity Sector (rates)](electricity-sector-rates) page).  A change in power system costs therefore reaches each industry as a different change per kilowatt-hour.  The following structure shows the reporting of electricity use:

![electricity demand from the industry sector](/img/industry-ag-main-ElecUse.png)

### Total Emissions from Industry (not including leakage)

Next, we convert fuel use for both industrial fuels used for energy purposes and fuels used to power industry CCS to emissions using the emissions intensities from the [Fuels sheet](fuels).  Unused byproduct fuel that is flared is included in the energy-related emissions.

![total industry sector emissions](/img/industry-ag-main-EmisBeforeCCS.png)

We then add process emissions and subtract the quantity of CO<sub>2</sub> that is sequestered via CCS to give us total emissions from industry in the modeled region, as shown below. The structure separately subtracts CO<sub>2</sub> sequestration from both energy related and process emissions before arriving at 'Industrial Sector Pollutant Emissions.'  The CO<sub>2</sub> captured by the cement and iron and steel modules is part of the sequestered quantities on the [CCS](ccs) sheet, so it is subtracted here once.  CO<sub>2</sub> from the fuel burned to power capture is included in the emissions before capture, so the capture fraction applies to it too.

![total industry sector emissions](/img/industry-ag-main-EmisTotal.png)

Finally, we also create a variable that tracks industrial pollutant emissions in terms of CO<sub>2</sub>e for use in an output graph. 

![total industry sector emissions in CO2e](/img/industry-ag-main-EmisTotalCO2e.png)


### Foreign Leakage

The model calculates emissions that move abroad through trade with the structure shown below.  For each industry category, the change in imports (in dollars) plus the part of lost exports that foreign producers replace is multiplied by the emissions intensity of foreign production.  These emissions are not added into the totals for the modeled country or region.  They are only reported here.  The calculation is described on the [Industry - Trade and Border Measures](industry-trade-and-border-measures) page.

<!-- TODO: screenshot may need replacement — the image shows 'Induced Foreign Emissions' and 'FLRbI', which no longer exist; the structure is now 'Change in Foreign CO2e Emissions from Trade' on the Industry - Main view -->
![foreign leakage](/img/industry-ag-main-ForeignLeakage.png)

---
*This page was last updated in version 5.0.0.*
