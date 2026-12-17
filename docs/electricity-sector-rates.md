---
title: Electricity Sector (rates)
---
The "Electricity Supply - Rates" view turns the costs that electricity suppliers incur (calculated on the [Electricity Sector Cash Flow](electricity-sector-cash) page) into the retail electricity price that each group of customers pays. Those prices are then used throughout the model: by industry, buildings, transportation, district heat, hydrogen and geoengineering. The structure is the same in every region. Region-specific values (such as how much of the market is regulated, or how each industry's price compares to the industry average) come from input data.

The calculation has four steps:

1. Total supplier costs for the year are sorted into five functions: energy, clean standard (the cost of the clean electricity and renewable portfolio standards), generation capacity, transmission and distribution.
2. Each function's cost is shared among customer groups according to how much each group causes that function's cost.
3. Each group's share is divided by the electricity it is billed for, giving a cost per unit of electricity.
4. A group's price is its start-year price, adjusted by the change in its cost per unit since the start year.

Almost every calculated variable described below has a business-as-usual (BAU) twin with the prefix 'BAU', which is calculated the same way from the BAU supplier costs and loads. The exceptions are the start-year price and the additional retail cost per unit (described under [Prices by Customer Group](#prices-by-customer-group)), which are shared by the policy and BAU cases. The policy and BAU prices are both passed on to the [Fuels](fuels) page.

<!-- SCREENSHOT NEEDED: View "Electricity Supply - Rates" in EPS.mdl 5.0.0, full view showing the cost-by-function, share, per-unit-cost and price blocks. Suggested filename: electricity-sector-rates-Overview.png -->

## Customer Groups

Costs are shared among the members of the 'Electricity Customer Group' subscript:

* One group for each of the 25 industry categories (the 'Industry Category' subscript).
* Residential buildings ('residential ecg').
* Commercial buildings ('commercial ecg').
* Data centers ('data centers ecg').
* Vehicle charging ('transportation ecg').
* District heat and hydrogen ('district heat and hydrogen ecg').
* Geoengineering ('geoengineering ecg').

The quantity each group is billed for is 'Electricity Billed by Customer Group':

* For each industry category, it is the category's electricity use ('Electricity Demand by Industry').
* For residential, commercial and data center buildings, it is building electricity use, excluding only on-site generation that has zero fuel cost (as in the buildings' own bills).
* For vehicle charging, it is total transportation electricity demand.
* For district heat and hydrogen, it is district heat electricity demand plus grid electricity demand for hydrogen production.
* For geoengineering, it is geoengineering electricity demand.

Two kinds of electricity are not billed through these groups. Exported electricity is valued at the hourly marginal dispatch cost (see the [Electricity Sector Cash Flow](electricity-sector-cash) page). Grid charging of thermal batteries pays its own price: last year's five-year average marginal dispatch cost over the charging window, plus last year's grid delivery cost per unit (transmission costs and clean standard costs per unit of electricity; distribution and capacity costs are left out because the charging window is in off-peak hours). Because both pay their own prices, 'Share of Electricity Supplier Costs Recovered from Retail Customers' removes an average share of supplier costs from the retail pool. That share is billed electricity divided by billed electricity plus exports plus thermal battery grid charging.

## Supplier Costs by Function

### Two Ways of Setting Rates

The model computes the cost to be recovered in two ways, both described on the [Electricity Sector Cash Flow](electricity-sector-cash#electricity-rates) page:

* **Market-based rates** pass through the wholesale energy market costs and the capacity market charges.
* **Cost-of-service rates** represent regulated utilities, which recover their actual generation costs and capital costs (with a return on capital) directly from customers.

An input, 'SoEDtICoS Share of Electricity Demand that Is Cost of Service', gives the share of demand served under cost-of-service rates in each year. We weight the dollar costs of the two paths by this share to get 'Electricity Supplier Costs by Function'. Because the blend is done in dollars, for each of the five functions, a region with a mix of regulated and market-priced customers gets a mix of cost bases in every function.

In the U.S. EPS, this share is calculated from U.S. Energy Information Administration (EIA) Form EIA-861 retail sales for 2024: bundled sales of publicly owned, cooperative and federal utilities, plus investor-owned utilities in states that have not restructured, count as cost of service. The share is 0.696 and is held flat across the projection. The workbook lists restructured states and Texas utility exceptions as adjustable assumptions.

### The Five Functions

Each of the two paths produces one dollar value per function, in 'Electricity Supplier Costs by Function for Market Rates' and 'Electricity Supplier Costs by Function for Cost of Service Rates'. These are subscripted by 'Electricity Cost Function' ('energy ecf', 'clean standard ecf', 'generation capacity ecf', 'transmission ecf', 'distribution ecf').

| Function | Market-based rate path | Cost-of-service rate path |
|---|---|---|
| Energy | 'Wholesale Energy Market Costs', plus the cost of importing electricity, less carbon price rebates for carbon capture and sequestration (CCS) | Fuel and variable operating and maintenance (O&M) costs ('Generation Costs' less fixed O&M), plus the cost of importing electricity, plus CCS transportation and storage costs, less carbon price rebates for CCS, less CCS subsidies, less ongoing subsidies per unit of output for new and retrofit plants, plus the share of generation fixed costs not allocated by peak (see below) |
| Clean standard | 'This Year Ongoing CES Costs' | 'This Year Ongoing CES Costs' |
| Generation capacity | Capacity market charges ('This Year Capacity Market Repayment'), plus 'Electricity Supplier Other Expenditures' (demand response and amortized decommissioning costs), plus repayment of financing for grid battery capital | The share of 'Cost of Service Generation Fixed Costs' allocated by peak, plus 'Electricity Supplier Other Expenditures', plus repayment of financing for grid battery capital |
| Transmission | Start-year transmission capital costs, transmission O&M, and repayment of financing for transmission capital | The same |
| Distribution | Start-year distribution capital costs, distribution O&M, and repayment of financing for distribution capital | The same |

'Cost of Service Generation Fixed Costs' is the sum of power plant fixed O&M, the annual recovery of construction and retrofit costs for new and existing plants, and the annual cost to keep capacity online that is retained only because of its predicted capacity payment. These pieces are explained on the [Electricity Sector Cash Flow](electricity-sector-cash) page.

A control setting, 'SoCoSGFCAbP Share of Cost of Service Generation Fixed Costs Allocated by Peak', splits those fixed costs between the generation capacity function (shared by peak load) and the energy function (shared by marginal-cost-weighted use). At 1, all of them go to generation capacity. Setting it below 1 gives part of the fixed costs to energy, which mimics rate methods that give part of fixed generation costs to energy.

The repayment of financing for transmission and distribution capital is the construction spending on each, converted to an annual charge with a capital recovery factor and spread over the financing period. Grid battery repayment is the remainder of the financed electricity sector capital after transmission and distribution.

<!-- SCREENSHOT NEEDED: View "Electricity Supply - Rates" in EPS.mdl 5.0.0, showing 'Electricity Supplier Costs by Function for Market Rates', 'Electricity Supplier Costs by Function for Cost of Service Rates', 'Cost of Service Generation Fixed Costs' and 'Electricity Supplier Costs by Function'. Suggested filename: electricity-sector-rates-CostsByFunction.png -->

<!-- TODO: P2 item 31 (cost-of-service rates): existing-plant production subsidies ('Subsidies for Elec Production for Existing Plants Paid This Year') are not netted in the cost-of-service energy function, although new-plant ongoing subsidies are. P2 put the U.S. 45U nuclear effect at roughly $1.5-2 per MWh on the retail average (an estimate made before the 45U input was scaled to its Treasury-implied realized share, so the effect is now smaller). Prose changes if the fix merges. -->

<!-- TODO: P2 item 31 (cost-of-service rates): spur-line capital is not recovered under cost-of-service rates; 'Annual Cost Recovery for New Capacity Construction and Retrofits' uses construction and retrofit costs only. P2 estimates $2-4B per year by the 2040s. Prose changes if the fix merges. -->

## Sharing Costs among Customer Groups

For each customer group and function, 'Share of Electricity Supplier Costs by Customer Group' gives the fraction of that function's cost the group is assigned. Each function uses its own measure of cost causation, built from hourly load.

### Hourly Load by Customer Group

'Electricity Demand by Hour by Customer Group' is each group's load in every hour of every timeslice (the model's representative days), as the grid sees it:

* Industry load comes from the hourly industrial demand before CCS, plus the electricity used for industrial CCS shaped by the CCS load factors.
* Building loads come from the hourly buildings electricity demand, less hourly output from distributed (behind-the-meter) capacity in that building type.
* Vehicle charging load is transportation electricity demand shaped by the transportation load factors.
* District heat and hydrogen, and geoengineering loads are shaped by their own load factors.

All groups are scaled up by 'Electricity Demand Scaling for Losses and Own Use' (transmission and distribution losses and power plant own use), so the group loads add up to the load that generators serve, with two exceptions. Thermal battery grid charging is left out because it pays its own price. Industrial combined heat and power (CHP) is also left out: policy-driven changes in how much grid electricity CHP replaces, and CHP electricity sold to the grid, enter only the system-wide hourly load (see [Industrial Combined Heat and Power](industry-chp)).

### Sharing Rules

| Function | How each group's share is set |
|---|---|
| Energy | The group's hourly use weighted by the hourly marginal dispatch cost ('Marginal Cost Weighted Electricity Use by Customer Group'), summed over the year (each timeslice counted for its number of days). Groups that use electricity when it is costly to produce carry more of the cost. If the total is zero or negative in a year, shares fall back to billed electricity. |
| Clean standard | The group's share of billed electricity ('Electricity Billed by Customer Group'). |
| Generation capacity | The group's load in the single tightest reliability hour ('Electricity Load in Reliability Peak Hour by Customer Group'). That hour is the hour with the highest net demand relative to available supply on the net peak day timeslices ('Reliability Peak Hour Indicator'). The indicator marks the tightest hour every year, without the zero-when-not-short rule used for building new capacity. |
| Transmission | The group's load in the hour of highest total system demand ('Electricity Load in System Peak Hour by Customer Group', using 'System Peak Hour Indicator'). |
| Distribution | The group's own highest hourly load, times the share of its electricity delivered at distribution voltage ('Distribution Voltage Peak Load by Customer Group'). Groups served directly from the transmission system pay less of the local wires. |

The distribution voltage shares are the input 'SoEDaDVbECG Share of Electricity Delivered at Distribution Voltage by Electricity Customer Group'. In the U.S. EPS these values are assumptions, not measured data: 1 for homes, businesses and vehicle charging, 0.3 for iron and steel and other metals, 0.5 for other energy-intensive industries and for data centers, district heat and hydrogen, and geoengineering, and 0.9 for other industries. The workbook cites PG&E's 2023 General Rate Case sales by service voltage as supporting evidence.

<!-- SCREENSHOT NEEDED: View "Electricity Supply - Rates" in EPS.mdl 5.0.0, showing 'Electricity Demand by Hour by Customer Group', the three load measures and 'Share of Electricity Supplier Costs by Customer Group'. Suggested filename: electricity-sector-rates-Shares.png -->

### Capacity Market Charges

Market-based capacity charges are recovered over a set repayment period ('Repayment Period for Capacity Market Charges', 3 years). A charge stays with the groups that caused it in the year it was incurred. 'Capacity Market Repayment by Customer Group' therefore repays each year's total capacity market cost using that year's generation capacity shares, over the repayment period. 'Electricity Supplier Costs Allocated to Customer Group' then adds the difference between this repayment and the repayment that this year's shares would give, weighted by one minus the cost-of-service share. These adjustments add to zero across groups.

### Dollars Allocated

'Electricity Supplier Costs Allocated to Customer Group' sums, over the five functions, the function's cost times the group's share, adds the capacity market adjustment, and multiplies by the share of supplier costs recovered from retail customers.

## Cost per Unit and Vehicle Charging

'Electricity Supplier Costs Allocated per Unit Electricity Billed by Customer Group' divides each group's dollars by its billed electricity (converted to energy units, $ per BTU). A group with no load takes the industry average, so its cost stays meaningful if its load starts later. (For example, geoengineering load is usually zero in the BAU case.)

Vehicles do not have rate schedules of their own. A control setting, 'BPVCaBR Boolean Price Vehicle Charging at Building Rates', chooses how vehicle charging is treated:

* At 1 (the default), vehicle charging joins the building pools. Passenger cars charged at private chargers are taken to charge at home and join the residential pool. All other charging (public chargers, buses, trucks, rail) joins the commercial pool. 'Share of Vehicle Charging Electricity Billed with Homes' is the passenger car share, calculated from transportation electricity demand and the share of vehicle charging at private chargers ('Share of Vehicle Charging at Private Chargers'). Each pool's cost per unit includes its share of the charging load and the costs that load causes. Vehicle charging then pays the matching mix of the two pools' costs per unit.
* At 0, vehicle charging is its own group, and its costs are shared by its own load shape.

In the U.S. EPS, the share of passenger car charging at private chargers is drawn from NREL's residential parking and electrical access study, and falls as electric vehicles spread (see the [Transportation Sector](transportation-sector-main) page).

## Prices by Customer Group

### Start-Year Price and Additional Retail Costs

The modeled supplier costs do not explain the whole observed retail price, because the price input contains components the model does not calculate. We therefore start from the observed start-year price and hold the unexplained part fixed.

'Start Year Electricity Price by Customer Group' is built from the start-year electricity price by sector, which comes from input data (see the [Fuels](fuels) page):

* For each industry category, it is the industry sector price times the category's price ratio ('IEPRbIC Industrial Electricity Price Ratio by Industry Category').
* Residential, commercial, transportation, district heat and hydrogen, and geoengineering groups take the price of their sector.
* Data centers take the commercial price.

<!-- TODO: BGSREP is on the local branch claude/issue-438-regulated-tariffs-39a43c, not on develop: keep this text only if that branch merges (#438) -->

'Additional Retail Electricity Costs per Unit Electricity Billed by Customer Group' is the start-year cost-recovery price ('Start Year Electricity Cost Recovery Price by Customer Group') less the start-year supplier cost per unit (read from the BAU). Where prices follow costs, the start-year cost-recovery price is the start-year price; where the government sets prices, it is higher or lower by the start-year shortfall (see [Government-Set Prices](#government-set-prices)). It is the same in every later year. The industry price ratios are scaled in their workbook so that the start-year industry average price stays at the industry sector price.

The model does not rescale the ratios itself. In the start year, the industry sector price is the input price. In later years, it is the average of the category prices weighted by billed electricity (see [Prices by Sector](#prices-by-sector)).

<!-- TODO: V6: the IEPRbIC workbook About tab still says the model turns each ratio into a fixed per-unit offset added to the industry-sector price every year, and that the model repeats the weighted averaging. Neither matches the equations ('Start Year Electricity Price by Customer Group', 'This Year Pretax Electricity Price by Customer Group'). Fix the About tab, not this page. -->

In the U.S. EPS, the ratios come from EIA's 2022 Manufacturing Energy Consumption Survey (Table 7.2, average prices of purchased electricity) for manufacturing, and from the 2022 Economic Census (cost of purchased electricity divided by kWh purchased) for mining. Agriculture, water and waste, construction, and pipelines are set to 1 for lack of data. The ratios are held constant over the projection.

### This Year's Price

<!-- TODO: BGSREP is on the local branch claude/issue-438-regulated-tariffs-39a43c, not on develop: keep this text only if that branch merges (#438) -->

'Electricity Cost Recovery Price by Customer Group' is the price that recovers suppliers' costs. It equals the start-year cost-recovery price in the first simulated year. After that, it is last year's cost per unit plus last year's additional retail costs, and it cannot go below zero.

'This Year Pretax Electricity Price by Customer Group' is the price customers pay. It equals the start-year price in the first simulated year. After that, where prices follow costs (the default), it is the cost-recovery price. Where the government sets prices, it is the government tariff (see [Government-Set Prices](#government-set-prices)). The one-year lag avoids a circular loop between prices, electricity demand and supplier costs.

Because the additional retail cost is a fixed amount per unit, a change in supplier costs reaches each group as a change in cents per kilowatt-hour that reflects the group's own use pattern. It does not reach every group in the same amount.

<!-- SCREENSHOT NEEDED: View "Electricity Supply - Rates" in EPS.mdl 5.0.0, showing 'Electricity Supplier Costs Allocated per Unit Electricity Billed by Customer Group', 'Start Year Electricity Price by Customer Group', 'Additional Retail Electricity Costs per Unit Electricity Billed by Customer Group' and 'This Year Pretax Electricity Price by Customer Group'. Suggested filename: electricity-sector-rates-Prices.png -->

### Prices by Sector

The rest of the model reads prices by sector. 'This Year Pretax Electricity Price by Sector' takes each sector's price from the customer groups:

* Transportation, residential buildings, commercial buildings, district heat and hydrogen, and geoengineering take the price of the matching group.
* Industry takes the average of the 25 category prices, weighted by last year's billed electricity, so this year's price does not depend on this year's use.
* The electricity sector and land use entries take the start-year price and do not change.

'Electricity Price Difference from Sector Price by Customer Group' is the gap between a group's price and its sector price. It is nonzero for the industry categories (relative to the industry sector) and data centers (relative to commercial buildings). The model uses this gap to give each industry category and data centers its own price.

## Government-Set Prices and Supplier Losses

<!-- TODO: BGSREP is on the local branch claude/issue-438-regulated-tariffs-39a43c, not on develop: keep this text only if that branch merges (#438) -->

<a id="government-set-prices"></a>

In some regions the government, or a regulator acting for it, sets retail electricity tariffs that do not follow the cost of supplying power, and electricity suppliers absorb the gap between their costs and their revenue. The control setting 'BGSREP Boolean Government Sets Retail Electricity Prices' turns this on. It is 0 by default, and 0 in the U.S. EPS, where U.S. rates are set to recover suppliers' costs.

When BGSREP is 1:

* Each customer group pays the government tariff, 'BAU Government Set Electricity Price by Customer Group'. It is read from the electricity rows of `BFPAT BAU Pretax Fuel Price by Sector` for every year, not only the start year. Industry categories pay the industry tariff times their price ratio ('IEPRbIC'), data centers pay the commercial buildings tariff, and vehicle charging pays the transportation tariff. The tariff is the same in the BAU and policy cases.
* The model still calculates 'Electricity Cost Recovery Price by Customer Group', the price that would cover suppliers' costs, as described above. Its start-year value, 'Start Year Electricity Cost Recovery Price by Customer Group', is the start-year price divided by one minus 'SYSoESCNR Start Year Share of Electricity Supplier Costs Not Recovered', the share of suppliers' start-year costs that tariffs did not cover. This raises the additional retail costs, so the cost-recovery price reflects the full cost of supply.
* 'Electricity Supplier Losses from Government Set Prices by Customer Group' is the cost-recovery price minus the price paid, times the electricity billed. Vehicle charging is weighted by the public charging cost ratio, as vehicle charging bills are. The losses are summed across groups, both cases are calculated, and 'Change in Electricity Supplier Losses from Government Set Prices' is the policy case minus the BAU case. A negative value means tariffs are above cost.
* The losses are not added to the cash flow ledger. Electricity suppliers' revenue is already counted at the price customers pay, so the shortfall is already in their cash flow, and the losses break it out. The model does not have anyone else cover the losses, such as a government transfer to the suppliers.

Because the tariff does not move, a policy that changes suppliers' costs changes their losses rather than what customers pay.

**Electricity Tariff Reform.** The policy lever 'Electricity Tariff Reform Share of Gap to Cost Recovery Closed' (by sector) moves tariffs toward the cost-recovery price. The policy-case price is the government tariff plus the lever setting times the gap between the cost-recovery price and the tariff, so a setting of 1 makes tariffs fully recover costs and brings the losses to zero. Where tariffs are above cost, the reform lowers prices. The setting is phased in by the selected policy implementation schedule. Industry categories share the industry setting, and data centers share the commercial buildings setting. The lever has no effect when BGSREP is 0.

The government-set path is separate from 'BAEPAbCiPC Boolean Are Energy Prices Affected by Changes in Production Costs', which decides whether policy-driven changes in suppliers' costs pass into the prices of other fuels (see the [Fuels](fuels#energy-price-adjustment-based-on-energy-supplier-costs) page). Its electricity entry is not read.

<!-- SCREENSHOT NEEDED: View "Electricity Supply - Rates" in EPS.mdl 5.0.0, sections "Setting Each Group's Price" and "Supplier Losses from Government-Set Prices". Suggested filename: electricity-sector-rates-GovernmentSetPrices.png -->

## How Prices Feed Other Sectors

The sector price enters the [Fuels](fuels#calculating-electricity-prices) page as the pretax price of electricity (multiplied by the sensitivity analysis fuel price multiplier). It then passes through the steps that apply to every fuel: removal of BAU subsidies, deregulation (not applied to electricity), and the fuel price change lever. Fuel taxes and subsidies are added on top.

* **Industry:** 'Industrial Fuel Cost per Unit Energy' for electricity is the industry sector price plus the category's price gap, plus taxes and subsidies, including the industrial electricity price reduction lever. Industry's view of future electricity prices uses the average of the five most recent years' prices, including this year ('Average Five Year Prior Pretax Electricity Price by Sector', plus the category's gap averaged the same way, 'Electricity Price Difference from Sector Price in Future Years by Industry Category'), because the model assumes buyers expect recent prices to continue.
* **Buildings:** 'Buildings Fuel Cost per Unit Energy' uses the residential or commercial sector price. For data centers, it adds the data center gap.
* **Transportation:** 'Transportation Fuel Cost per Unit Energy' for electricity uses the transportation sector price (the vehicle-charging price described above), which the [Transportation Sector](transportation-sector-main) page then blends with the public-versus-private charging ratio.
* **District heat and hydrogen:** 'District Heat Fuel Cost per Unit Energy' and 'Hydrogen Fuel Cost per Unit Energy' use the district heat and hydrogen sector price.
* **Geoengineering:** 'Geoengineering Fuel Cost per Unit Energy' uses the geoengineering sector price.

<!-- TODO: V6: 'Electricity Fuel Cost per Unit Energy by Vehicle and Cargo Type' applies 'RoPCCtPCC Ratio of Public Charging Costs to Private Charging Costs' to the public-charging share of every vehicle type, on top of the single transportation price. With BPVCaBR = 1, that price is already a mix of the residential and commercial pools, so home-charged cars also pay part of the commercial cost per unit, and public charging pays the mix times the ratio. Whether RoPCCtPCC was calibrated against residential rates (which would count the business-rate gap twice) needs the transportation page owner and the RoPCCtPCC workbook. -->

## Policy Levers That Act on Rates

<!-- TODO: BGSREP is on the local branch claude/issue-438-regulated-tariffs-39a43c, not on develop: keep this text only if that branch merges (#438) -->

No policy lever in the Policy Control Center sets the electricity rate structure directly. The one lever that sets prices, Electricity Tariff Reform, acts only where the government sets prices (see [Government-Set Prices](#government-set-prices)). Other levers reach rates in three ways.

**Direct price levers.** These adjust the electricity price a sector sees after the rates are calculated:

* 'Additional Fuel Tax or Subsidy Rate by Fuel' (the electricity row, by sector) adds a tax or subsidy as a fraction of the pretax electricity price.
* 'Policy Driven Change in Fuel Price' (the electricity row, by sector) changes the pretax price by a fraction.
* 'Percent Reduction in Industrial Electricity Price by Industry' reduces what an industry category pays, as a share of the category's pretax price, with the cost falling on government (see [Industrial Electrification and Hydrogen](industry-elec-and-hydrogen#lowering-the-electricity-price-for-industry)).

**Levers that change supplier costs.** Any policy that changes generation, capacity, clean standard costs, transmission, distribution, demand response or subsidies changes the costs in each function. Examples include clean electricity and renewable portfolio standards, capacity-related subsidies, and construction subsidies. These costs pass into prices with a one-year lag.

**Levers that change load.** Electrification and efficiency policies change each group's billed electricity and hourly load, so they change both the shares of costs and the cost per unit. For example, a policy that adds load in the tightest reliability hour raises that group's share of generation capacity costs.

The electricity row of 'Change in Baseline Energy Costs' is set to zero, and the electricity entry of 'BAEPAbCiPC' is not read, so the toggles that decide whether policies change fuel prices through producer costs do not apply to electricity. Electricity prices respond to costs through the structure described on this page.

Input data and control settings, set when adapting the model to a region:

* 'SoEDtICoS Share of Electricity Demand that Is Cost of Service'
* 'SoCoSGFCAbP Share of Cost of Service Generation Fixed Costs Allocated by Peak'
* 'BPVCaBR Boolean Price Vehicle Charging at Building Rates'
<!-- TODO: BGSREP is on the local branch claude/issue-438-regulated-tariffs-39a43c, not on develop: keep this text only if that branch merges (#438) -->
* 'BGSREP Boolean Government Sets Retail Electricity Prices'
* 'SYSoESCNR Start Year Share of Electricity Supplier Costs Not Recovered' (read only when BGSREP is 1)
* 'SoEDaDVbECG Share of Electricity Delivered at Distribution Voltage by Electricity Customer Group'
* 'IEPRbIC Industrial Electricity Price Ratio by Industry Category'
* 'Repayment Period for Capacity Market Charges' (a constant of 3 years in the model file)

## Adapting to Another Region

* Set 'SoEDtICoS' to the share of the region's electricity demand that is served under cost-of-service ratemaking. Use 0 for a fully market-priced system and 1 for a fully regulated one.
* Replace 'IEPRbIC' with the region's ratios of each industry's electricity price to the industry average. If no data exist, set every ratio to 1, which gives one industry price.
* Review 'SoEDaDVbECG' for the region's typical service voltages by customer group.
* Keep 'SoCoSGFCAbP' at 1 unless the region's regulators give part of generation fixed costs to energy.
* The start-year electricity prices by sector come from the BAU pretax fuel price input for electricity on the [Fuels](fuels) page.
<!-- TODO: BGSREP is on the local branch claude/issue-438-regulated-tariffs-39a43c, not on develop: keep this text only if that branch merges (#438) -->
* If the government sets retail electricity tariffs, set 'BGSREP' to 1, fill the electricity rows of the BAU pretax fuel price input with the tariff path for every year, and set 'SYSoESCNR' to the share of suppliers' start-year costs that tariffs did not cover (0 if they covered them, negative if tariffs were above cost).

## Sources

* U.S. Energy Information Administration, Form EIA-861 detailed data, 2024 sales to ultimate customers, https://www.eia.gov/electricity/data/eia861/ (used for the cost-of-service share).
* U.S. Energy Information Administration, Manufacturing Energy Consumption Survey 2022, Table 7.2, https://www.eia.gov/consumption/manufacturing/data/2022/xls/Table7_2.xlsx (used for industry price ratios).
* U.S. Census Bureau, 2022 Economic Census, Summary Statistics for the U.S. (mining table EC2221BASIC), https://data.census.gov/table/ECNBASIC2022.EC2221BASIC (used for mining price ratios and for weighting).
* U.S. Energy Information Administration, National Energy Modeling System Electricity Market Module (source/uefp.f and input/emm/efpall.txt, AEO2026), https://github.com/EIAgov/NEMS (precedent for allocating generation fixed costs by peak).
* U.S. Energy Information Administration, National Energy Modeling System Electricity Market Module documentation (AEO2025, section 5.3), https://www.eia.gov/outlooks/aeo/nems/documentation/electricity/pdf/EMM_AEO2025.pdf (distribution cost allocation).
* Pacific Gas and Electric Company, 2023 General Rate Case Phase II, Exhibit PG&E-4 appendices, https://docs.cpuc.ca.gov/PublishedDocs/SupDoc/A2409014/8739/587205735.pdf (service voltage evidence for the distribution voltage shares).
* NREL, "There's No Place Like Home: Residential Parking, Electrical Access, and Implications for the Future of Electric Vehicle Charging Infrastructure," https://docs.nlr.gov/docs/fy22osti/81065.pdf (share of passenger car charging at private chargers).

---
*This page was last updated in version 5.0.0.*
