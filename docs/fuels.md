---
title: Fuels
---
## Overview

The fuels sheet in the model is where certain properties of fuels are set, such as the costs and pollutant emissions intensities of different fuels in different sectors. Additionally, changes in imports and exports of fuels to/from the modeled region and associated cash flows, as well as fuel production, are calculated here (except for electricity, which is handled in the [Electricity sector](electricity-sector-main)).  Cross-sector policies, such as the carbon tax, fuel taxes, reductions of BAU subsidies, fuel price deregulation, policy-driven changes in fuel prices, policy-driven reductions in fuel exports, and increased fuel production from expanded oil and gas leasing are included on this sheet.  The sheet also builds the fuel price, fuel tax, and carbon price paths for future years that equipment buyers and power plant investors use to look ahead, and the price of biomass and hydrogen as national or modeled markets.

## BAU Fuel Price Input data

We take in BAU fuel prices as input data (in `BFPAT BAU Pretax Fuel Price by Sector`), and BAU fuel taxes in `BFPaT BAU Fuel Tax by Sector`.  Both are time series with a value for every sector and for every year of the model, including years far beyond the simulated years (for the U.S. input data, 2025 through 2100).  These are pre-tax prices, as BAU carbon taxes and other BAU taxes on fuel (e.g. sales taxes, value added taxes, excise taxes, etc.) are entered using other input variables.  On the other hand, these pre-tax fuel prices do include any BAU subsidies, insofar as they affect the price seen by fuel purchasers.  Most subsidies affecting fuel prices are applied upstream of the energy purchaser, such as subsidies for natural gas drilling or for utilities' wind electricity generation.  The price for the current year is the entry for the current year ('BAU Pretax Fuel Price by Sector,' which multiplies the entries by 'Future Year to Year Mapping'); the entries for later years are used when equipment buyers and power plant investors look ahead (see Fuel Prices, Taxes, and Carbon Prices in Future Years below).  Two prices are replaced by modeled values: hydrogen (the price in each sector is built from the modeled cost of hydrogen, 'BAU Pretax Fuel Price by Sector Including Modeled Hydrogen Cost') and electricity (the price comes from the electricity sector, 'BAU Pretax Fuel Price by Sector Including Endogenous Electricity Prices').

In the U.S. EPS input data, prices for 2025 onward are from the [Energy Information Administration](https://www.eia.gov/outlooks/aeo/tables_side.php) (EIA) Annual Energy Outlook 2026, "Alternative Electricity and Transportation" side case (Tables 2, 3, 12, and 57), with the 2025-2027 petroleum, crude oil, and lignite prices following the EIA [Short Term Energy Outlook](https://www.eia.gov/outlooks/steo/data/browser/#/?v=8) (October release, Table 2) and near-term natural gas prices following Henry Hub futures.  Biomass and district heat prices are constant in real dollars, and biodiesel moves with petroleum diesel.  Hydrogen prices come from the U.S. Department of Energy's Pathways to Commercial Liftoff: Clean Hydrogen report and the EIA Annual Energy Outlook 2026 Hydrogen Market Module.  For taxes, the U.S. data use EIA Table 57 for transportation gasoline, diesel, and jet fuel, no tax on crude oil and heavy fuel oil, and the national average sales tax rate for most other fuels.  See the About tab of the workbook for each source and the dollar-year conversions.

BAU fuel costs vary by sector in many cases- for example, electricity is charged at a different rate for transportation, residential buildings, commercial buildings, and for industry. (Residential buildings and commercial buildings are treated as separate sectors in this calculation, so they may be assigned different fuel prices.) Therefore, the input data may specify different prices for the same fuel in different sectors. The relevant sectors are transportation, electricity, residential buildings, commercial buildings, industry, and district heating and hydrogen.  (The `Sectors` subscript also contains LULUCF, which uses no fuel, and geoengineering, which buys fuel at its own sector prices.)

### Fuel Subscript Mapping

Even though BAU fuel prices and taxes are subscripted by fuel and by sector, they use the `All Fuels` subscript. At times in the calculations below, we must map these values onto variables for the different sectors because each sector uses its own fuel type subscript (e.g., `Transportation Fuel`, `Buildings Fuel`, etc.), and we must tell Vensim which fuels (which are members of the `All Fuels` subscript) correspond to those in each of the sector-specific fuel subscripts.

This is the problem that subranges in Vensim exist to solve, and at one time, we did implement all sector-specific fuel sets as subranges of the `All Fuels` subscript. Unfortunately, we learned that Vensim's `ALLOCATE AVAILABLE` function, which is used in pre-4.0 platforms to make price-based electricity dispatch decisions, is not compatible with allocating things across subranges; it can only allocate across elements of a single, complete subscript. This limitation of the important `ALLOCATE AVAILABLE` function forces us to implement sector-specific fuel subscripts and map values across subscripts.

<hr />

## Fuel Emissions Intensities, Costs, and Taxes

## Setting Pollutant Emissions Intensities

An emissions intensity is the quantity of a pollutant emitted per unit of fuel burned. In the EPS, fuels are internally handled in energy units, such as BTUs, rather than mass or volume units (though the units may be converted to energy, mass, or volume as desired for use in the final output graphs).

We take in emissions intensity data for 11 different pollutants:
- CO<sub>2</sub>
- VOC
- CO
- NO<sub>X</sub>
- PM<sub>10</sub>
- PM<sub>25</sub>
- SO<sub>X</sub>
- BC
- OC
- CH<sub>4</sub>
- N<sub>2</sub>O
- We also track F-gas emissions, but F-gases aren't emitted as a byproduct of fuel combustion, so we don't need emissions intensity data for F-gases on the `Fuels` sheet. F-gases are handled in the [Industry sector](industry-ag-main) as industrial process emissions.

Emissions intensities are disaggregated by sector, and by technology within each sector (such as vehicle type within the Transportation sector, or type of building component within the Buildings sector). This disaggregation is important because the type of equipment burning a fuel can have a large effect on the intensity of pollutants generated by that fuel - for example, the degree to which combustion is complete or leaves soot in the exhaust, and the use or lack of post-combustion pollutant control technologies, can vary greatly by equipment type.

These are direct emissions intensities, not lifecycle. Upstream emissions (e.g. from the manufacture and transport of various fuels) are captured in the Industry and Transportation sectors respectively.

We also take in data on emissions intensity improvement rates ('PEIIR'), which can reflect improvements in combustion technology or post-combustion exhaust treatment technologies, to reduce the pollutants per unit energy of fuel burned. They apply to the first year emissions intensities to find the emissions intensities in the current year, in two ways.

* For transportation, buildings and industry, the rate is a single value (by pollutant and fuel, and by vehicle type for transportation) that applies in every year.
* For electricity, the rate is a yearly series by pollutant and power plant type ('PEIIR Electricity Fuel Pollutant Emissions Intensity Improvement Rate', one input file per pollutant, in 1/Year). A stock, 'Electricity Fuel Pollutant Emissions Intensity Index', starts at 1 in the first simulated year and falls each year by that year's rate ('Decline in Electricity Fuel Pollutant Emissions Intensity Index'). This year's intensity ('Electricity Fuel Pollutant Emissions Intensities This Year') is the start-year intensity ('PEI') times the index. A year's rate sets the fall from that year to the next, so the first effect of a rate entered for 2030 is on 2031 intensities. The BAU and policy cases use the same intensities. This lets a region represent a pollution control program that phases in and then ends, such as retrofits of existing coal plants: enter high rates in the years the program runs and zero afterward. With the same rate in every year, the index follows the same compounding as a single rate. In the U.S. EPS, every electricity rate is zero, because the U.S. input data assume no improvement in pollutant emissions intensities over time.

<!-- SCREENSHOT NEEDED: View "Fuels" in EPS.mdl 5.0.0, showing 'Electricity Fuel Pollutant Emissions Intensity Index', 'Decline in Electricity Fuel Pollutant Emissions Intensity Index', 'PEIIR Electricity Fuel Pollutant Emissions Intensity Improvement Rate' and 'Electricity Fuel Pollutant Emissions Intensities This Year'. Suggested filename: fuels-ElecIntensityIndex.png -->

![fuels emissions intensities 1](/img/fuels-EmisIntensities1.png)

![fuels emissions intensities 2](/img/fuels-EmisIntensities2.png)

We also load the CO<sub>2</sub> emissions intensities from each fuel into the `All Fuels` subscript, to help us calculate the embedded CO<sub>2</sub> in exported fuels (which are subscripted by `All Fuels`). Unlike most pollutants, the CO<sub>2</sub> intensity of a fuel does not vary much depending on the technology burning the fuel, because (1) CO<sub>2</sub> is not removed by post-combustion treatment technologies (except [carbon capture and sequestration](ccs), which is not relevant for calculating the CO<sub>2</sub> content of exported fuels), and (2) the extent to which combustion is incomplete creates differences in CO<sub>2</sub> emissions that are miniscule compared to the quantity of CO<sub>2</sub> being emitted.

![fuel CO2 emissions intensities in All Fuels subscript](/img/fuels-EmisIntensitiesAllFuels.png)

<a id="carbon-tax"></a>

## Carbon Tax Amount per Unit Energy

The carbon tax is based on the CO<sub>2</sub>e intensity of different fuels, counting only the pollutants that the region's carbon pricing covers, so we must begin by considering fuels' pollutant emissions intensities.

First, we establish the global warming potential (GWP) timeframe used for the model. We allow the user to select either 20-year or 100-year GWP values. We default to 100-year GWP values, which are more commonly used in the literature. We assume that if the user chooses to switch to 20-year GWP values, he/she will set other policy levers accordingly. For example, the carbon tax operates per metric ton of CO<sub>2</sub>e, so if the user switches the GWP timeframe, he/she should keep this new timeframe in mind when choosing his/her preferred carbon tax rate. (The choice of GWP timeframe does not affect the carbon tax if the carbon tax covers CO<sub>2</sub> only.)

The GWP timeframe switch affects all model outputs and most internal calculations. In some cases in the [Industry sector](industry-ag-main), we are converting CO<sub>2</sub>e values from a source document that uses 100-year GWP values; in those cases, we use the 100-year GWP values to do the conversion, irrespective of the user's setting. Then, when doing final reporting, we convert back to CO<sub>2</sub>e using the user's GWP timeframe.

Unfortunately, the GWP value for the "F-gases" pollutant cannot be switched from 100-year to 20-year values. This is because F-gases are a large collection of different chemical species, and we only have data on their emissions in CO<sub>2</sub>e terms. Without knowledge of the mixture's composition of different gases (by percentage) and their respective 20-year and 100-year GWP values, it is not possible to change the GWP timeframe for F-gases. Therefore, even when the user selects 20-year GWP values, F-gases will still use their 100-year values, slightly underestimating total CO<sub>2</sub>e output. (Many F-gases are very long-lived, which implies their 20-year and 100-year GWP values would not be too different, so the inability to use their 20-year GWP values ought not to introduce much error.)

![GWP values by pollutant](/img/fuels-GWPbyPollutant.png)

Which pollutants the carbon tax covers is set by input files with a 1 or 0 for each pollutant in each sector and subsector.  The 'BPTbCP' files (one per sector, such as 'BPTbCP BAU Industry Pollutants Taxed by Carbon Pricing') apply in the baseline.  The 'PTbCP' files (such as 'PTbCP Industry Pollutants Taxed by Carbon Pricing') apply when the policy lever 'Boolean Non BAU Pollutants Affected by Carbon Tax' is on (it follows an implementation schedule).  There is one set of values for each of transportation (by vehicle type), electricity (by electricity source), buildings (by building type), industry (by industry category), district heat, and hydrogen.  The default setting is based on input data, and users can switch to the policy-case values with the lever.

<!-- TODO: screenshot may need replacement — the helper variable 'Does Carbon Tax Exempt Non CO2 Emissions This Year' no longer exists; coverage is now set by 'PTbCP'/'BPTbCP' files on the Fuels view -->
![does carbon tax apply to non-CO2 gases](/img/fuels-CarbonTaxNonCO2.png)

We multiply the pollutant intensities we calculated above by the user-selected GWP factor and by whether each pollutant is covered, and add them up, to find the "taxable" CO<sub>2</sub>e emissions intensity of each fuel.  For each fuel burned in each sector (and sometimes by different types of technology or equipment within a sector, such as different vehicle types within the transportation sector), we have separate emissions indices.  Therefore, we multiply by our GWP values and obtain different sector-specific and sometimes technology-specific emissions indices by fuel by sector.  Fuels burned in district heat, hydrogen supply, and geoengineering use the emissions intensities of the cement industry category (ISIC 239) as their reference, because the carbon intensity of a fuel does not vary much by the industry that burns it, and the cement category is unlikely to be repurposed in an EPS adaptation.

<!-- TODO: screenshot may need replacement — taxable intensity variables now read the 'Pollutants Taxed by Carbon Pricing' variables; district heat and hydrogen have their own taxable intensity variables -->
![CO2e intensities of fuels by sector](/img/fuels-CO2eIntensitiesBySector.png)

We calculate the total carbon tax rate by adding the BAU carbon tax rate ('BCTR BAU Carbon Tax Rate,' which is set separately for each sector, for regions with a BAU carbon tax) to any additional rate set by the user for the sector and phased in by the implementation schedule.

<!-- TODO: screenshot may need replacement — the carbon tax rate is shown with the BAU rate by sector and the additional rate by sector -->
![total carbon tax rate](/img/fuels-CarbonTaxRate.png)

Next, we convert from grams of CO<sub>2</sub>e to metric tons of CO<sub>2</sub>e and apply the carbon tax rate to determine the amount of carbon tax per unit energy by fuel by sector (and sometimes by technology within a sector).  At this stage, we also separate out the rates for fuels burned in the industry sector, versus fuels burned in the district heat and hydrogen supply sectors.  District heat and hydrogen supply can use the same fuels as industry, but users may wish to levy a different carbon tax rate on these sectors, so the carbon tax rate for the district heat and hydrogen sector is separate.  District heat and hydrogen supply share that rate, but each has its own fuel cost and tax variables (for hydrogen: 'Hydrogen Fuel Cost per Unit Energy,' 'Hydrogen Fuel Carbon Tax Amount per Unit Energy,' and 'Hydrogen Fuel Total Tax or Subsidy Amount per Unit Energy').  The gases taxed on district heat and hydrogen sector fuel come from the inputs 'BPTbCP' and 'PTbCP' for district heat and for hydrogen.  For industry, the carbon tax amount also includes any price from a chemicals CO<sub>2</sub> intensity standard (see [Industry - Chemicals](industry-chemicals)).

![amount of carbon tax per unit fuel by sector](/img/fuels-CarbTaxAmtBySector.png)

For the industry and transport sectors, there can be significant heterogeneity in how carbon taxes are implemented across the sectors. For example, the EU's Emissions Trading System (ETS) covers particular energy-intensive industries and aviation and maritime emissions. ETS II, on the other hand, covers remaining non-energy-intensive manufacturing and emissions from road vehicles. As a result, we incorporate input-data variables that allow the user to apply varying carbon taxes to each subindustry and vehicle type. Alternative input data can be used by enabling a boolean. 

![fraction of carbon tax by industry and vehicle type](/img/fuels-CarbonTaxFraction.png)

### Calculating Electricity prices

A simple capacity expansion model in the [Electricity sector](electricity-sector-main) allows endogenous calculations of capacity additions needed to meet the demands of policies, to ensure reliability, and to maximize profits through economic additions.  The greater level of detail means electricity prices are endogenized and can be sourced from that module rather than from input data.  The start-year electricity price by sector is read from input data (the electricity row of `BFPAT BAU Pretax Fuel Price by Sector`).  In later years, the electricity sector calculates a price for each group of electricity customers (homes, businesses, data centers, vehicle charging, each industry category, district heat and hydrogen, and geoengineering) by sharing supplier costs among the groups, as described on the [electricity sector rates page](electricity-sector-rates).  <!-- TODO: BGSREP is on the local branch claude/issue-438-regulated-tariffs-39a43c, not on develop: keep this text only if that branch merges (#438) --> In regions where the government sets retail electricity tariffs (the control setting `BGSREP Boolean Government Sets Retail Electricity Prices` is 1), each group instead pays a tariff read from the electricity rows of `BFPAT BAU Pretax Fuel Price by Sector` for every year, and the costs the tariffs leave uncovered are reported as electricity supplier losses (see [Government-Set Prices](electricity-sector-rates#government-set-prices)).  We take the price for each sector from those group prices and use it as the pretax price of electricity, multiplied by the sensitivity analysis multiplier for electricity.  For industry, the sector price is the average of the industry category prices weighted by last year's use.  Industry categories and data centers keep their own prices through a separate price difference from the sector price.  The BAU case follows the same path using BAU variables.  The price of electricity does not pass through the toggle that decides whether policies change fuel prices through producer costs, because the electricity row of the baseline energy cost change is zero, and the electricity entry of the cost pass-through control setting described [below](#energy-price-adjustment-based-on-energy-supplier-costs) is not read.  See the [electricity sector cash flow page](electricity-sector-cash#electricity-rates) for the upstream cost calculation.

<!-- TODO: screenshot may need replacement — the Fuels view no longer holds the per-unit-produced retail cost variables (removed); it now holds 'This Year Pretax Electricity Price by Sector' and the five-year average prices by sector -->
![calculating electricity prices](/img/fuels-ElecPrices.png)

<a id="fuel-taxes"></a>

### Fuel Tax Amount per Unit Energy

In addition to carbon taxes, there are often fuel taxes, such as sales taxes, value added taxes, or excise taxes on fuels. We need to calculate the amounts of these taxes per unit energy for each fuel. First, we multiply any additional tax rate or subsidy (set as a percentage of the BAU pretax fuel price) set by the user by the BAU pretax fuel price to find the incremental additional fuel tax amount per unit energy. We add this to the BAU fuel tax amount per unit energy to find the policy case fuel tax or subsidy amount per unit energy.  A subsidy cannot be larger than the pretax price, so the result is floored at minus the pretax price. (notes: the pretax electricity price is sourced from the above calculations rather than input data; the "Future Year to Year Mapping" variable is used to translate fuel costs from BFPAT, which is set up in a special manner to allow electricity producers foresight of future fuel prices)

![additional fuel tax or subsidy amount per unit energy](/img/fuels-AddtlFuelTax.png)

These costs are then transferred into a set of six variables, one for each fuel-using sector of the model, using those sectors' fuel subscripts.

![fuel tax or subsidy amount by sector](/img/fuels-FuelTaxBySector.png)

Lastly, we calculate five-year-forward fuel taxes for the electricity sector, which allows the model to compare future costs with revenues when considering building new plants similar to how utilities assess future profits during grid planning processes.  By mapping BFPAT onto the EPS' "Future Year" subscript, producers can estimate prices in each future model year during each time step.  The five-year-forward average is the average over the current year and the next four years ('Five Year Forward Future Year to Year Mapping').  The BAU five-year-forward price ('BAU Five Year Forward Average Pretax Fuel Price by Sector') is the average of the BAU price path for those five years.  The policy-case five-year-forward price takes the same steps as the current-year price (the sensitivity multiplier, 'Five Year Forward Pretax Fuel Cost per Unit Energy by Sector After Modeled Price Adjustments,' the removal of BAU subsidies, and fuel price deregulation), but not the policy-driven change in fuel price.

<!-- TODO: screenshot may need replacement — the five-year-forward variables are now fed by the future-year price variables with the modeled hydrogen cost -->
![fuel tax or subsidy amount by sector](/img/fuels-FiveYearForwardPrices.png)

### Fuel Prices, Taxes, and Carbon Prices in Future Years

<!-- SCREENSHOT NEEDED: View "Fuels" in EPS.mdl 5.0.0, showing 'Pretax Fuel Price by Sector in Future Years After Modeled Price Adjustments', 'Pretax Fuel Price by Sector in Future Years After Reduction of BAU Subsidies', 'Pretax Fuel Price by Sector in Future Years after Fuel Price Deregulation', 'Fuel Tax or Subsidy Rate by Fuel in Future Years', 'Carbon Price in Future Years', 'Carbon Tax Present Value Factor', 'Present Value Discount and Lifetime Window Denominator'. Suggested filename: fuels-FutureYearPaths.png -->
<!-- SCREENSHOT NEEDED: View "Fuels" in EPS.mdl 5.0.0, showing 'This Year Hydrogen Cost by Sector', 'Smoothed Green Hydrogen Cost', 'Last Year Change in Hydrogen Cost by Sector', 'Hydrogen Cost Paid by Industry Category', 'BAU Pretax Fuel Price by Sector Including Modeled Hydrogen Cost'. Suggested filename: fuels-HydrogenCost.png -->

Buyers of long-lived equipment, and investors in power plants, look ahead.  To let them see the future of the policy they face, the sheet builds price paths for the years ahead, not only the price for the current year.  The `Future Year` subscript runs from the first model year to 2100 in the U.S. input data.

**Pretax fuel prices.**  The path starts with the BAU price for each future year ('BAU Pretax Fuel Price by Sector in Future Years').  For the policy case, the path takes the same adjustments as the current-year price, one at a time: the change in baseline energy costs ('Pretax Fuel Price by Sector in Future Years After Modeled Price Adjustments'), the removal of BAU subsidies ('...After Reduction of BAU Subsidies'), and fuel price deregulation ('Pretax Fuel Price by Sector in Future Years after Fuel Price Deregulation').  This year's change in baseline energy cost is applied to every future year.  For biomass, the path also includes the further price increase that buyers expect from continuing growth in demand (see Biomass Supply Curve below).  Before the first year that future policies affect ('FYIbFP First Year Impacted by Future Policies,' a control setting), the policy-case path equals the BAU path.  The policy-driven change in fuel price lever is not part of these paths.

**Electricity.**  For electricity, the price in every future year is the average of the sector's prices over the most recent five years (including the current year), or the average over the years simulated so far if fewer than five have passed ('Average Five Year Prior Pretax Electricity Price by Sector').  Industry equipment choices add each category's gap from the sector price.

**Taxes and carbon prices.**  'Fuel Tax or Subsidy Rate by Fuel in Future Years' is the BAU tax for each future year, plus the additional tax or subsidy rate the user set, times the BAU pretax price ('Additional Fuel Tax or Subsidy Rate by Fuel by Year from Policy Setting' is the lever times the implementation schedule for each future year).  'Carbon Price in Future Years' is the BAU carbon tax rate for each future year ('Constant Reading of BCTR') plus the additional carbon tax rate set by the user, times the implementation schedule for each future year ('Additional Carbon Price by Year from Policy Setting').  The additional amounts count only from the first year that future policies affect.  The BAU versions ('BAU Constant Reading of BCTR') use the BAU rates only.  These future-year paths feed the industry equipment choice.  The electricity sector's five-year-forward fuel tax (described above) instead applies this year's additional rate to the BAU five-year-forward average price.

**Present values.**  The industry fuel choice compares costs over the equipment's life, so each future-year amount is divided by a discount factor and zeroed outside the equipment's lifetime window ('Present Value Discount and Lifetime Window Denominator').  The discount rate is the industry's cost of capital plus a behavioral premium for equipment purchases ('HRPfIEP Hurdle Rate Premium for Industrial Equipment Purchases'), and the window is the average age at which equipment retires ('IESD').  The present value of the carbon tax is split in two ('Carbon Tax Present Value Factor' and 'Present Value of Industrial Fuel Carbon Tax per Unit Energy in Future Years') because the taxable emissions intensity of a fuel and the covered share of the industry do not depend on the future year, so they can be multiplied after summing the discounted carbon prices, which drops the fuel dimension from the sum.  Hydrogen is valued at the smoothed modeled cost: the cost of each grade of hydrogen is averaged over two years, with the start year using that year's cost ('Smoothed Green Hydrogen Cost' and its low carbon and other grade equivalents, blended by each grade's share of industry hydrogen demand), times the annuity factor for the equipment's life.  The BAU versions of these variables use the BAU paths.  See the [Industry - Fuel Choice and Equipment Costs](industry-fuel-choice) page for how the present values are used.

### Summing Carbon and Fuel Tax Amounts per Unit Energy

We have already calculated the carbon and fuel tax amounts per unit energy, by fuel, for each sector. We now total these tax rates, so we can cleanly separate out the total amount of tax for each unit of fuel purchased, for use in the various fuel-using sectors of the EPS. We assume there are no carbon taxes levied on fuels in the geoengineering sector, the intention of which is to reduce emissions.  (Geoengineering fuel use is still counted in the carbon tax revenue on the [Cross-Sector Totals](cross-sector-totals) sheet.) 

<!-- TODO: P2 X2: geoengineering carbon tax is booked as revenue on the Cross-Sector Totals sheet but never charged in the geoengineering fuel cost, so the revenue has no matching payment.  Prose changes if the fix merges. -->

![total tax amounts per unit energy](/img/fuels-TotalTaxAmounts.png)

## Adjusting Fuel Cost due to Policies

The price that each sector sees for the current year is built in steps.  We start with the BAU pretax price times the sensitivity analysis multiplier ('BAU Pretax Fuel Cost per Unit Energy by Sector with Sensitivity Analysis Adjustment'), add the change in baseline energy costs ('Pretax Fuel Cost per Unit Energy by Sector After Modeled Price Adjustments'), add the cost of ended subsidies ('...After Reduction of BAU Subsidies'), blend in the international price for deregulated fuels, and apply the policy-driven percent change ('Pretax Fuel Cost per Unit Energy by Sector after Fuel Price Deregulation').  Each step is described below.  Carbon and fuel taxes are added afterward.

### Sensitivity Analysis Multiplier

When performing Monte Carlo sensitivity analysis runs, one of the most common input variables that users may want to vary is fuel price (for each fuel). We begin with BAU fuel price data and multiply by a "Fuel Price Multiplier for Sensitivity Analysis Runs" (whose value is "1," and thus has no effect, outside of a sensitivity analysis run in which the user chooses to vary this multiplier). Although these fuel price changes are technically not a "policy" effect, the multiplier only applies to the "policy" case, not the "BAU" case, because many aspects of the EPS operate on the basis of change in price between the BAU and policy cases (such as elasticities of demand for various energy services), and the model would fail to capture the correct behavioral response to changes in fuel prices if the sensitivity variance were applied to both cases' prices. The structure is shown below:

![sensitivity multiplier for fuel prices](/img/fuels-SensitivityMultiplier.png)

### Energy Price Adjustment based on Energy Supplier Costs

The model supports altering the price of fuels based on model results.  We take the change in costs faced by fuel suppliers (due to the user's policy package) per unit of energy produced and delay it one year, to prevent circularity (where cost affects price and price affects cost, repeatedly, causing the model to produce incorrect values or an error).  The supplier cost change is tracked for district heat, coal, natural gas and petroleum fuels, and biomass and biofuels; it is zero for the other fuels.  Electricity prices come from the electricity sector's rates instead of from this adjustment, and hydrogen is handled as described below.

![adjusting energy carrier prices with one-year delay](/img/fuels-EnergyPriceAdjDelay.png)

We include a boolean control setting, `BAEPAbCiPC Boolean Are Energy Prices Affected by Changes in Production Costs`, subscripted by the `All Fuels` subscript, that allows users to select which fuels' prices respond to policy-driven changes in their suppliers' costs. In some regions, energy suppliers may not adjust their prices in response to changes in their costs; for example, state-owned suppliers may absorb increased costs rather than raise prices. The control setting allows the person adapting the EPS to a particular country or region to specify whether the default behavior is to allow or disallow these energy suppliers from passing on policy-driven changes in their costs through increased (or decreased) prices. A policy lever ('Fixed Energy Prices') allows this behavior to be reversed, to enable policymakers to test what would happen if they were to relax or institute fixed energy carrier pricing. A price adjustment, if enabled, is then applied to the policy-case energy prices. The setting acts only on the fuels whose supplier cost change is tracked (listed above) and on hydrogen. Its electricity entry is not read: electricity prices follow suppliers' costs through the electricity sector's rates, and regions where the government sets retail electricity prices use a separate control setting (see [Government-Set Prices](electricity-sector-rates#government-set-prices)).

Hydrogen works differently.  Its price is built from the modeled cost of new hydrogen rather than from the change in supplier expenditures per unit produced.  In the BAU case, where the hydrogen row of the cost pass-through control setting is on and the input price is above zero, the hydrogen price in each sector is last year's modeled BAU hydrogen cost for the sector ('Last Year BAU Hydrogen Cost by Sector,' the lagged value of 'BAU This Year Hydrogen Cost by Sector,' which blends the cost of green, low carbon, and other hydrogen by each grade's share of the sector's hydrogen demand) plus the difference between the input price for the sector and the input price for industry.  Otherwise it is the input price.  In the policy case, the price adds last year's change in the modeled cost ('Last Year Change in Hydrogen Cost by Sector') through 'Change in Baseline Energy Costs.'  Industry buys at the modeled cost of the same year ('This Year Industry Hydrogen Cost'; steel pays the cost of the grades it is required to use, 'Hydrogen Cost Paid by Industry Category').  See [Hydrogen Supply](hydrogen-supply#the-price-of-hydrogen).

<!-- TODO: screenshot may need replacement — 'Change in Baseline Energy Costs' now has separate electricity, biomass, and hydrogen equations -->
![energy price adjustment configuration](/img/fuels-EnergyPriceAdjControls.png)

### Biomass Supply Curve

Biomass is a limited resource, so its price rises when policies raise national demand for it.  We find the national market demand for biomass ('National Market Biomass Demand'): biomass used by all sectors except residential buildings and transportation, less corn used to make ethanol and less byproduct biomass that industries burn from their own production.  The change from BAU is 'Change in National Market Biomass Demand.'  We read a price increase from a supply curve at last year's change in demand ('Biomass Supply Curve Price Increase'), blending from a near-term curve in the start year to a mature-market curve in the year given by 'BSC Year Biomass Supply Reaches Mature Market.'  The increase is added to the biomass price of every sector that buys on the national market, through 'Change in Baseline Energy Costs.'  For decisions about new equipment, buyers also expect further price increases from continuing growth in demand ('Expected Further Biomass Supply Curve Price Increase in Future Years').  In the U.S. input data, the curves come from the U.S. Department of Energy's [2023 Billion-Ton Report](https://www.energy.gov/sites/default/files/2025-12/beto-2023-billion-ton-report-3.pdf).  See [Industry - Fuel Choice and Equipment Costs](industry-fuel-choice#biomass-supply-curve-and-ethanol-feedstock).

<a id="end-subsidies"></a>

### Reduction of BAU Subsidies for Fuels

In many regions, subsidies affect fuel costs in the BAU case, and policymakers may be interested in the effects of withdrawing these subsidies. Some subsidies are applied to thermal fuels per unit of fuel produced (say, a tax break for an extraction activity, such as drilling for oil or natural gas), while others are applied per unit of electricity produced by a fuel or energy source, and hence only apply to the Electricity sector. The user can choose to reduce or eliminate subsidies on any fuel type (e.g. hard coal, natural gas, etc.) or electricity source (e.g. wind, solar PV, etc.), in any year or years according to the policy implementation schedule. Reduction of subsidies on electric output is handled in the [Electricity sector](electricity-sector-main). For fuels, the BAU prices include subsidies. Therefore, removal of the subsidies will increase the fuel prices. This increase is calculated by finding the policy-case subsidy value per unit energy by fuel (by reducing BAU subsidies by the percentage specified in the 'Percent Reduction in BAU Subsidies' policy lever), and taking the difference from the BAU subsidy values, to find the added cost per unit energy from withdrawing subsidies. This value is then used to modify the policy case fuel prices, including the price paths for future years.  The BAU subsidy is input by fuel and sector ('BS BAU Subsidy for Thermal Fuels per Energy Unit Produced').

![increase in fuel cost due to subsidy removal](/img/fuels-FuelsSubsidy.png)

### Fuel Price Deregulation

In some countries or regions, the prices that fuel producers may charge on the domestic market are capped at levels far below the prices that could be commanded on the international market. This is particularly relevant in oil-exporting countries that wish to protect domestic industry and residents from high energy prices while maximizing earnings for exported oil. The fuel price deregulation policy lever allows the user to partially or fully relax these domestic price caps, such that domestic fuel prices may approach or equal international market prices. The lever is the fraction of the gap that is closed: the price becomes one minus the lever times the domestic price, plus the lever times the international market price ('IMFPbFT International Market Fuel Price by Fuel Type').  Since this is not a tax or a subsidy, it does not involve direct government payments to/from fuel producers.

### Policy-Driven Change in Fuel Price

The model also supports a policy lever that directly adjusts pre-tax fuel prices, specified as a fractional change for each combination of fuel and demand sector. This lets policymakers represent direct interventions in fuel prices that are not captured by the tax, subsidy, and deregulation levers above — for example, a targeted price change applied to a single fuel within a single sector. The adjustment is phased in according to the policy implementation schedule and is applied as a multiplier on the post-deregulation, pre-tax price, so a value of zero leaves the price unchanged.  The change applies to the price for the current year.  The price paths for future years that buyers use to look ahead do not include it.  Industry's hydrogen is priced from the modeled hydrogen cost ('Hydrogen Cost Paid by Industry Category'), not from this price chain, so this lever (like the subsidy and deregulation adjustments) does not change the hydrogen price industry pays. Because it is indexed by both fuel and sector, the lever can be applied broadly across all fuels or targeted narrowly (for example, only to natural gas used in the electricity sector).

<!-- TODO: design question for staff: the policy-driven change in fuel price is applied in 'Pretax Fuel Cost per Unit Energy by Sector after Fuel Price Deregulation' only; the five-year-forward electricity sector prices and the future-year paths used for industrial equipment choice ('Pretax Fuel Price by Sector in Future Years after Fuel Price Deregulation') do not contain it, so those forward-looking decisions do not see the lever.  Confirm that is intended. -->

![policy-driven change in fuel price](/img/fuels-FuelPricePolicy.png)

## After-Tax Fuel Prices

We sum the total fuel tax amount (which is already broken by fuel and by sector) with the policy-modified, pre-tax fuel price (in `Pretax Fuel Cost per Unit Energy by Sector after Fuel Price Deregulation`) to obtain the total cost per unit fuel for each sector.  A surcharge can be added to specific powerplants' fuel costs; in the U.S. model we use this variable to reflect the higher gas costs paid by operators of peaking plants, which consume fuel on an irregular and infrequent basis, as compared with operators of combined-cycle baseload plants.  A few sectors have adjustments of their own.  For industry, the fuel cost per unit energy also reflects a government-funded reduction in the electricity price ('Percent Reduction in Industrial Electricity Price by Industry') and, for natural gas, the share of an industry's gas that is priced at the power-sector price ('SoNGPaPSPbIC').  Industrial electricity adds the industry's price difference from the sector price, and industrial hydrogen uses the hydrogen cost the industry pays.  District heat and hydrogen supply each have their own fuel cost per unit energy ('District Heat Fuel Cost per Unit Energy' and 'Hydrogen Fuel Cost per Unit Energy').

<!-- TODO: screenshot may need replacement — industry, district heat, and hydrogen now have their own cost and tax variables and the industry cost has electricity, natural gas, and hydrogen adjustments -->
![fuel costs per unit energy](/img/fuels-FuelCosts.png)

<hr />

## Fuel Imports, Exports, and Production

The EPS calculates the quantities of each fuel that are imported into, exported from, and produced within the modeled region. (Electricity imports, exports, and generation are handled in the [Electricity sector](electricity-sector-main), but are added to the totals on this sheet as one of the last steps in the calculation, as described below.)

Fuel import, export, and production values for the BAU case are taken in as time series input data in "BFPIaE BAU Fuel Production Imports and Exports." The BAU fuel use quantities are then adjusted based on the control setting for "Exogenous GDP Adjustment," if it uses a non-zero value in the model. This control setting is used to help model recessions or other exogenous reductions in energy demand and economic activity that are not reflected in the other input data variables, and has been used to represent the recession and stay-at-home orders associated with the 2020 COVID-19 pandemic. While most of the effect of this control setting occurs in the various domestic sectors (Transportation, Industry, and Buildings especially), it also can affect fuel production, imports, and exports. The U.S. model does not use an Exogenous GDP Adjustment, as all input data already reflects the impact of the COVID-19 pandemic. 

![exogenous GDP adjustment of fuel imports, exports, and production](/img/fuels-ExogenousGDPAdj.png)

For each fuel, BAU in-region consumption should equal BAU production + BAU imports - BAU exports. However, due to varying data sources, data in this variable may not always sum correctly to the calculated demand in the model. For this reason, we implement a balancing step to align import, export, and production data with demand in the BAU case. We ensure the equation holds by calculating one of the three terms, with the term to be calculated specific by input data (since this can vary by fuel and by modeled region). The variable to be calculated should generally be the one for which 1) the input data is lowest-quality or most uncertain or 2) the magnitude is large enough to use as a balancing term. For example, we set imports as the balancing variable for crude oil, since the U.S. imports a large amount of crude and uses crude oil (to a degree) to balance out the difference between domestic production and domestic demand. 

![balancing BAU imports, exports, and production](/img/fuels-Balancing.png)

## Import, Export, and Production Caps

The next step is to establish some caps on the amount by which fuel imports, exports, and production may increase (set separately for each fuel). These caps constrain economically-driven behavior, and may reflect things such as a lack of export pipeline or tanker capacity for petroleum and natural gas, a lack of recoverable domestic resources constraining production of one or more fuel types, or an inability to increase imports more than a certain amount, again due to a lack of pipeline or shipping capacity, or other such factors. We use three time-series input data variables that specify the maximum allowable percentage increase in each of exports, imports, and production, subscripted by fuel type. These percentages are applied to the BAU quantities in the first simulated year, which gives us the maximum possible increase in absolute terms. Each cap is therefore a fixed absolute amount above first-year BAU levels, rather than a share of each year's BAU quantity. For imports and production, we also calculate the total cap, which is simply the first-year BAU quantity plus the maximum possible increase, so we can use these variables later in the calculations on this sheet.

![fuel import, export, and production caps](/img/fuels-ImpExpProdCaps.png)

## Change in Fuel Exports

When the policy package changes domestic demand for a fuel (most commonly, reduces demand for fossil fuels), this can be accounted for by some combination of changes in exports, imports, and production. In the case of a reduction in domestic fuel demand, producers may be able to increase their exports and thereby avoid cutting production by the full amount of lost, domestic demand. Whether this is possible depends on the extent to which the modeled country has robust fuel export infrastructure, trading relationships, local laws (for instance, the U.S. banned petroleum exports from 1975 until 2015), etc.

To start this calculation, we find the change in total domestic fuel use caused by the policy package, by taking the difference between total fuel use in the BAU and policy cases. (Total fuel use is summed on the [Cross-Sector Totals](cross-sector-totals) sheet.) The change in total fuel use already includes the change in crude oil use from changes in production of secondary petroleum products, due to the linkage between change in NGPS fuel production (calculated on this sheet) and change in production by the NGPS industry in the [Industry sector](industry-ag-main). Quantization is used to dampen rounding error.  Byproduct fuels that industries make and burn on site are not traded, so we remove the change in byproduct fuel use from the change in total fuel use before balancing ('Change in Total Fuel Use Less Secondary and Byproduct Fuels').

Industries can also sell surplus gas into the national gas supply.  Surplus gas is gas an industry has beyond its own gas use: the methane in cracker off-gas that the chemicals industry frees when it electrifies its furnaces, methane captured at coal mines, oil and gas sites, landfills and wastewater plants, and by-product gas an industry no longer burns.  The input 'SoSBGS Share of Surplus Byproduct Gas Sold' gives, for each industry, the share that is sold (1 for every industry in the U.S. input data; gas that is not sold is flared or destroyed).  The [Industry](industry-ag-main) sheets calculate the amounts ('Total Surplus Byproduct Gas Sold' and its BAU twin), and the selling industry earns its own pretax gas price for off-gas and by-product gas, which lowers its fuel spending.  Captured methane earns nothing here, because the methane capture cost curves already count the value of the recovered gas.  On the Fuels sheet, 'Change in Surplus Byproduct Gas Sold Mapped to All Fuels' is the change from BAU in the total sold, placed on the natural gas row and zero for every other fuel, and we remove it from the change in total fuel use as well.  The sold gas supplies part of the region's gas demand, so it enters the balancing like a fall in gas demand: part of it raises exports (by the share in 'PoFDCtAE'), and the rest replaces domestic production and imports in the BAU proportions.  With 'SoSBGS' at zero, no gas is sold and this term is zero.

The BAU balancing sets production plus imports minus exports equal to all fuel use, including byproduct fuels.  In the policy case, that supply changes by the change in fuel use less the change in byproduct fuel use and less the change in surplus gas sold.  Policy-case supply therefore differs from policy-case total fuel use by those two amounts, with the opposite sign: if a policy lowers byproduct fuel use, supply exceeds total use by the amount of the fall.  This shows up for fuels with byproduct use, such as crude oil at refineries.  (Limits on production, imports and exports can also open a gap.)  The model has no output that reports the policy-case difference.

![change in total fuel use](/img/fuels-CngTotFuelUse.png)

We take in input data specifying the degree to which changes in domestic fuel use are compensated for by changes in exports (e.g. domestic fuel reductions cause increased exports, and vice versa). For a major petroleum-exporting country with a desire to sell as much fuel abroad as possible, the value for crude oil could be 1 (or close to it). For a country that is a large, net importer of a fuel, that fuel should have a value of zero, or close to it.

The variable `PoFDCtAE Percentage of Fuel Demand Change that Alters Exports` is a two-dimensional matrix, subscripted by `Source Fuel` and `Target Fuel`. This structure allows a change in demand for one fuel to alter exports of another. Note, however, that a change in demand for secondary petroleum products (petroleum gasoline, petroleum diesel, jet fuel/kerosene, heavy or residual fuel oil, and LPG/propane/butane) already reaches crude oil through the change in domestic refining activity, which is included in the change in total crude oil use (see above). Any resulting change in crude exports is therefore captured by the crude oil entry, and secondary petroleum products map only to their own exports. All of the target fuels for any source fuel need not add to 1 (a 100% share), since less than all of the change in demand for that fuel may lead to a change in exports, but the sum of the target fuels for any source fuel should not exceed 1. The variable `Change in Fuel Exports before Cap` sums across all `Source Fuel` types when evaluating the final change in exports of a `Target Fuel`, to capture the contributions from any/all source fuels.

We also check to ensure that if exports are being reduced, they cannot be reduced below zero. (We track imports separately, not in the form of negative exports. This is crucial, since some countries both import and export the same fuel in the same year.)

<!-- TODO: screenshot may need replacement — the export response now reads 'Change in Total Fuel Use Less Secondary and Byproduct Fuels' -->
![change in fuel exports before cap](/img/fuels-CngFuelExportsBeforeCap.png)

We ensure that the change in exports, if an increase, is not larger than the maximum allowed increase in fuel exports for each fuel.

![checking against export cap](/img/fuels-CheckExportCap.png)

Next, we find the change in fuel exports caused by the Fuel Export Reduction policy lever, if it is enabled. The base quantity from which the lever calculates is the BAU export quantity, plus any policy-driven change (i.e. the export reduction lever targets not only BAU exports but also exports induced by the other policies in the policy package).

![fuel export reduction policy](/img/fuels-ExportReductionPolicy.png)

Finally, we sum the change in exports due to changes in domestic demand, the change in exports due to the export reduction policy, any additional production from expanded oil and gas leasing, which is assumed to be exported, and the change in hydrogen exports ('Change in Fuel Exports due to Hydrogen Export Demand'), to find the total change in fuel exports.  The leasing increment is added after the export cap check, so it is not limited by the export cap.  We ensure exports cannot go below zero by checking against the BAU level of exports.

<!-- TODO: screenshot may need replacement — 'Change in Fuel Exports' now includes 'Change in Fuel Exports due to Hydrogen Export Demand' -->
![change in fuel exports](/img/fuels-CngFuelExports.png)

## Components of Changes in Fuel Production and Imports

Our next task is to calculate the change in fuel production and fuel imports. We begin by calculating a number of components, which we will add up to find the final changes in fuel production and imports. Much of the complexity of the logic here pertains to the import and production caps, and what to do if one or both of these caps is exceeded (e.g. domestic demand for a fuel grows so much that the import and production caps cannot both be obeyed).

One of these components is a policy-driven increase in domestic fuel production from expanded oil and gas leasing. When enabled by a boolean policy lever, the model adds a specified increase in natural gas and crude oil production — drawn from input data representing additional output from increased leasing auctions — into the production and import calculation. Because this increment is added to both production and exports, it leaves domestic fuel supply unchanged, and it leaves imports unchanged unless the production cap is reached (see below).

We begin by finding the change in domestic fuel use that must be accounted for by changes in production and imports. Generally, this is simply the change in demand (less secondary and byproduct fuels) that hasn't already been accounted for via change in fuel exports, discussed above. However, note that:

- Any reduced exports specifically caused by the export reduction come out of domestic production, not imports. This is because most of a fuel that is exported is produced domestically, not imported and then simply exported again, so reducing exports will tend to overwhelmingly target domestic production, not imports. (Changing crude oil to a refined fuel counts as domestic production of the refined fuel type.)

- Any additional production from expanded oil and gas leasing (a policy lever) is also excluded, since that production is added to the change in production separately (see below).

![change in fuel use remaining after accounting for change in exports](/img/fuels-CngFuelUseRemainingAfterExports.png)

We apportion this remaining change in fuel use into change in production and change in imports by the relative importance of these two modes for each fuel. For example, if a fuel is 100% imported in the BAU case, then 100% of the remaining change in demand for that fuel will come out of imports. If a fuel is 50% imported and 50% produced domestically, then half of the remaining change in demand for that fuel will come out of imports and half out of domestic production.

For this apportionment, we must use BAU production and imports, not policy case versions of these variables, to avoid oscillation that occurs when apportioning reductions in production/imports. Reductions in one mode (such as imports) decrease the importance of that mode, causing the other mode (i.e. production) to receive a larger share of the reduction the following year, which causes the first mode to get the larger share in the year after that, and so on.

The change in production before caps also includes any additional production from expanded oil and gas leasing, so this increment is subject to the production cap.

![change in fuel imports and fuel production before caps](/img/fuels-CngImprtProdBeforeCaps.png)

The remaining change in fuel use must be accounted for through changes in imports or production - fuel cannot appear out of nowhere to meet domestic demand, nor can imported or produced fuel vanish into nowhere.  Therefore, we must include model structure to handle the case where one or both caps has been set so low that the calculated change in imports or production would exceed the cap.

First, we handle the case where only one cap is exceeded. If production would exceed production cap and there is room under the import cap, shift as much production to imports as we need in order to fully account for the excess production, or until the import cap is reached, whichever happens first. Vice versa if imports would exceed the import cap and there is room under the production cap.

![shift between fuel imports and production if only one cap is exceeded](/img/fuels-ShiftBetweenImpProdCaps.png)

If the change in fuel demand is large enough to exceed both the production and import caps, then there will be non-zero values in one or both of the variables `Production Exceeding Both Caps` and `Imports Exceeding Both Caps`. We sum them to get the total excess change in fuel demand that cannot be accomodated under either cap.

![exceeding both production and import caps](/img/fuels-ExceedingBothCaps.png)

If both the production and import caps are exceeded, we allocate the excess change in fuel use to production and imports, exceeding both caps proportionately to the cap sizes.

![allocating excess change in fuel use above production and import caps](/img/fuels-AllocateExcessAboveBothCaps.png)

We now have all of the components we need to calculate the change in fuel imports and change in fuel production.

## Fuel Production and Fuel Imports

To find the change in fuel production, we add up the previously-calculated quantities:

- The change in fuel exports due to the export reduction policy
- The lower of:
  - The change in production caused by domestic demand, plus any additional production from expanded oil and gas leasing
  - The maximum allowed increase in production
- Imports shifted to production due to exceeding the imports cap
- Changes in fuel use that exceed both caps assigned to production

We also check against BAU production (after GDP adjustment) to ensure the value cannot become negative. We then add the change in production to BAU production to find the policy case fuel production.

![change in fuel production](/img/fuels-ChangeInProduction.png)

The change in imports is calculated analogously, except the export reduction policy plays no role, as all reduced imports come out of domestic production (for reasons explained above).

![change in fuel imports](/img/fuels-ChangeInImports.png)

## Fuel Exports and Import/Export Cash Flows

We calculate the policy case fuel exports, which is simply the BAU fuel exports (after GDP adjustment), plus the previously-calculated change in fuel exports.

![fuel exports](/img/fuels-FuelExports.png)

We multiply fuel exports by a time-series input variable, `IMFPbFT International Market Fuel Price by Fuel Type`, that specifies the price that is commanded by each fuel when sold abroad (e.g. on the international market). It is important to use a different set of prices here than those used for domestic consumers (specified in `BFPAT BAU Pretax Fuel Price by Sector`), since fuel-exporting countries may charge more to foreign buyers than to their own households and businesses. This gives us total fuel export revenues, which we use to populate an output graph. We also multiply the change in exports by the international market price, to get the change in fuel export revenues caused by the policy package.

![fuel export revenues](/img/fuels-ExportRevenues.png)

Finally, we handle export taxes on fuels. Export duties [were common in the 1700s, but are seldom used today](https://www.britannica.com/topic/tariff#ref592273) (as their costs typically are borne by the domestic producer, who receives the international market price minus the export tax, making their goods less competitive relative to foreign competitors). However, a few resource-rich countries use export duties to raise government revenue, and the EPS supports this calculation. Export revenues are allocated between government and domestic fuel suppliers.

![fuel export tax](/img/fuels-ExportTax.png)

We also calculate the amount spent on fuel imports, with fuel purchased at the international market price. If fuel industries are selling more fuel, they get added revenue for those sales in the fuel-using model sectors (e.g. Transportation, Buildings, Industry, etc.). This calculation is the cost to the fuel suppliers to acquire the fuel, if they purchase it from abroad.

Sales or excise taxes on fuel are assumed to apply both to domestically-produced and imported fuels, and are handled in the demand sectors. (The EPS does not currently support import duties that are on top of and additional to sales/excise taxes applied to both domestically-produced and imported fuels.)

![fuel import expenditures](/img/fuels-ImportExpenditures.png)

## Embedded CO<sub>2</sub> in Exported Fuels

We calculate the CO<sub>2</sub> content embedded in exported fuels, to provide data for an output graph. The CO<sub>2</sub>-intensity of each fuel (calculated earlier on this sheet, and described above) is multiplied by the quantity of exported fuel to find the total embedded CO<sub>2</sub>. We similarly calculate the change in embedded CO<sub>2</sub> due to the policy package. These metrics help identify the extent to which a policy package may be moving fuel emissions overseas rather than eliminating those emissions, particularly in fuel-producing countries.

![embedded CO2 in exported fuels](/img/fuels-EmbeddedCO2.png)

## Adding Electricity Imports and Exports

We wish to produce variables using the `All Fuels` subscript that contain import, export, and production data for all fuels, including energy carriers (electricity, district heat, and hydrogen), to facilitate creating output graphs.  Therefore, we have a structure whose entire purpose is to add electricity imports and exports, and the changes in these quantities, into the "electricity" subscript element in the variables totaling energy exports, change in energy exports, energy export revenue, and change in energy export revenue.  We add electricity, district heat, and hydrogen to the similar variables, energy production and change in energy production: electricity is generation, district heat is total district heat use, and hydrogen is production summed over the hydrogen production pathways ('Change in Hydrogen Produced by Pathway' for the change).  (The EPS assumes there is no international market for district heat, given the difficulties in storing and transporting it.  Hydrogen exports are only of the clean grades (green and low carbon).  Hydrogen exports enter the fuel export ledger through 'Change in Fuel Exports due to Hydrogen Export Demand,' and hydrogen imports reduce what the region's hydrogen plants must produce.  See [Hydrogen Supply](hydrogen-supply#imports-and-exports).)  We also use quantization at this stage to dampen rounding error.

## Change in Fuel Subsidy Payments

The fuels sheet is also where we total the change in government fuel subsidies. We multiply fuel production, calculated above, by the subsidy amount per unit energy produced (after modification, if any, by the BAU subsidy reduction policy lever) to find the total subsidy payment for each fuel type. We take the difference between the BAU and policy case versions of this total to find the change caused by the policy package.

![change in fuel subsidies paid](/img/fuels-ChangeInSubsidiesPaid.png)

## Allocating Changes in Expenditures and Revenues

As we have changes in cash flows calculated on the Fuels sheet (largely pertaining to fuel imports and exports), we need a structure to assign these changes to specific cash flow entities, in a way similar to these assignments on the "Cash Flow" sheets of the various sectors in the EPS (Transportation, Industry, etc.) These changes then feed into totals on the [Cross-Sector Totals](cross-sector-totals) sheet and into the [Input-Ouput model](io-model).

Changes in fuel subsidies paid are allocated to the government, while changes in expenditures to import fuels are assigned to the corresponding fuel suppliers by fuel type. (Domestic fuel suppliers include both producers and importers of a fuel - that is, a domestic company that supplies a fuel is a fuel supplier, whether it purchased that fuel from abroad or produced it themselves.)

![allocating fuels sheet expenditures](/img/fuels-AllocatingExpenditures.png)

Changes in export tax revenues are assigned to government. Proceeds from exporting fuel (selling fuel abroad) are assigned to the corresponding fuel suppliers by fuel type.

![allocating fuels sheet revenues](/img/fuels-AllocatingRevenues.png)

## Additional Variables for Use in Input-Output Model

For the fossil fuel and energy utility ISIC codes, the [Input-Output Model](io-model#calculating-change-in-gdp-jobs-and-employee-compensation) estimates the fuel share of direct jobs, employee compensation, and value added from the change in physical fuel production mapped to those ISIC codes, so changes in fuel prices do not adjust job intensities.  The mapping ('Change in Fuel Production Mapped to ISIC Codes') sends coal production to ISIC 05, natural gas and crude oil production to ISIC 06, secondary petroleum products to ISIC 19, natural gas production plus heat production plus natural gas imports to ISIC 352T353, and the change in electricity generation to ISIC 351.  Biomass production is mapped to ISIC 02 and nuclear fuel to ISIC 07, but these two codes have no BAU physical index, so their jobs and value added still follow their dollar output.  The BAU version of the mapping ('BAU Fuel Production Mapped to ISIC Codes') gives the jobs and value added per unit of energy.

We also use the fuels sheet to calculate a variable that tracks the percent change in energy production and imports vs. the initial year by ISIC code, for use in the [Input-Output Model](io-model) to calculate changes in employment and employee compensation for energy industries. We calculate the change in BAU production and BAU imports of each fuel relative to the initial year, weight each fuel by its share of BAU production within each ISIC code, and divide by the similarly weighted initial-year production and imports to find the percent change by ISIC code.

![percent change in BAU energy productiona and imports vs initial year by ISIC code](/img/fuels-PercCngFuelISIC.png)

---
*This page was last updated in version 5.0.0.*
