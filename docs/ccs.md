---
title: Carbon Capture and Sequestration
---

## General Notes

The carbon capture and sequestration (CCS) sheet handles the calculations that decide how much CO<sub>2</sub> is captured and stored, the amount of fuel burned to power the capture equipment, the cost of the capital equipment, the operating and maintenance (O&M) costs, the transportation and storage costs, and the subsidies paid for capture. Final emissions and cash flow calculations are not conducted on the CCS sheet; its purpose is to do supporting calculations for the other sectors. Italics, which are used in the model (in all sheets) to denote when a variable is going to or coming from a different sector of the model, are useful for seeing which results on the CCS sheet are used on other sheets.

Three sectors capture CO<sub>2</sub> in the EPS, and the CCS sheet treats them in three different ways.

* **The [electricity sector](electricity-sector-main)** captures CO<sub>2</sub> at CCS-equipped power plants. These are separate power plant types in the electricity source list: hard coal with CCS, natural gas combined cycle with CCS, biomass with CCS, and lignite with CCS. They can be built new, or made by retrofitting existing hard coal, natural gas combined cycle, biomass or lignite plants. How much is built or retrofitted is decided on the electricity pages. The CCS sheet works out how much CO<sub>2</sub> each type stores per MWh, and the transportation, storage and subsidy amounts that go with it.
* **The [industry sector](industry-ag-main)** captures CO<sub>2</sub> in each of its industry categories, separately for energy-related (combustion) emissions and for process emissions. The amount captured is set on this sheet, by a cost-based retrofit calculation and an optional minimum-share policy lever. Two industries are partly handled by their own modules: iron and steel (see [Industry - Steel](industry-steel)) and the cement and other nonmetallic minerals category (see [Industry - Cement](industry-cement)). For these two, the modules add their own captured tons, and this sheet's calculation covers the rest of the category.
* **The [hydrogen sector](hydrogen-supply)** captures CO<sub>2</sub> on blue hydrogen, which is hydrogen made from natural gas with CCS. The quantity follows from how much hydrogen the hydrogen sector makes by that pathway.

All three feed the same total, which drives the learning curve for CCS equipment costs (see [Endogenous Learning](endogenous-learning)). The same captured tons, together with the tons removed by [direct air capture](geoengineering), also set how close the region is to its yearly CO<sub>2</sub> injection capacity, which raises the transportation and storage cost for every sector as the region fills its storage (see "Transportation and Storage Costs" below). Everything described here applies to any EPS region. Where the text names input data values, they are the values in the U.S. EPS.

<a id="ccs"></a>

## Quantity of CO<sub>2</sub> Sequestered

We start by calculating the amount of CO<sub>2</sub> sequestered by sector. The approach varies by sector.

### Industry: CCS Retrofits Driven by the Value of Capture

Industry capture is subscripted by industry category and by emissions type (energy-related or process emissions). For each combination, we track the fraction of the category's CO<sub>2</sub> that is captured. We build that fraction from three pieces: capture already operating at the start of the model run, capture that becomes worthwhile because of prices and subsidies (the "economically driven" part), and an optional policy minimum.

<!-- TODO: screenshot may need replacement — the fraction-of-potential structure now holds the retrofit supply curve, the deployment conveyor and the BAU twin -->
![fraction of potential CCS achieved](/img/ccs-FractionOfPotential.png)

<!-- SCREENSHOT NEEDED: View "Carbon Capture & Sequestration" in EPS.mdl 5.0.0, showing 'Value of CCS', 'CCS Retrofit Capacity Desired', 'Demand for CCS Not Already Existing or In Progress', 'CCS Retrofit Capacity Construction Started This Year', 'Total Deployed and Under Construction CCS', 'CCS Retrofit Capacity in Conveyor', 'Cumulative CCS Retrofit Capacity Built During Model Run' and 'Economically Driven Fraction of CO2 Captured by Industry Category'. Suggested filename: ccs-RetrofitDeployment.png -->

<!-- SCREENSHOT NEEDED: View "Carbon Capture & Sequestration" in EPS.mdl 5.0.0, showing the storage cost structure: 'BCSIC BAU CO2 Storage Injection Capacity', 'CO2 Storage Injection Capacity', 'This Year CO2 Injected into Storage', 'Last Year CO2 Injected into Storage', 'Expected CO2 Storage Utilization', 'Target CO2 Storage Cost Multiplier', 'Smoothed CO2 Storage Cost Multiplier', 'CO2 Storage Cost Multiplier', 'CCS Transportation and Storage Costs after Storage Limit', 'CCS Storage Scarcity Premium' and 'CO2 Stored above Injection Capacity', with the BAU twins. Suggested filename: ccs-StorageCostCurve.png -->

**The starting level.** Input data ('BFoCPAbI BAU Fraction of CCS Potential Achieved by Industry') give the fraction of each category's CO<sub>2</sub> that is already captured. We read the start-year value once, as 'Start Year BAU Fraction of CCS Potential Achieved by Industry Sector'. In the U.S. EPS, this input is built from the International Energy Agency (IEA) CCUS Projects Database (capacity proposed through 2032), adjusted from proposed to completed capacity using Bloomberg New Energy Finance data, with capacity factors from the IEA and the U.S. Department of Energy.

**The value of capture.** We compute 'Value of CCS' for each industry category and emissions type, in dollars per metric ton of CO<sub>2</sub>e. It adds up what a plant gains for each ton it captures:

* the carbon tax it avoids: the carbon tax rate for the industry sector, times the share of the category that is subject to the tax. For process emissions, this term is zero when the category's process emissions are exempt from the carbon tax ('Does Carbon Tax Exempt Process Emissions This Year'), because there is then no tax to avoid;
* the per-ton CCS subsidy for that category ('Industry Sector CCS Subsidy by Industry Category', described under "CCS Subsidies" below);
* the subsidy on transportation and storage costs ('Industrial CCS Transportation and Storage Subsidy', described under "Transportation and Storage Costs" below); and
* for the chemicals category only, the price that the chemicals carbon-intensity standard puts on carbon (see [Industry - Chemicals](industry-chemicals)).

Because the carbon tax term uses coverage, an industry that is only partly covered by the tax sees only that share of the tax rate as a gain from capturing.

**The supply curve.** Input data ('CECRCbI Cost Effective CCS Retrofit Capacity by Industry') give, for each category and emissions type, a lookup curve. The horizontal axis is a cost in 2012 dollars per metric ton of CO<sub>2</sub> (from $1 to $1,000), and the vertical axis is the share of the category's CO<sub>2</sub> that could be captured by retrofitting existing plants at that cost or less. 'CCS Retrofit Capacity Desired' reads the curve at the value of capture less 'CCS Storage Scarcity Premium'. The curve's cost already includes the base transportation and storage cost, so only the extra cost that comes from nearing the region's CO<sub>2</sub> injection capacity is subtracted (see "Transportation and Storage Costs" below). The premium is zero while the expected use of injection capacity is at or below 75 percent in the U.S. input data. If the value of capture less the premium is zero or negative, no retrofit capacity is desired. A higher carbon tax or subsidy raises the value of capture, which moves the reading up the curve and makes more of the category's CO<sub>2</sub> worth capturing.

In the U.S. EPS, the curve for refining, for oil and gas process emissions, for chemicals process emissions, and for cement and steel process emissions comes from plant-level data. All the other industries share one generic curve. The sources are the National Energy Technology Laboratory (NETL) retrofit database and capture cost report, EPA's facility-level greenhouse gas data (for the steel mills), and a published study of refinery capture costs (see the table at the end of this page).

<!-- TODO: P1 input-review row 1: the workbook describes the curve's cost axis as upfront capital per annual tonne and a stale 1.21 tax gross-up from an older copy remains in the generic curve, while the model compares the curve with a value in dollars per ton — the input description changes if the curve is rebuilt on a levelized basis -->

**How fast capture is built.** Capture is not built all at once, because plants take time to decide, permit and build. We use three steps.

1. We find the demand that is not already met or under construction ('Demand for CCS Not Already Existing or In Progress'). It is the capacity desired less last year's 'Total Deployed and Under Construction CCS', and it is never negative. The total deployed and under construction starts at the start-year fraction.
2. Each year, construction starts on a share of the gap between the capacity desired and the start-year fraction ('CCS Retrofit Capacity Construction Started This Year'). The share ('SoCECRCSiaY Share of Cost Effective CCS Retrofit Construction Started in a Year') is an input. The U.S. EPS uses 0.2, so the full gap would be started over five years. The amount started cannot exceed the unmet demand from step 1.
3. Construction takes time. 'CCS Retrofit Capacity in Conveyor' delays each year's construction starts by 'CRDT CCS Retrofit Deployment Time' (by industry category and emissions type; 5 years in the U.S. EPS), so the capacity that finishes in a given year is the amount that started that many years earlier. 'Cumulative CCS Retrofit Capacity Built During Model Run' adds the finished capacity year by year.

'Economically Driven Fraction of CO2 Captured by Industry Category' is the start-year fraction plus the cumulative capacity built. Because construction starts are never negative and are measured against everything already deployed or under construction, capture capacity does not shrink if the value of capture later falls. Each year's decision uses that year's value of capture; the model does not look ahead to future taxes or subsidies.

The BAU case has its own copy of this whole structure, using the BAU carbon tax rate, the BAU process emissions exemption ('BEPEfCT Boolean Exempt Process Emissions from Carbon Tax'), the BAU CCS subsidy, the base transportation and storage subsidy and the BAU storage scarcity premium ('BAU Value of CCS', 'BAU CCS Retrofit Capacity Desired', and so on).

### The Policy Minimum and the Maximum Capturable Fraction

A policy lever, 'Industry Sector Minimum Fraction of CCS Achieved', sets a minimum share of CO<sub>2</sub> that must be captured, by industry category and emissions type. The policy implementation schedule phases the lever in, as for other levers ('Industry Sector Minimum Fraction of CCS Achieved This Year'). The fraction captured is the larger of the economically driven fraction and this minimum, capped by 'Max Capturable Fraction of Industry CO2':

'Fraction of CO2 Captured by Industry Category' = MIN('Max Capturable Fraction of Industry CO2', MAX('Economically Driven Fraction of CO2 Captured by Industry Category', 'Industry Sector Minimum Fraction of CCS Achieved This Year'))

If cost-based deployment already exceeds the minimum, the minimum has no effect. Capture forced by the minimum is not added to the deployment tracking above, so the cost-based retrofit calculation keeps running as if the minimum were not there. Capital costs for capture above the level installed last year are paid either way (see "Capital Costs of CCS Equipment" below).

<!-- TODO: screenshot may need replacement — 'Fraction of CO2 Captured by Industry Category' replaces the product of the fraction of potential achieved and the capture potential, and now includes the maximum capturable fraction -->
![fraction of CO2 captured](/img/ccs-FractionCO2Captured.png)

The cap is 1 (all of the category's CO<sub>2</sub>) everywhere except for chemicals process emissions. There, the cap leaves out the diffuse CO<sub>2</sub> from oxidizing feedstock carbon, which a capture plant cannot reach. The chemicals module calculates it ('Max Capturable Fraction of Chemicals Process CO2'; see [Industry - Chemicals](industry-chemicals)). The BAU case has its own cap ('BAU Max Capturable Fraction of Industry CO2'), and its fraction captured ('BAU Fraction of CO2 Captured by Industry') is the smaller of that cap and the start-year fraction plus the BAU cumulative retrofit capacity built. There is no minimum-share lever in the BAU case.

We multiply the fraction of CO<sub>2</sub> captured by the amount of CO<sub>2</sub> emissions from each industry. For process emissions, the emissions are 'Process Emissions before CCS'. For energy-related emissions, they are the CO<sub>2</sub> from the fuel burned, including the fuel burned to power the capture equipment (see "Fuel Used to Power the Sequestration Process" below). Only CO<sub>2</sub> is captured; the captured amounts for other pollutants are zero.

<!-- TODO: screenshot may need replacement — the iron and steel and cement branches now add the production-pathway modules' captured tons -->
![amount of industry sector CO2 captured](/img/ccs-AmountIndustryCO2Captured.png)

### Cement and Iron and Steel

Two industries have production-pathway modules that decide their own capture, and the CCS sheet treats them as exceptions to the fraction-based approach.

For iron and steel, the fraction above applies only to the CO<sub>2</sub> outside the steel module: the emissions before CCS, less the module's process CO<sub>2</sub> or combustion CO<sub>2</sub>, floored at zero. We then add the tons that the steel module captures ('Steel Module CO2 Captured by Emissions Type', from its capture route and its blast furnace retrofits). See [Industry - Steel](industry-steel).

<!-- TODO: verify what the iron and steel row of the CECRCbI process curve (0.595 maximum) represents for the residual that the generic fraction applies to, now that the steel module reads its own retrofit curve ('SCRSbVoC') from the same workbook -->

Cement kilns are an exception in the same way. The fractions above apply to the cement and other nonmetallic minerals category outside the cement kilns (lime, gypsum, ceramics and similar products). The cement module determines capture at cement kilns, through its two production pathways with carbon capture, and we add the captured process and kiln combustion CO<sub>2</sub> ('Cement Process CO2 Captured by Pathway Capture' and 'Cement Combustion CO2 Captured by Pathway Capture') to the category's sequestered CO<sub>2</sub> here. The generic CCS calculations below then work out transportation and storage, per-ton subsidies, O&M, capture energy and the tax rebate for these tons. The module books the capital cost of capture equipment itself, so the CCS sheet subtracts this year's change in the module's captured tons from the increase in sequestered CO<sub>2</sub> before sizing new capture equipment spending ('Cement Module Change in CO2 Captured by Emissions Type'). The steel module's capture route is treated the same way ('Steel Module Change in CO2 Captured by Pathway Capture'). The installed-capacity stock that the increase is measured against ('Last Year Potential Pollutants Sequestered by Industry Sector') grows only by the reduced amount. The module's tons therefore count as growth in the following year, and the CCS sheet then books capture equipment for them at the generic cost. See [Industry - Cement](industry-cement). For the electric kiln with CCS, the capture energy and O&M of those tons use the direct-separation inputs in place of the generic CCS inputs, as the cement page explains.

<!-- TODO: P2 K3: the second capital charge, one year late, on the cement and steel modules' capture increment is confirmed from the 9858f25e equations and is not intended, per the variable comments. Delete the two sentences about the following year above, and the last sentence of Capital Costs of CCS Equipment, if the equation is corrected -->
<!-- TODO: P2 V10: steel and cement module capture capital reads the starting CCS capital cost input, not the learned cost and not the R&D cut (not changed on 9858f25e) — prose changes if corrected -->

### Electricity

Next, we calculate the amount of CO<sub>2</sub> sequestered by the electricity sector. We first find the metric tons CO<sub>2</sub> stored per MWh of electricity generation (subscripted by plant type). This can be calculated using emissions intensities, heat rates, and the capture potential of each CCS-equipped power plant type (i.e., the fraction of total emissions that are captured via CCS). The calculation uses the heat rate of plants built this year. It gives zero for any plant type with a capture potential of zero, which in the U.S. EPS is every type except the four with CCS (each has a capture potential of 95 percent). There is a special input data file to specify the amount of CO<sub>2</sub> stored per MWh of biomass with CCS generation, since biomass plants are often considered zero-emissions technologies for emissions accounting purposes, which can lead to negative emissions for this plant type.

![Co2 per MWh](/img/ccs-CO2perMWh.png)

The [electricity sector](electricity-sector-main) calculations have already determined the amount of electricity generation by each CCS-equipped power plant type. This is multiplied by the CO<sub>2</sub> stored per MWh to find the total amount of CO<sub>2</sub> stored by the electricity sector.

![amount of electricity sector CO2 captured](/img/ccs-AmountElectricityCO2Captured.png)

New CCS plants and retrofits are therefore decided on the electricity pages, not here. A new CCS plant type can be built through the mandated, cost-effectiveness, standards and reliability mechanisms like any other plant type. An existing plant can be retrofitted by a mandated schedule ('BPMCRS BAU Policy Mandated Capacity Retrofit Schedule', or the policy-case schedule when 'Boolean Use Non BAU Mandated Capacity Retrofit Schedule' is on), or when the retrofit is cost-effective. The capacity that can be retrofitted is limited to the surviving capacity of the matching plant type ('Max Capacity Available for CCUS Retrofit'). See [Electricity Sector - Main](electricity-sector-main#ccus-retrofitting-costs) for the retrofit decision.

### Hydrogen

Finally, the hydrogen sector has similarly already calculated the BTUs of fuel consumed to produce blue hydrogen (the 'natural gas reforming with CCS' pathway). Adding the fuel used to run the capture equipment (based on last year's sequestration, which breaks a loop) and multiplying by each fuel's pollutant emissions intensity gives the pre-CCS CO<sub>2</sub> emissions from blue hydrogen production. We then multiply by input data on the average CCS capture potential in the hydrogen sector ('CCP CO2 Capture Potential by Hydrogen Sector', 0.85 in the U.S. EPS) to find the total CO<sub>2</sub> captured ('This Year Pollutants Sequestered by Hydrogen Sector'). Because this follows from how much hydrogen the sector makes by the CCS pathway, hydrogen capture has no retrofit supply curve or minimum-share lever of its own. The hydrogen sector decides how much is made by each pathway (see [Hydrogen Supply](hydrogen-supply)). The hydrogen sector reads the industrial fuel emissions intensities of the cement category as a stand-in, since it has none of its own. The intensities come from one input by pollutant and fuel, so they are the same for every industry category and the choice of category does not change the result. The hydrogen sector pays the transportation and storage cost after the storage limit on these tons, less its subsidy. The same quantities, expressed per unit of new blue hydrogen, enter the cost that guides the choice of production pathway; see [Hydrogen Supply](hydrogen-supply#carbon-capture-on-blue-hydrogen).

![amount of hydrogen sector CO2 captured](/img/ccs-AmountHydrogenCO2Captured.png)

### Totals

We sum up the amount of CO<sub>2</sub> sequestered for each of the three CCS sectors (electricity, industry, and district heat and hydrogen) for use in the [endogenous learning](endogenous-learning) calculations. Hydrogen-sector capture counts toward this total, so capture at blue hydrogen plants lowers the cost of CCS equipment for every sector that uses it. A separate total, 'This Year CO2 Injected into Storage', adds the CO<sub>2</sub> captured by direct air capture ('CO2 Captured via DAC') to the three sectors' captured tons; it measures use of the region's storage (see "Transportation and Storage Costs" below).

<!-- TODO: screenshot may need replacement — the total is now by CCS sector and includes the hydrogen sector -->
![total CO2 sequestered](/img/ccs-TotSequestered.png)

We introduce a one-timestep delay in the sequestration quantities, which will be used to calculate the fuel use for the CCS process (and associated CCS costs), to avoid circularity.  

![one-timestep delay in sequestration quantities](/img/ccs-Delay.png)

## Capital Costs of CCS Equipment

The cost of new CCS capital equipment is based on an endogenous learning curve, so that it is cheaper the more CCS equipment has been deployed.  We use a percentage decline per doubling of capacity to determine the cost of CCS equipment in the current model year relative to the last year.  That is multiplied by the cost of CCS equipment in the last year to find the current year cost.  If the quantity of CO<sub>2</sub> sequestered falls from one year to the next, the equipment cost is held at its prior-year level rather than increasing.  The quantity used for learning includes CO<sub>2</sub> sequestered outside the modeled region (see [Endogenous Learning](endogenous-learning)). The CCS module only calculates the capital equipment costs for the industry and hydrogen sectors, because the capital costs for CCS-equipped power plants are already covered in the [electricity sector cash flows](electricity-sector-cash). The same cost decline applies to the construction cost of CCS-equipped power plants there. The starting cost per metric ton of annual capacity comes from input data, by industry category and emissions type, and for the hydrogen sector. The learning-curve cost is tracked on its own ('Capital Cost of Eqpt to Sequester One Ton of Industry CO2 per Year before RnD' and the hydrogen sector equivalent, with last year's values delayed by one year). The user-specified research and development (R&D) policy that reduces CCS equipment cost is then applied once, on top of that cost, as a percentage cut ('RnD CCS Capital Cost Perc Reduction This Year'). The cut therefore lowers the cost by the lever's percentage and does not compound from year to year. The BAU case has no R&D term.

<!-- TODO: P2 x26#51: CCS learning starts from zero last-year sequestration, which gives a one-time cost drop in the first modeled year on both sides — prose changes if the fix merges -->

Unlike O&M costs, capital equipment costs are only paid on newly-purchased CCS equipment, not on equipment that was installed in a prior model year.  We track the sequestration capacity already installed in each sector as a stock that grows whenever the quantity captured rises above it.  New capital costs are paid only on the amount by which this year's capture exceeds that installed capacity, so a temporary dip in captured tonnage followed by a recovery does not trigger a second purchase of equipment that already exists. This applies to capture forced by the minimum-share lever as well as to capture driven by cost.

This increase is calculated separately for each industry category (for energy-related and process emissions) and for the hydrogen sector, to allow for the possibility that use of CCS is growing in certain industries even as CCS usage remains flat or decreases in others.

![installed CCS capability stocks for industry and hydrogen](/img/ccs-InstalledCapacityStock.png)

CCS usage can decline, for example if the user specifies an increase followed by a reduction in CCS use in their policy settings.  Installed CCS equipment is assumed to persist, because the lifetime of CCS equipment is long (25-40 years) and any preexisting CCS equipment is relatively new, so retirements during the course of the model run are not significant.  Capture that returns to a previously reached level is served by existing equipment and incurs no new capital cost.

![new CCS equipment capital cost](/img/ccs-NewEqptCapCost.png)

The BAU case has its own learning, installed-capacity stock and capital cost variables, so the change in capital spending is the policy case less the BAU case. The [industry cash flow page](industry-ag-cash#ccs-related-cash-flow-impacts) explains how the capital spending is smoothed over time and how the financed share is repaid. For cement kilns and iron and steel, the production-pathway modules book the capture equipment of their own capture pathways, as described above. The CCS sheet leaves those tons out of its capital cost only in the year they are added, and charges generic capture equipment for them in the following year.

## O&M Costs of CCS Equipment

Next, we calculate the O&M costs of CCS. As with the capital cost calculations, we do not calculate electricity sector O&M costs for CCS here since those are already covered in power plant O&M costs. 

We represent the amount of CCS equipment in terms of its sequestration capacity: that is, the amount of equipment necessary to sequester a particular mass of CO<sub>2</sub> per year.

O&M must be paid on all operating CCS equipment.  Therefore, we take the total amount of sequestration occurring in the modeled year and multiply by the O&M cost per ton of CO<sub>2</sub>  sequestered to obtain the total amount of O&M costs incurred in the modeled year. The O&M cost per ton comes from input data, by industry category and emissions type, and for the hydrogen sector. For the electric kiln with CCS in the cement module, the direct-separation O&M cost replaces the generic one for those tons.

![CCS equipment O&M costs](/img/ccs-OMCosts.png)

## Fuel Used to Power the Sequestration Process

We then determine how much of which types of fuels (and electricity) are consumed to power the sequestration process (again, for just industry and hydrogen).  First, we take the total amount of CO<sub>2</sub> sequestered by each sector last year and multiply by the amount of energy needed to sequester one ton of CO<sub>2</sub>, which is read in from input data files (by fuel, industry category and emissions type, and by fuel for the hydrogen sector). The fuel use is also adjusted by the user-selected R&D setting for CCS fuel efficiency. We use last year's sequestration because the capture energy itself creates CO<sub>2</sub> that can be captured, which would otherwise make the calculation circular.

![energy used to power the CCS process](/img/ccs-TotalEnergyNeed.png)

In the U.S. EPS, most industries use 2.6 million BTU of natural gas and about 0.55 million BTU of electricity per metric ton of CO<sub>2</sub> captured, based on the National Petroleum Council capture facility reference costs (Gaffney Cline). Iron and steel and cement instead use NETL 2023 figures of 3.54 million BTU of natural gas and 0.116 MWh of electricity per metric ton, and the hydrogen sector uses NETL 2022 figures (see the input data table below).

The fuel burned to power capture adds to industrial fuel use and emissions (see the [industry sector page](industry-ag-main#fuel-use)). The electricity used by industrial capture is added to the hourly electricity demand of the industry category, using its own hourly load shape ('Adjusted Load Factors for Industrial CCS'), so it counts toward the electricity sector's peak and dispatch. The capture energy of the hydrogen sector is added to the hydrogen sector's fuel use.

## Transportation and Storage Costs

Facilities operating CCS also need to pay transportation and storage costs, which are not typically considered part of capital or O&M costs. These costs accrue per unit of CO<sub>2</sub> captured, and the base cost does not vary by sector. One input ('CCSTaSC CCS Transportation and Storage Costs') gives the base cost per metric ton, by year. In the U.S. EPS, it is $23 per ton in 2021 dollars, converted to 2012 dollars ($19.49), from the Net-Zero America study at Princeton University. The cost that facilities actually pay starts from this base and rises when the region's storage fills up, as described next.

### Cost Rising as Injection Nears Capacity

A region can inject only so much CO<sub>2</sub> into geologic storage each year, because wells have to be permitted and drilled and pipelines built. As use of that yearly capacity approaches its limit, the cheapest storage sites are taken and the cost of transporting and storing each additional ton rises. We represent this with a multiplier on the base cost.

1. **Capacity.** The input 'BCSIC BAU CO2 Storage Injection Capacity' gives the yearly injection capacity in metric tons of CO<sub>2</sub>, by year. In the policy case, the policy lever 'Additional CO2 Storage Injection Capacity' adds to it, phased in by the policy implementation schedule ('Additional CO2 Storage Injection Capacity This Year'). The sum is 'CO2 Storage Injection Capacity'. The BAU case uses the BAU input only. A region with no storage can enter zero capacity; the model then treats storage as far past full and uses the highest multiplier on the curve, which brings the cost to the backstop cost described below (as long as that multiplier times the base cost is at least the backstop).
2. **Use.** 'This Year CO2 Injected into Storage' is the CO<sub>2</sub> captured by the electricity, industry and hydrogen sectors (including the tons captured by the cement and steel modules) plus the CO<sub>2</sub> captured by direct air capture ('CO2 Captured via DAC'). Direct air capture counts toward use of storage even though the cost multiplier does not apply to the direct air capture cost (see [Geoengineering](geoengineering)). Enhanced rock weathering does not need injection and is not counted. 'Last Year CO2 Injected into Storage' is the same total one year earlier.
3. **Expected utilization.** 'Expected CO2 Storage Utilization' is last year's injected CO<sub>2</sub> divided by this year's capacity. We use last year's injection because this year's capture depends on the cost, and power plant dispatch reads the cost within the year, so using this year's tons would create a loop. In the first model year, last year's injection is zero, so a region with any capacity starts at the base cost.
4. **Multiplier.** The input 'CSCbU CO2 Storage Cost Multiplier by Utilization' is a curve that gives the 'Target CO2 Storage Cost Multiplier' for each level of expected utilization. In the U.S. EPS the multiplier is 1 up to 75 percent use, then rises to 1.5 at 85 percent, 2.5 at 92.5 percent, 5 at 100 percent and 10 at 110 percent, and stays at 10 beyond that. The curve is a judgment anchored to other models' storage cost grades, not a fitted curve.
5. **Smoothing.** The multiplier moves toward its target over 'CSCbU CO2 Storage Price Adjustment Time' (2 years in the U.S. EPS), by exponential smoothing starting at the target ('Smoothed CO2 Storage Cost Multiplier'). This stands for multi-year storage contracts and keeps the cost from swinging when last year's use swings. An adjustment time of 0 turns the smoothing off ('CO2 Storage Cost Multiplier').
6. **Cost with the limit.** 'CCS Transportation and Storage Costs after Storage Limit' is the base cost times the multiplier, never below the base cost and never above the backstop cost ('CSCbU CO2 Storage Backstop Cost', by year). The backstop is the price of an outside option that is always available, for example shipping CO<sub>2</sub> to storage in another country. In the U.S. EPS it is $88.17 per ton in 2012 dollars, from the highest-cost storage grade in the GCAM model.

'CCS Transportation and Storage Costs after Storage Limit' replaces the base cost in the electricity sector (cost per MWh and subsidies), the industry sector (costs and subsidies), the hydrogen sector (costs, subsidies and the cost that guides the choice of production pathway), the capture operating costs in the cement and steel modules, and the steel module's blast furnace retrofit decision. The generic industry retrofit decision is the exception: its cost curve already contains the base cost, so it sees only the premium above the base ('CCS Storage Scarcity Premium', the cost after the storage limit less the base cost), which is subtracted from the value of capture. The BAU case has its own copy of each step ('BAU CO2 Storage Cost Multiplier', 'BAU CCS Transportation and Storage Costs after Storage Limit' and so on), reading BAU captured tons and BAU capacity only.

Each facility pays the higher cost, and the payment is booked as revenue to the same recipients as the base cost: for the electricity and hydrogen sectors, to ISIC 352T353 (energy pipelines and gas processing), and for industry, to the ISIC codes in 'SoCTaSCbRIC Share of CCS Transportation and Storage Costs by Recipient ISIC Code' (all of it to ISIC 352T353 in the U.S. input data). The premium is therefore a transfer to the pipeline and storage industry; it does not go to the government.

'CO2 Stored above Injection Capacity' reports any captured CO<sub>2</sub> beyond capacity (and 'BAU CO2 Stored above Injection Capacity' for the BAU case). It is an output only. Some capture does not respond to price: the minimum-share lever, mandated or already built plants, and direct air capture. That capture can exceed capacity, and the model still counts it as stored. The power plants and facilities that capture it pay the capped cost; direct air capture pays no transportation and storage cost.

In the U.S. input data, capacity is 20 million tons per year in 2025, rises in a straight line to 140 million tons in 2030, and then grows 20 percent a year, limited to 0.5 percent of the U.S. storage resource per year, which does not bind before 2050. The values are derived from reported capture and announced projects, not from measured injection capacity, and are set generously on purpose, so that U.S. use stays well below the point where the cost starts to rise in the default and Climate Ambition scenarios. See the sources in the table at the end of this page.

### Subsidies on Transportation and Storage

Each sector has its own subsidy on these costs, so that a policy can support one sector's pipelines and storage without supporting the others. The cost per ton that a sector pays is the cost after the storage limit less the subsidy. The subsidy has two parts: a base subsidy from input data ('CCSTaSC CCS Transportation and Storage Subsidies', a time series, zero in the U.S. input data), and a policy lever that sets a percentage of the remaining cost that the government pays. Because the lever is a percentage of the cost after the storage limit, a lever setting above zero also covers that share of the storage scarcity premium. There are three levers, one each for the electricity, industry and hydrogen sectors ('Perc Subsidy for Electricity Sector CCS Transport and Storage Costs', 'Perc Subsidy for Industry Sector CCS Transport and Storage Costs' and 'Perc Subsidy for Hydrogen Sector CCS Transport and Storage Costs'), each phased in by the policy implementation schedule. For a sector with a base subsidy S, a cost C (after the storage limit) and a lever setting p, the government pays S + (C - S) x p per ton, and the sector pays the rest. The BAU case includes only the base subsidy.

For the industry and hydrogen sectors, we multiply the cost per ton by the amount of CO<sub>2</sub> captured that year ('Industry Sector CCS Transportation and Storage Costs' and 'Hydrogen Sector CCS Transportation and Storage Costs'). For the electricity sector, we have an additional step to calculate the transportation and storage cost per MWh of electricity produced, which is used in the [electricity sector](electricity-sector-main) to help calculate dispatch costs and the levelized cost of new power plants. For the electricity and hydrogen sectors, the cost per ton is floored at zero. The government's payment is booked separately for each sector ('Industry Sector CCS Transportation and Storage Subsidies', 'Electricity Sector CCS Transportation and Storage Subsidies' and 'Hydrogen Sector CCS Transportation and Storage Subsidies'), and the cash flow sheets compare the BAU and policy amounts.

<!-- TODO: screenshot may need replacement — transportation and storage costs and subsidies are now split by sector and include the percentage-subsidy levers -->
![transportation and storage costs](/img/ccs-TransportCosts.png)

<!-- TODO: P2 x06#102/#105: the industry cost per ton is not floored at zero, unlike the electricity and hydrogen cost per ton (inert in the U.S. input data) -->

## CCS Subsidies

The final step in the CCS module is to track the subsidies paid for capture. For each sector, we need the total CCS subsidies paid for use in the respective sectors' cash flow pages. In addition, the electricity sector needs the CCS subsidies per MWh electricity generated for use in the levelized power plant cost calculations. The subsidies on transportation and storage costs are described above. This section covers the per-ton subsidies on capture, which in the U.S. EPS represent the 45Q tax credit.

**Electricity.** We take in input data on BAU CCS subsidies by power plant type in terms of dollars per ton of CO<sub>2</sub> sequestered ('BCS BAU Electricity CCS Subsidy'), and allow for an additional user-enabled subsidy with the same shape ('Additional Subsidy for Elec CCS'). The BAU and user-enabled subsidies are summed and multiplied by the CO<sub>2</sub> stored per MWh by power plant type to find the CCS subsidy per MWh ('Electricity Sector CCS Subsidy per MWh'). Like above, we need special handling for biomass power plants due to the fact CO<sub>2</sub> from biomass plants can be considered zero-emissions. The subsidy lasts for a set duration ('BCS Duration of Subsidies for Carbon Sequestration', 12 years in the U.S. EPS). We track the subsidy for existing plants by plant vintage, so that each vintage receives it for the duration. In the economics for new plants, the subsidy is converted to its equivalent over the plant's financing period, using capital recovery factors. The total electricity sector CCS subsidy payments are calculated in the [electricity sector cash flow page](electricity-sector-cash#construction-and-ccs-subsidy-payments), where the per-MWh subsidy is paid on new and retrofit CCS capacity for the subsidy duration. In the U.S. input data, the BAU subsidy is $60.61 per ton (2012 dollars, from the $85 per ton 45Q credit in 2025 dollars) for the four CCS plant types, and is zero from 2036. The workbook explains that the credit requires construction to begin before 2033, and the data allow a three-year construction time.

![electricity sector CCS subsidies](/img/ccs-ElecSubsidies.png)

**Industry.** The industry sector's per-ton subsidy is a time series from input data ('BCS BAU Industry CCS Subsidy'), paid on every ton captured in each year. The model does not track when each unit of industrial capture was installed, so the credit's duration is built into the time series instead. In the U.S. input data, it is $60.61 per ton through 2042, then falls in equal steps to zero by 2047. A policy lever can replace this subsidy: where 'Boolean Use Non BAU Industry CCS Subsidies' is switched on for an industry category, the non-BAU subsidy time series ('NBICS Non BAU Industry CCS Subsidy') replaces the BAU subsidy for that category. The U.S. input data for the non-BAU series are zero, so switching the lever on removes the BAU subsidy unless the series is edited. The resulting subsidy ('Industry Sector CCS Subsidy by Industry Category') is multiplied by the CO<sub>2</sub> sequestered by each industry to find the total subsidies paid in this sector. The same subsidy also enters the value of capture, which drives retrofit deployment, and the operating costs of cement and steel capture.

**Hydrogen.** The hydrogen sector receives no per-ton CCS subsidy of this kind. Its support for capture is the hydrogen production subsidy, which is paid per unit of hydrogen made by each pathway for a set duration (see [Hydrogen Production Subsidy](hydrogen-production-subsidy)); in the U.S. input data, the blue hydrogen row stands in for the 45Q credit. This sheet calculates only the hydrogen sector's transportation and storage subsidy, as described above. The hydrogen sector's carbon tax rebate on captured CO<sub>2</sub> is calculated on the [Hydrogen Supply](hydrogen-supply#carbon-capture-on-blue-hydrogen) sheet.

<!-- TODO: screenshot may need replacement — the hydrogen sector no longer receives the per-ton CCS subsidy shown here, and the industry subsidy structure changed -->
![industry and hydrogen sector CCS subsidies](/img/ccs-IndstHydgnSubsidies.png)

## How Captured CO<sub>2</sub> Is Booked

Each sector subtracts its captured CO<sub>2</sub> from its own emissions, once. There is no separate entry for captured CO<sub>2</sub> elsewhere.

* **Electricity.** 'Electricity Sector Pollutant Emissions' subtracts 'This Year Pollutants Sequestered by Electricity Sector' from the emissions before CCS, by plant type. Biomass with CCS is allowed to go negative, because the biomass CO<sub>2</sub> was never counted as an emission to begin with.
* **Industry.** 'Process Emissions after CCS' and 'Industrial Sector Energy Related Emissions after CCS' subtract the captured amounts. We spread the energy-related capture across fuels in proportion to each fuel's CO<sub>2</sub>. The emissions that capture is taken from include the CO<sub>2</sub> from the fuel burned to power capture.
* **Hydrogen.** 'Hydrogen Sector Pollutant Emissions' subtracts 'This Year Pollutants Sequestered by Hydrogen Sector' from the natural gas row.

For cement kilns and iron and steel, the production-pathway modules' captured tons are part of these same sequestered quantities, so they are subtracted once, here.

The carbon tax is credited for captured CO<sub>2</sub> through a rebate on the cash flow pages. For the industry sector, the rebate covers energy-related (combustion) CO<sub>2</sub> only. The carbon tax on fuel is charged on the fuel burned before capture, so the rebate brings it down to the tax on the CO<sub>2</sub> that is emitted. The tax on process emissions is already charged on emissions after capture, so rebating the captured process tons too would credit them twice. The electricity and hydrogen sectors rebate the tax on their captured CO<sub>2</sub> at the carbon tax rate for their sector. The cash flow pages also compare the BAU and policy amounts of capital spending, O&M, fuel, transportation and storage costs and subsidies (see [Industry Cash Flow](industry-ag-cash), [Electricity Sector Cash Flow](electricity-sector-cash) and [Hydrogen Supply](hydrogen-supply)).

## Input Data

| Acronym | Variable | Source (U.S. EPS) |
| --- | --- | --- |
| BFoCPAbI | 'BFoCPAbI BAU Fraction of CCS Potential Achieved by Industry' | IEA, CCUS Projects Database (2025); IEA, *Putting CO2 to Use* (2019) and U.S. DOE, *Pathways to Commercial Liftoff: Carbon Management* (2023) for capacity factors; Bloomberg New Energy Finance, *Carbon Capture Market Outlook 2H 2025* (data not public) |
| CECRCbI | 'CECRCbI Cost Effective CCS Retrofit Capacity by Industry' | NETL, *Cost of Capturing CO2 from Industrial Sources* (DOE/NETL-2023/3907) and the NETL Industrial Carbon Capture Retrofit Database; EPA Facility Level Information on Greenhouse Gases Tool (FLIGHT, 2023 reporting year); Global Energy Monitor, Global Iron and Steel Tracker (2025); a 2018 study of carbon capture in U.S. refining (*International Journal of Greenhouse Gas Control*) |
| SoCECRCSiaY | 'SoCECRCSiaY Share of Cost Effective CCS Retrofit Construction Started in a Year' | Assumption stated in the workbook: one fifth of cost-effective retrofit construction starts each year |
| CRDT | 'CRDT CCS Retrofit Deployment Time' | Assumption stated in the workbook: five years for all industries |
| CC | Capital cost, O&M cost and energy use per ton captured, for industry and hydrogen | Gaffney Cline presentation of National Petroleum Council capture facility reference costs; NETL 2022 (hydrogen) and NETL 2023 (iron and steel, cement), per the workbook About tab |
| CCP | 'CCP CO2 Capture Potential by Electricity Source' and 'CCP CO2 Capture Potential by Hydrogen Sector' | No source given in the workbook |
| BwCCSSpM | 'BwCCSSpM Biomass with CCS Storage per MWh' | Donnison et al. (2020), Section 2.1.7, *GCB Bioenergy* |
| BCSIC | 'BCSIC BAU CO2 Storage Injection Capacity' | Physics Today (American Institute of Physics), citing BloombergNEF (2023): about 20 million tons of CO<sub>2</sub> captured a year today and about 140 million tons a year of capture projects expected by 2030, used as a stand-in for injection capacity; U.S. Department of Energy (NETL) Carbon Storage Atlas, fifth edition (2015), for the storage resource; REMIND model (Potsdam Institute for Climate Impact Research) source code, for the 0.5 percent yearly injection limit. The workbook says the values are derived from capture figures, not measured injection capacity |
| CSCbU | 'CSCbU CO2 Storage Cost Multiplier by Utilization', 'CSCbU CO2 Storage Backstop Cost' and 'CSCbU CO2 Storage Price Adjustment Time' | GCAM (Joint Global Change Research Institute) carbon storage resource supply curve points, 2024, for the curve shape and the backstop (the $75 per ton grade in 2005 dollars, converted to 2012 dollars with CPI-U); REMIND and the EIA NEMS carbon capture and storage module documentation for comparison. The workbook says the curve shape is a judgment, not a fitted curve |
| CCSTaSCaS | 'CCSTaSC CCS Transportation and Storage Costs' and 'CCSTaSC CCS Transportation and Storage Subsidies' | Princeton University, *Net-Zero America: Potential Pathways, Infrastructure, and Impacts* (2021), slide 38 (base cost, $19.49 per ton in 2012 dollars); subsidy series is zero |
| BCS | 'BCS BAU Industry CCS Subsidy', 'BCS BAU Electricity CCS Subsidy' and 'BCS Duration of Subsidies for Carbon Sequestration' | 26 U.S.C. 45Q, as described in the workbook ($85 per ton, 12 years) |
| NBICS | 'NBICS Non BAU Industry CCS Subsidy' | None needed per the workbook |
| STfCCE | 'STfCCE Smoothing Time for CCS Capital Expenditures' | None needed per the workbook |
| SoCTaSCbRIC | 'SoCTaSCbRIC Share of CCS Transportation and Storage Costs by Recipient ISIC Code' | None needed per the workbook; derived within the workbook |

<!-- TODO: P1 input-review N02: the CCS learning start base (endo-learn BCSG and SYBCSG) is a back-filled value for global capture, not observed capture — the learning description changes if the base is replaced -->

---
*This page was last updated in version 5.0.0.*
