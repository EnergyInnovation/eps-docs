---
title: Industrial Combined Heat and Power
---
## General Notes

Many industrial plants make steam or hot water in boilers.  A combined heat and power (CHP) system makes electricity first and then uses the exhaust heat for the same steam, so one fuel supply provides both.  The Energy Policy Simulator (EPS) tracks industrial CHP in two parts:

* **Existing CHP.**  Each industry starts the run with a share of its heat fuel burned in CHP systems.  The electricity and useful heat those systems make follow the heat fuel as policies change it.  When a policy electrifies, shrinks or switches the heat that CHP serves, the electricity the CHP no longer makes is bought from the grid instead.
* **Conversion of boilers to CHP.**  Industries can convert steam boilers to CHP when the conversion pays back, or when a policy requires it.  A converted boiler keeps supplying the same heat, burns extra fuel to make electricity, and cuts the plant's purchases from the grid by that amount.

The structure is the same in every region.  The equations treat CHP identically everywhere, and all of the numbers (how much CHP exists, what it costs, which processes it can serve) are input data.  In the U.S. EPS, those inputs come from the sources listed in the Input Data section.

The calculations are on the 'Industry - CHP' view.  They connect to the 'Industry - Main' view (heat fuel use and electricity use), the 'Industry - Cash Flow' view (capital, operating cost, standby charges and subsidies), the 'Electricity Supply - Main' and 'Electricity Supply - BAU' views (hourly electricity demand), and the 'District Heating' view (CHP that supplies district heat).  The four policy levers are described on [Industrial Combined Heat and Power Policies](industrial-chp-policies).  The measure-based structure that conversion copies is described on [Industry - Efficiency Measures and Equipment](industry-efficiency-measures#waste-heat-recovery-and-process-efficiency-measures).

<!-- SCREENSHOT NEEDED: View "Industry - CHP" in EPS.mdl 5.0.0, overview of the whole view, showing the existing CHP block, the conversion block, the standby charge block and the grid sales block. Suggested filename: industry-chp-Overview.png -->

### What Counts as CHP in the Electricity Totals

Industrial electricity use in the EPS means electricity bought from the grid.  Electricity that a plant makes and uses itself is not part of the industrial electricity total, and the fuel burned to make it is already part of the industry's fuel use for energy.  CHP therefore enters the model only where it changes what the plant buys from the grid, what fuel it burns, or what the plant sells to the grid.

Industrial CHP is also left out of the inputs that describe the grid's own power plant fleet, so the electricity sector does not count industrial CHP generation twice.  In the U.S. EPS, the workbooks for start-year capacity and heat rates ('BHRaSYC'), planned additions ('BPMCCS'), planned retirements ('BCRbQ') and the capacity factor calibration ('HYECFCA') all filter out the industrial sector plants in EIA's plant data.  They keep the CHP plants of utilities and independent power producers, which the electricity sector counts.

## Existing CHP

### What Each Industry Starts With

Three inputs describe the CHP that exists in the start year, by industry and by fuel:

* 'SYICFU Start Year Industrial CHP Fuel Use': the fuel burned in CHP systems.  It covers both the fuel that makes electricity and the fuel that makes heat.
* 'SYICEG Start Year Industrial CHP Electricity Generation': the net electricity the systems generate.
* 'SYICUHO Start Year Industrial CHP Useful Heat Output': the useful heat the systems deliver.

From these the model finds two ratios.  'Industrial CHP Electricity Output per Unit Fuel' is generation divided by fuel use, and 'Industrial CHP Useful Heat Output per Unit Fuel' is useful heat divided by fuel use.  Both stay fixed for the whole run.

### How Existing CHP Follows Heat Fuel

CHP can serve only some processes.  The input 'ICEP Industrial CHP Eligible Processes' marks, by industry and process, where CHP can supply the heat (1) and where it cannot (0).  'Industrial CHP Eligible Heat Fuel Use' is the combustion fuel that the industry uses in those processes, taken from 'Industrial Equipment Energy Use by Fuel Type and Process'.  Electricity and purchased heat are excluded, because a CHP system cannot burn them.

In the start year, the model divides each industry's CHP fuel use by its eligible heat fuel use.  The result is 'BAU Fraction of Eligible Heat Fuel Used in CHP' (by industry and fuel).  It is capped at 1.  Where the input reports more CHP fuel than the model's industry burns in the eligible processes, the cap scales that CHP down to fit.  The fraction is then held for the whole run, in the BAU case and in the policy case.

'Industrial CHP Fuel Use at BAU CHP Share' is that fraction times the eligible heat fuel use of the year, in the policy case.  'BAU Industrial CHP Fuel Use' is the same calculation with the BAU heat fuel use.  The result is that existing CHP keeps its share of the heat fuel:

* If a policy electrifies the heat that CHP serves, or makes that heat more efficient (for example with waste heat recovery or process efficiency measures), the heat fuel falls and CHP fuel use falls with it.
* If heat switches from one combustion fuel to another, CHP follows the fuel, using the fraction held for each fuel.  A fuel with no CHP in the start year has a fraction of zero, so heat that switches to such a fuel carries no CHP.

Generation and useful heat follow the fuel: 'Industrial CHP Electricity Generation' multiplies each fuel's CHP use by its electricity output per unit of fuel, and 'Industrial CHP Useful Heat Output' multiplies it by the useful heat per unit of fuel.  'BAU Industrial CHP Electricity Generation' does the same for the BAU case.

### Lost Onsite Generation

Because industrial electricity in the input data is grid electricity only, CHP output that falls (or rises) relative to BAU changes what the plant buys from the grid.  'Change in Industrial Grid Electricity Use due to CHP' is BAU CHP generation minus policy-case generation, converted to BTU, by industry.  It is positive when the policy case generates less than BAU.

The model uses this change in two places:

* It is added to the industry's electricity use in 'Industrial Fuel Use for Energy before CCS and Methane Capture' (through 'Change in Industrial Fuel Use due to CHP'), so it is counted in the industry's electricity use, in fuel spending and in total electricity demand.
* In the hourly electricity demand, it is added as a flat block.  The model assumes that CHP runs evenly all year, so it spreads the annual amount equally over every modeled hour with 'Flat Hourly Load Factor'.  The block goes through the same gross-up for transmission and distribution losses and plant own use as the other demand.  The rest of the industry's electricity use keeps its usual hourly shape; only this change is flat.

### Grid Sales

Some CHP output is sold or transferred off site.  The input 'SoICGStG Share of Industrial CHP Generation Sold to Grid' gives, by industry, the share of CHP generation that leaves the plant.  'Industrial CHP Electricity Sold to Grid' is BAU CHP generation times that share, and it is the same in the policy case.

Because the grid's own fleet inputs leave out industrial CHP, the electricity it sells is not in the fleet and has to be taken off the demand that the fleet serves.  Both 'Total Electricity Demand by Hour before Net Imports' and its BAU twin subtract the sold amount, spread flat over the hours.  The subtraction comes after the gross-up for losses and own use.  The sales are held at the BAU amount for a reason: if a policy changes CHP output, the model books the whole change to the plant's own purchases, so the grid still sees the change once.

Because the sales are subtracted in both cases, the policy case still equals BAU exactly when no policy is set.

## Conversion of Boilers to CHP

### What Can Be Converted

The conversion option replaces steam boilers with CHP.  The input 'ICTPS Industrial CHP Technical Potential Share' gives, by industry, the share of the industry's heat fuel not already in CHP that serves conventional steam boilers.  'Industrial CHP Conversion Potential' is the eligible heat fuel use, less the fuel that existing CHP uses at its BAU share, times that share, by industry and fuel.  The potential is worked out each year from the heat fuel the industry uses that year, so it shrinks if the industry electrifies its heat.

An industry with a technical potential share of zero cannot convert.  In the U.S. data, the share divides boiler fuel by boiler plus process heating fuel, including heat above 500 C, so it understates the boiler share of the lower-temperature heat that it is applied to.

### A New CHP System

A converted boiler keeps making the same heat.  Four inputs describe what CHP adds to it:

* 'ICEpUCHF Industrial CHP Electricity per Unit Converted Heat Fuel': the electricity the CHP system makes for each unit of boiler fuel it replaces.  This is a time series.
* 'ICIHR Industrial CHP Incremental Heat Rate': the extra fuel burned for each unit of electricity, on top of the boiler fuel the system replaces.  This is a time series.
* 'ICBEB Industrial CHP Boiler Efficiency Basis': the efficiency of the boiler that the CHP system replaces.  The model uses it to count the useful heat of converted systems: the converted fuel times this efficiency.
* 'ICEL Industrial CHP Equipment Lifetime': the years a conversion lasts.

'Industrial Heat Fuel Converted to CHP' is the conversion potential times the share of the potential that has been deployed.  'Industrial CHP Electricity Generation from Converted Heat' is the converted fuel times the electricity per unit of converted fuel.  'Additional Fuel Used by Converted CHP Systems' is the converted fuel times that electricity times the incremental heat rate.  It is burned in the same fuel as the heat it joins.  It is added to the industry's fuel use through 'Change in Industrial Fuel Use due to CHP'.

The electricity that converted CHP makes also reduces grid purchases, through the lost generation calculation above (it enters with the opposite sign).  The extra fuel and the lower electricity purchases are therefore both visible in the industry's fuel use and spending.

### Deciding Whether to Convert

Conversion follows the same pattern as waste heat recovery measures.  Each industry's potential is split into five cost levels ('Measure Cost Level'), each holding a share of the potential ('MCLS Measure Cost Level Share') and multiplying the cost by a factor ('MCLM Measure Cost Level Multiplier').  The multipliers affect only the adoption decision.

The model estimates the yearly value of converting one unit of boiler fuel ('Industrial CHP Conversion Value per Unit Converted Heat Fuel'):

electricity per unit of converted fuel x (the industry's electricity price x (1 minus the standby charge share) minus the incremental heat rate x the blended price of the industry's heat fuel minus the operating and maintenance cost per unit of electricity, plus any production subsidy per unit of electricity)

The electricity price is the current-year price that the industry pays ('Industrial Fuel Cost per Unit Energy', which includes taxes), and the fuel price is 'Blended Industrial Heat Fuel Cost per Unit Energy', the average price of the fuels that the industry burns for heat, also including taxes.  Both are the prices of this year, with no look ahead.  The standby charge share is described below.  The operating and maintenance cost per unit of electricity comes from 'ICOMC Industrial CHP OM Cost per Unit Generation'.

The capital cost per unit of converted fuel ('Industrial CHP Conversion Capital Cost per Unit Converted Heat Fuel') is the electricity per unit of converted fuel times 'ICCCpUAG Industrial CHP Capital Cost per Unit Annual Generation', the installed cost for each unit of yearly generation.  A capital subsidy lowers it for the adoption decision ('Industrial CHP Conversion Capital Cost after Capital Subsidy').  The cash flows use the gross cost.

The simple payback ('Industrial CHP Conversion Simple Payback Period') is the cost-level multiplier times the capital cost after subsidy, divided by the yearly value.  If the value is zero or negative, or the payback exceeds ten years, the model sets it to ten years.  The model also finds the payback at BAU prices, with BAU standby charges and no subsidy ('Industrial CHP Conversion Simple Payback Period at BAU Prices').

Firms differ in how long a payback they accept, as described for waste heat measures.  The input 'PAC Payback Acceptance Curve' has a separate row for industrial CHP conversion.  The newly worthwhile tranche ('Industrial CHP Conversion Tranche Economically Deployable') is the increase in the share of firms that accept the payback, relative to the payback at BAU prices, divided by the gap between the share that accepts a zero-year payback and the share that accepts the BAU payback.  It is zero when prices and subsidies are at BAU.  The CHP growth that is already in the BAU input data is not counted again.

### Deployment Over Time

The deployed share of the potential is tracked by industry and cost level ('Deployed Fraction of Industrial CHP Conversion Potential') as a stock.  It grows with new conversions and falls when conversions reach the end of their lifetime, exactly one lifetime after they were installed ('Industrial CHP Conversion Retired This Year').

New conversion ('New Industrial CHP Conversion This Year') aims at a target share.  The target is the larger of the economic tranche and the user's minimum, 'Min Fraction of Industrial CHP Conversion Potential Deployed', after the policy implementation schedule is applied.  The minimum is a standard: it requires the share of the potential to be converted whether or not conversion pays back.  The model closes the gap between the target and the amount deployed.  It starts only a fixed share of each year's unmet economic tranche, set by 'SoCEMDSiaY Share of Cost Effective Measure Deployment Started in a Year' (one fifth per year in the U.S. data).  The minimum is met in full each year.  Worn-out conversions are replaced in full whenever the target still calls for it.  An industry with a technical potential share of zero converts nothing, whatever the minimum.

<!-- SCREENSHOT NEEDED: View "Industry - CHP" in EPS.mdl 5.0.0, conversion block, showing 'Industrial CHP Conversion Potential', 'Industrial CHP Conversion Value per Unit Converted Heat Fuel', 'Industrial CHP Conversion Simple Payback Period', 'PAC Payback Acceptance Curve', 'Industrial CHP Conversion Tranche Economically Deployable', 'New Industrial CHP Conversion This Year', 'Deployed Fraction of Industrial CHP Conversion Potential', 'Industrial Heat Fuel Converted to CHP'. Suggested filename: industry-chp-Conversion.png -->

## Standby Charges

A plant that generates its own electricity still relies on the grid when its generator is down, and many utilities bill such plants a standby charge for keeping that capacity ready.  The input 'ICSCS Industrial CHP Standby Charge Share' gives the charge as a share of the industrial electricity price, for each unit of electricity that CHP generates.  The standby reform lever ('Perc Reduction in Industrial CHP Standby Charges', after the schedule) cuts the charge: 'Industrial CHP Standby Charge Share after Policies' is the input share times one minus the reduction.  The input and the lever each have a single value for the whole region.

The standby charge enters in two places:

* The value of converting a boiler counts the charge, so a lower charge shortens the payback.
* The industry's electricity spending changes with the charge.  'Change in Industrial CHP Standby Charges' is the electricity price times (the share after policies times policy-case CHP generation, minus the input share times BAU CHP generation).  It is added to the industry's electricity spending in 'Amount Spent on Industry Fuels', so the industry pays it and electricity suppliers receive it.

The charges that the BAU fleet already pays are inside the electricity price data, so the model books only the change, and the BAU case does not include this term.  The price in both terms is this year's policy-case price, so a change in the price alone does not change standby payments.

## Cash Flows

The cost of converting boilers is counted with the cost of waste heat recovery and process efficiency measures, in the same variables:

* **Capital spending.**  'New Industrial CHP Conversion Capital Expenditures' is the newly deployed share (summed over cost levels) times the conversion potential times the gross capital cost.  It is part of 'New Measure Capital Expenditures', so it is financed, repaid and counted in the industry's capital spending as the measures are (see [Industry - Efficiency Measures and Equipment](industry-efficiency-measures#cash-flows-for-measure-equipment)).
* **Operating and maintenance cost.**  'Industrial CHP Conversion OM Expenditures' is the electricity that converted CHP generates times the cost per unit of electricity.  It is part of 'Measure OM Expenditures'.
* **Subsidies.**  'Industrial CHP Capital Subsidy Amount Paid' is the new capital spending times the subsidy share, and it is part of 'Measure Capital Subsidy Amount Paid'.  'Industrial CHP Production Subsidy Amount Paid' is the electricity from converted CHP times the production subsidy, and it is part of 'Measure Performance Subsidy Amount Paid'.  Only converted CHP earns the production subsidy, not CHP that exists in BAU.  The government pays both, and funds them as it funds the measure subsidies (see 'GRA for Industry Efficiency Measure Subsidies').
* **Fuel and electricity.**  The extra fuel, the lower electricity purchases and the standby charges flow through the industry's fuel spending, as described above.

## Outputs

The model reports total industrial CHP electricity generation, generation by industry, electricity sold to the grid, useful heat output, and fuel use by fuel ('Output Industrial CHP Electricity Generation', 'Output Industrial CHP Electricity Generation by Industry', 'Output Industrial CHP Electricity Sold to Grid', 'Output Industrial CHP Useful Heat Output', 'Output Industrial CHP Fuel Use by Fuel').  'Output Industrial CHP Electricity Generation in BTU' reports generation in BTU.

## District Heat CHP

CHP that supplies district heat is handled on the [District Heating](district-heating) page.  It uses its own availability factor, described there, which scales the district heat supplied by CHP by last year's generation from the power plant types that supply it.

## Input Data

The following input folders are used on this page.  Each workbook has an About tab with the full sources.  Staff should check each source against the primary document before citing it.

| Variable | Folder | What it holds | Source in the U.S. EPS |
| --- | --- | --- | --- |
| 'SYICFU', 'SYICEG', 'SYICUHO' | `InputData/indst/ICHP` | 2024 CHP fuel use, net generation and useful heat, by industry and fuel | U.S. Energy Information Administration (EIA), Form EIA-923 2024 final data, industrial cogeneration plants of 1 MW and larger.  Useful heat is the fuel that EIA allocates to heat times 0.8 |
| 'ICEP' | `InputData/indst/ICHP` | Processes CHP can serve, by industry | Heat bands up to 500 C; all five heat bands for glass, cement and iron and steel, where nearly all heat is above 500 C |
| 'SoICGStG' | `InputData/indst/ICHP` | Share of CHP generation sold or transferred off site, by industry | EIA Manufacturing Energy Consumption Survey (MECS) 2022, Table 11.1; EIA Annual Energy Outlook (AEO) 2026, Table 34 for industries outside manufacturing |
| 'ICTPS' | `InputData/indst/ICHP` | Share of non-CHP heat fuel that serves conventional boilers, by industry | EIA MECS 2022, Table 5.2; zero outside manufacturing |
| 'ICEpUCHF', 'ICIHR', 'ICCCpUAG', 'ICOMC' | `InputData/indst/ICHP` | Electricity per unit of converted fuel, incremental heat rate, installed cost per unit of yearly generation and operating cost, as time series | EIA and DNV, *Distributed Generation, Battery Storage, and Combined Heat and Power System Characteristics and Costs in the Buildings and Industrial Sectors* (2024), 40 MW gas turbine prototype; 2050 values from AEO 2026 Industrial Demand Module, Table 10; costs in 2012 dollars |
| 'ICSCS', 'ICBEB', 'ICEL' | `InputData/indst/ICHP` | Standby charge share, boiler efficiency basis, equipment lifetime | Standby charges of 10 percent of the industrial electricity price and a boiler efficiency of 0.8 (EIA Industrial Demand Module documentation, 2025); lifetime of 30 years from the 40 MW gas turbine prototype |
| 'PAC Payback Acceptance Curve' | `InputData/indst/PAC` | Share of firms that accept each payback, with a row for industrial CHP conversion | Anderson and Newell (2004); Muthulingam et al. (2013).  The CHP row has the same values as the waste heat and process efficiency rows |
| 'BESSDHC' | `InputData/dist-heat/BESSDHC` | Power plant types that supply district heat CHP | See [District Heating](district-heating) |

In the U.S. data, the CHP systems that the model counts burn about 2.6 quadrillion BTU of fuel a year (2024) and generate about 125 terawatt-hours.  Chemicals, pulp, paper and printing, and refined petroleum and coke account for about 89 percent of the generation.  About 27 terawatt-hours, or 22 percent, is sold or transferred off site.  A new CHP system makes about 0.83 BTU of electricity for each BTU of boiler fuel it replaces.  The installed cost is about 139 dollars (2012 dollars) per megawatt-hour of yearly generation in 2022 and 136 in 2050, and operating and maintenance cost is about 8 dollars per megawatt-hour.  These totals are the inputs as entered, before the model caps CHP fuel at the eligible heat fuel (the workbook puts the effect of the cap at under 2 terawatt-hours).  About 6 terawatt-hours of reported generation is left out of the inputs: the part made from waste heat and purchased steam, which burn no fuel, and from blast furnace and coke oven gas, which the EPS counts inside the coal used as steelmaking feedstock, plus a few plants with no industry code.

### Using the Structure in Another Region

To use the structure in another region, replace the start-year fuel, generation and heat rows with that region's plant or national CHP statistics, set the grid sales and technical potential shares, and make sure the region's electricity fleet inputs leave out industrial CHP.  Leaving 'SYICFU' at zero turns off the existing CHP accounting.  The conversion option then starts from no CHP.

---
*This page was last updated in version 5.0.0.*
