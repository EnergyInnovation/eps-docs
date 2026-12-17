---
title: Industry - Efficiency Measures and Equipment
---
## General Notes

This page describes how the Industry sector tracks the equipment that uses energy, how that equipment is retired and replaced, and how efficiency policies change the energy it uses.  It covers five topics:

* the industrial process categories, including the five heat temperature bands
* the stock of industrial equipment: how it is tracked by process and by year of purchase, and how it retires
* early retirement of equipment that was in place when the model run starts
* the efficiency of newly purchased equipment, and efficiency standards for that equipment
* waste heat recovery measures and process efficiency measures: what they are, when firms adopt them, how they change energy use, and what they cost

The page continues from the [Industry and Agriculture - Main](industry-ag-main) sheet, which finds industrial output and the baseline (BAU) fuel use of each industry.  The equations described here are the same in every EPS region.  Only the input data differ by region, and we note U.S. input data where they matter.

Throughout this page, "BAU" means the business-as-usual case.  Most variables here have a BAU twin that follows the same logic without any policy lever, so the model can report changes relative to BAU.

## Industrial Processes and Temperature Bands

Industrial energy is not used for one purpose.  A firm that needs steam at 150 degrees C, a motor that turns a pump, and the lights in a warehouse all consume energy, but they can be served by different equipment, and they can switch to different fuels.  The EPS therefore splits each industry's energy use among eleven 'Industrial Process' categories:

| Process | What it covers |
| --- | --- |
| heat below 100 C | process heat delivered at temperatures below 100 degrees C |
| heat 100 to 200 C | process heat between 100 and 200 degrees C |
| heat 200 to 500 C | process heat between 200 and 500 degrees C |
| heat 500 to 1000 C | process heat between 500 and 1000 degrees C |
| heat above 1000 C | process heat above 1000 degrees C |
| cooling | process cooling and refrigeration |
| machine drive | motors and the pumps, fans, compressors and other machines they power |
| other processes | other energy use that serves production but does not fit the categories above |
| facility HVAC | heating, cooling and ventilation of buildings on the industrial site |
| facility lighting | lighting of buildings on the industrial site |
| other nonprocess | other energy use that does not serve production, including mobile equipment such as tractors and construction and mining machinery |

The first five categories are the heat temperature bands.  Boilers and direct-fired equipment are not separate categories: the energy they use is placed in the band that matches the temperature of the heat they deliver.  The bands sit first in the list because several calculations use the first five elements as a group.  Four other subscripts are built from this one:

* 'industrial heating process' is the five heat bands.
* 'low temperature heating process' is the two coolest bands (below 100 C and 100 to 200 C), the range that heat pumps can serve.
* 'industrial process end use' is the eight production processes (the five bands, cooling, machine drive and other processes).  It is used where a module owns only production energy, such as the cement and iron and steel modules.
* 'industrial nonprocess end use' is facility HVAC, facility lighting and other nonprocess.

The share of each fuel that each industry uses in each process comes from the input 'BPFUbIP BAU Percentage Fuel Use by Industrial Process'.  Where that input has no breakdown for a fuel that an industry does use, the model falls back on a generic split by process ('BPFUbIP Fallback Fuel Use Shares by Process for Missing Data'), so no fuel use is lost; the result is 'BAU Percentage Fuel Use by Industrial Process with Fallback Data'.  We multiply the industry's BAU fuel use by these shares to get 'BAU Industrial Equipment Energy Use from Input Data by Industrial Process'.

In the U.S. EPS, the process shares come from the Energy Information Administration's (EIA) 2022 Manufacturing Energy Consumption Survey, Table 5.2.  For agriculture, mining, and biomass in all industries, they come from a table of industrial energy use that EIA prepared for the 2023 Annual Energy Outlook on request.  Heat is split into temperature bands using industry-level temperature breakdowns from Madeddu et al. (2020, *The CO2 reduction potential for the European industry via direct electrification of heat supply*, Environmental Research Letters, Supplementary Table A.2) and from Deshpande et al. (2026, the Industrial Transformation Technology and Investment Model, Energy Innovation).  Temperature breakdowns exist only for fuels that are burned; for electricity used in process heating, the model applies the same band shares as for fossil fuels in that industry.

<!-- TODO: PoONEUTiMEbIC workbook About says the mobile-equipment share belongs to "other process", but the equations (capital cost) and the retirement curve apply it to 'other nonprocess'; staff to confirm where mobile equipment energy is placed in the U.S. data -->

### Electricity-Equivalent Energy

Electric equipment needs less energy than fuel-burning equipment to deliver the same heat or the same motion.  A heat pump, for example, moves more heat than the electricity it consumes.  To compare and share out equipment on a common basis, the model tracks equipment output and energy intensity in "electricity equivalent" terms: the energy the equipment would need if it ran on electricity.  The input 'PIFURfE Percentage Industry Fuel Use Reduction for Electricity' (by industry and process) gives the fraction by which electricity use is lower than fuel use for the same service.  A fuel's own energy use is its electricity-equivalent energy divided by one minus that fraction.  Electricity itself needs no conversion.

## Tracking the Stock of Industrial Equipment

### What the Stock Measures

For each industry and process, the model tracks equipment as productive capacity: the output (in the model's output currency, per year) that the surviving equipment could make.  It does not count individual machines.  The stock has three parts:

* **Preexisting equipment** is everything that was in place when the model run starts.  We do not track its individual purchase years.
* **Equipment installed during the model run** is tracked separately for each year of purchase, using the 'Model Run Vintage' subscript.  There is one element for each model year, from the start year to the final year.  (The model also has a longer list, 'Modeled Vintage', running from 1950; the shorter list keeps the model's output files small.)
* **New equipment** is the equipment bought this year.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Potential Output from Preexisting Industrial Equipment', 'Potential Output from Industrial Equipment Installed During Model Run', 'Potential Output from Retiring Industrial Equipment Installed During Model Run', 'Potential Output from Retiring Preexisting Industrial Equipment', 'Output from New Industrial Equipment'. Suggested filename: industry-efficiency-measures-EquipmentStock.png -->

### Buying New Equipment

Each year, the industry must make the output it is asked to make.  We start from the previous year's output of the industry ('Last Year Output by ISIC Code with Fuels Based on Energy Content').  For the part of an industry's products that are fuels ('FoPTaFbIC Fractions of Products That are Fuels by ISIC Code'), output follows domestic energy production instead of dollar output: it is the start-year output of that part times one plus last year's percent change in domestic energy production since the start year.  'Domestically Produced Energy by Producing ISIC Code' measures that production.  It is 'Total Primary Energy Use by Producing ISIC Code' (primary energy use of each fuel, assigned to the industry that produces it through 'FtPICM Fuel to Producing ISIC Code Map') times 'Domestic Content Share of Consumption by ISIC Code'.  'Initial Domestically Produced Energy by Producing ISIC Code' holds its start-year value, and the percent change compares the current value with it.  Each of the three variables has a BAU twin ('BAU Domestically Produced Energy by Producing ISIC Code', 'BAU Initial Domestically Produced Energy by Producing ISIC Code' and 'BAU Total Primary Energy Use by Producing ISIC Code'), which feeds the BAU stock calculation and uses the domestic content share from exogenous data.  We give each process its share of that output.  That share is fixed by the BAU energy use by process described above ('Total BAU Fuel Use for Energy Purposes by Industrial Process in Electricity Equivalent').  From the result we subtract the output that surviving equipment could still make: the equipment installed during the run (as it stood at the start of the year, less what retires this year) plus the surviving preexisting equipment.  If there is a shortfall, the industry buys new equipment to fill it.  If there is no shortfall, it buys nothing and the output of the new equipment is zero ('Output from New Industrial Equipment').

The stock is sized to meet the industry's output, so any policy that retires equipment early, or any change in production, shows up as more or less new equipment bought that year.  Early retirement therefore does not change how much a plant produces.  It changes what equipment makes the output.

### Retiring Equipment Installed During the Model Run

Each purchase year's equipment retires with age.  The input 'IESD FoIERbA Fraction of Industrial Equipment Retiring by Age' gives, for each process, the share of the equipment still surviving from a purchase year that retires at each age, up to a maximum age after which none survives.  We look up the age of each purchase year ('Years Elapsed Since Model Run Vintage') and apply the share to the capacity that survived to the start of the year ('Retiring Share of Industrial Equipment Desired Due to Equipment Age' and 'Potential Output from Retiring Industrial Equipment Installed During Model Run').

In the U.S. EPS, the heat bands share one curve, with an average equipment life of about 40 years and a maximum of about 90.  The curve is a Weibull distribution fitted to the ages at which industrial combined heat and power plants retired in EIA Form 860 (2023 data).  Cooling, machine drive and other processes use an average of 26 years and a maximum of 58, scaled from the average life of other machinery in Erumban (2008, *Lifetimes of Machinery and Equipment: Evidence from Dutch Manufacturing*).  Facility lighting (9 years on average) and facility HVAC (17.5 years) use lifetimes taken from the commercial buildings data, and other nonprocess uses a 15-year average with a maximum of 33 years, which represents mobile equipment.  The workbook states the rationale for these choices on its About tab.

### Retiring Preexisting Equipment

Preexisting equipment retires according to a cumulative curve, counted in years from the start year: the share of the start-year stock that has retired by each year ('IESD Fraction of Preexisting Equipment Retired Naturally by Age').  The curve is generated from the same lifetime assumptions as the curve above.  Each year, the capacity retired is the start-year capacity ('Initial Output by Industry Category and Process') times the increase in the cumulative share ('This Year Fraction of Initial Industrial Equipment Retired').

Some regions have only a few large plants in an industry, so a smooth curve would not reflect the lumpy way those plants actually close.  For these cases, a region can supply an explicit retirement schedule for an industry ('BIISRP BAU Individual Industrial Site Retirement Profile', the cumulative share retired by year) and switch it on with 'BIISRP Boolean Use Individual Industrial Site Retirement Profile'.  Where the switch is on, the schedule replaces the smooth curve for that industry.  In the U.S. EPS, only iron and steel uses a schedule, built from plant data in the Global Energy Monitor's Global Iron and Steel Tracker (September 2025 release).

The model combines the two ways of retiring equipment with the early retirement policy in 'Fraction of All Preexisting Industrial Equipment Retired', described in the next section.

### From Stock to Energy Use

Not all surviving equipment has to run all the time.  The 'Industrial Equipment Utilization Factor' is the ratio of the output that a process must make to the output its surviving equipment could make, capped at one.  The output that a process must make is last year's output of the industry, times the process's share of the industry's BAU energy use (the same share that sizes new purchases above).  Output from each part of the stock is its potential output times this factor.  When a process must make less than its equipment could make, the equipment runs at a lower utilization.

Each part of the stock carries its own fuel shares and its own energy intensity (electricity-equivalent energy per unit of output):

* Equipment installed in a given purchase year keeps the fuel shares and the energy intensity it had when it was bought ('Last Year Industrial Equipment Fuel Type Shares in Electricity Equivalent by Vintage' and 'Last Year Energy Intensity of Industrial Production by Fuel and Vintage in Electricity Equivalent').  An efficiency improvement or a fuel switch therefore reaches only the equipment bought after it begins.
* This year's purchases use this year's fuel shares ('Share of New Industrial Equipment by Fuel Type and Process in Electricity Equivalent') and this year's intensity ('Energy Intensity of Industrial Production by Fuel and Process for New Equipment in Electricity Equivalent').  The fuel shares come from the fuel choice calculation; see the [Industry and Agriculture - Main](industry-ag-main) sheet.
* Preexisting equipment keeps the start-year intensity and the start-year fuel shares, adjusted for early retirement.

We multiply output by fuel share by intensity for each part of the stock and add the parts.  Converting from electricity-equivalent terms to each fuel's own energy gives 'Industrial Equipment Energy Use by Fuel Type and Process before Waste Heat Recovery'.  For the cement industry and the iron and steel industry, the energy used in the eight production processes comes instead from the cement and steel modules, and the stock calculation above supplies their nonprocess end uses.  The chemicals industry adds electricity for electrified heat from the chemicals module.

The next two steps apply waste heat recovery measures, which change the heat bands only ('Industrial Equipment Energy Use by Fuel Type and Process before Process Improvements'), and then process efficiency measures, which change every process ('Industrial Equipment Energy Use by Fuel Type and Process').  We describe them below.  The result is the industrial energy use by fuel and process that feeds the totals on the [Industry and Agriculture - Main](industry-ag-main) sheet, the electricity demand by hour on the [Electricity Sector](electricity-sector-main) sheet, and the output graphs.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Industrial Equipment Energy Use by Fuel Type and Process before Waste Heat Recovery', 'Industrial Equipment Energy Use by Fuel Type and Process before Process Improvements', 'Industrial Equipment Energy Use by Fuel Type and Process', 'Efficiency Measure Energy Use Multiplier', 'WHR Measure Energy Use Multiplier'. Suggested filename: industry-efficiency-measures-EquipmentEnergyUse.png -->

The BAU case follows the same stock calculation with BAU inputs (the variables that begin with "BAU", on the Industry - BAU view).  It has no waste heat recovery or process efficiency measures: BAU energy use is taken from input data, which reflects whatever level of these measures the baseline includes.

### Equipment Lifetime and the Purchase Decision

The stock calculation above uses the full retirement curves.  A different input, 'IESD Average Age at Which Equipment Retires', is not used to track equipment.  It sets the number of years over which a buyer weighs the savings in fuel and operating cost when comparing fuels for new equipment, as part of the present value calculation in the fuel choice described on the [Industry and Agriculture - Main](industry-ag-main) sheet.

<!-- TODO: KB equipment-lifetime-two-numbers: the U.S. data set this window to 10 years for every process while the retirement curves average about 40 years for heat; the team has not resolved whether 10 is a deliberate decision horizon -->

## Early Retirement of Preexisting Equipment

The early retirement policy lets the user ask for a minimum share of the start-year equipment to be retired by the end of the policy schedule.  The lever is 'Minimum Share of Start Year Industrial Equipment Retired'.  It is set by industry and by process, between zero and one.  The policy implementation schedule phases it in over time ('Minimum Share of Start Year Industrial Equipment Retired To Date').  The value to date never falls from one year to the next, because retired equipment does not come back.

Not all equipment qualifies.  The input 'IFTQfEERP Industrial Fuel Types Qualifying for Early Equipment Retirement Policy' marks each fuel as qualifying (one) or not (zero).  Only the start-year equipment that runs on qualifying fuels is subject to the minimum.  The share of a process's start-year equipment that runs on qualifying fuels comes from the start-year fuel shares ('Start Year BAU Fuel Type Shares in Electricity Equivalent').  In the U.S. input data, every fuel except electricity, purchased heat and hydrogen qualifies, which includes biomass.

The minimum acts as a floor on the retirement that would happen anyway.  For each industry and process, 'Fraction of Preexisting Industrial Equipment Retired by Natural Aging Curves' takes the larger of two things: the natural curve, or a blend in which the equipment on non-qualifying fuels follows the natural curve and the equipment on qualifying fuels is retired up to the minimum.  Where an industry uses a site-specific schedule, 'Fraction of Preexisting Industrial Equipment Retired by Industry Specific Retirement Profile' does the same with that schedule in place of the natural curve.  'Fraction of All Preexisting Industrial Equipment Retired' chooses between these two according to the switch described above.  The policy has no effect once the natural curve has already retired more than the minimum.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Minimum Share of Start Year Industrial Equipment Retired To Date', 'IFTQfEERP Industrial Fuel Types Qualifying for Early Equipment Retirement Policy', 'IESD Fraction of Preexisting Equipment Retired Naturally by Age', 'BIISRP BAU Individual Industrial Site Retirement Profile', 'Fraction of All Preexisting Industrial Equipment Retired', 'Preexisting Industrial Equipment Fuel Type Shares in Electricity Equivalent Adjusted by Early Retirement Policy'. Suggested filename: industry-efficiency-measures-EarlyRetirement.png -->

Because equipment on qualifying fuels retires faster than the rest, the fuel mix of the surviving preexisting equipment shifts toward the fuels that do not qualify.  'Preexisting Industrial Equipment Fuel Type Shares in Electricity Equivalent Adjusted by Early Retirement Policy' rescales the start-year fuel shares so that each group's remaining share matches what is left of it.

The retired capacity is replaced through the purchase calculation described above.  The new equipment is bought with the current fuel shares and the current intensity, so retiring old fossil-fueled equipment early pulls forward the purchases of new, usually more efficient and often electric, equipment.  The new equipment's capital cost enters the industry's cash flows as part of its purchases of new equipment.  The equipment cash flows do not include a separate payment for the remaining life of the retired equipment.

## Efficiency of New Equipment

### The Baseline Path

Each year's new equipment is more efficient than the last year's, even without policy.  The input 'BIEEI BAU Industrial Equipment Efficiency Improvement' (by process and fuel) gives the annual rate.  The BAU energy intensity of new equipment is the previous year's value divided by one plus that rate ('BAU New Industrial Equipment Energy Intensity').  It cannot fall below a floor, 'IEMUEF Industrial Equipment Minimum Unit Energy Factor', that represents the limit of what a given process and fuel can reach.  In electricity-equivalent terms, the energy intensity of new equipment is the industry's start-year energy intensity times the new equipment's intensity, divided by the start-year unit energy factor of the process and fuel ('SYIEUEFbIPaF Start Year Industrial Equipment Unit Energy Factor by Industrial Process and Fuel'); see 'Energy Intensity of Industrial Production by Fuel and Process for New Equipment in Electricity Equivalent'.

In the U.S. EPS, the annual improvement rates and the minimum factors come from the EIA's Annual Energy Outlook Industrial Demand Module assumptions (Table 3), with the minimum factors also drawing on U.S. Department of Energy process heating guidance.  The exception is combustion fuels in the five heat bands: their rates vary by year and reflect the growing use of burners with built-in heat recovery, trending toward 2050 levels derived from Kermeli et al. (2022) (only 30 percent of the additional adoption in that study is assumed to happen in the baseline), plus a residual improvement of 0.2 percent per year.  The two bands below 200 degrees C get only the residual improvement, because burner heat recovery does not apply there.  Start-year unit energy factors for heat pumps, combustion, and electric process heat draw on EIA, Agora Industry's Power-2-Heat cost calculator, and U.S. Department of Energy process-heating guidance; the workbooks list each source.

### Responses to Fuel Prices and Efficiency Standards

In the policy case, the intensity of new equipment can differ from BAU for two reasons.

First, buyers respond to fuel costs.  If the cost of a fuel is expected to rise relative to BAU, buyers pick more efficient equipment ('New Indst Eqpt Energy Intensity Multiplier due to Changes in Fuel Costs').  The response uses a constant elasticity.

Second, the user can set efficiency standards.  There are two levers, both set by industry and process: 'Perc Improvement in Eqpt Efficiency Stds Above BAU for Electricity' applies to equipment that runs on electricity, and 'Perc Improvement in Eqpt Efficiency Stds Above BAU for Combustible Fuels' applies to equipment that runs on any other fuel.  Each lever is the improvement in efficiency above BAU for equipment bought in that year, after the policy implementation schedule is applied.  A setting of 0.25 means the new equipment delivers 25 percent more service per unit of energy, which is an energy intensity 20 percent lower than BAU: the multiplier on intensity is one divided by one plus the setting ('New Industrial Equipment Energy Intensity Multiplier from Efficiency Stds').

The model does not stack the two effects when the standard is binding.  Where a standard is set, the new equipment's intensity multiplier is the lower of the fuel-price response and the standard ('New Indst Eqpt Energy Intensity Multiplier due to Efficiency Adjustments').  A standard therefore acts as a floor on efficiency: it guarantees at least its improvement, and a fuel-price response that is already larger still applies.  Where no standard is set, only the fuel-price response applies.  The new intensity is this multiplier times the BAU intensity, but not below the floor ('New Industrial Equipment Energy Intensity').

Standards apply only to equipment bought while they are in effect.  They do not touch the preexisting stock, and the equipment bought in earlier years keeps its intensity.  The energy savings therefore build as the stock turns over, which for long-lived heating equipment takes decades.

More efficient equipment costs more.  We measure the improvement of the new equipment against BAU, whatever its cause ('Improvement in New Industrial Eqpt Energy Intensity vs BAU'), and raise the equipment's price by that improvement times the input 'EoIEPwEEI Elasticity of Industrial Eqpt Price wrt Energy Eff Improvement' (by process and fuel) in 'Price Increase for New Indst Eqpt Due to Energy Intensity Improvement'.  This raises the capital cost per unit of annual energy ('Industrial Equipment Capital Cost per Unit Energy Before Clean Heat Subsidy'), which affects fuel choice and the capital spending in the cash flows.

In the U.S. EPS, the price elasticities come from technical support documents that the U.S. Department of Energy published when it set efficiency standards for appliances and commercial and industrial equipment (for pumps, motors, boilers, and other equipment), supplemented by European Commission ecodesign studies and a few other sources, including EIA's Manufacturing Energy Consumption Survey (Table 5.2).  The workbook lists each document.  The value for "other processes" is a placeholder: the average of the heat, cooling and machine drive values.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'BAU New Industrial Equipment Energy Intensity', 'New Indst Eqpt Energy Intensity Multiplier due to Changes in Fuel Costs', 'New Industrial Equipment Energy Intensity Multiplier from Efficiency Stds', 'New Indst Eqpt Energy Intensity Multiplier due to Efficiency Adjustments', 'New Industrial Equipment Energy Intensity', 'Price Increase for New Indst Eqpt Due to Energy Intensity Improvement'. Suggested filename: industry-efficiency-measures-NewEquipmentEfficiency.png -->

## Waste Heat Recovery and Process Efficiency Measures

Beyond the efficiency of the equipment itself, firms can save energy by recovering heat that would otherwise be lost and by improving how processes are run.  The EPS represents these actions as two sets of measures.  The 'Measure Set' subscript lists them, along with a third entry, industrial CHP conversion, that follows the same adoption pattern and is described on [Industrial Combined Heat and Power](industry-chp):

* **Waste heat recovery measures** capture heat from exhaust gases, cooling streams, and similar sources, and put it to use.  Examples include economizers on boilers, heat recovery from cement kiln coolers, and heat recovery from steel furnaces.  They reduce the energy used for heating, so the model applies them to the five heat bands only.
* **Process efficiency measures** improve the running of a process.  Examples include better process control, energy management systems, and more efficient drives.  They reduce energy use in all processes.

Recovery built into a burner, such as recuperative or regenerative burners, is already counted in the unit energy factors for equipment described above, so the measures here do not count it a second time.

### Defining the Measures

Each measure is a "slot" in a list: the 'Waste Heat Measure' list has seven slots per industry, and the 'Process Efficiency Measure' list has seventeen.  The slot number carries no meaning across industries, so slot 1 for one industry is a different technology from slot 1 for another.  An industry that has fewer measures than slots leaves the extra slots empty (zero savings).  The inputs for each slot are:

* 'WHMFSP Waste Heat Measure Fuel Savings Potential' and 'PEMFSP Process Efficiency Measure Fuel Savings Potential': the fraction of the industry's fuel use that the measure avoids when fully deployed.
* 'WHMESP Waste Heat Measure Elec Savings Potential' and 'PEMESP Process Efficiency Measure Elec Savings Potential': the fraction of the industry's electricity use that the measure avoids when fully deployed.
* 'WHMCC Waste Heat Measure Capital Cost per Unit Annual Energy Saved' and 'PEMCC Process Efficiency Measure Capital Cost per Unit Annual Energy Saved': the capital cost per unit of annual energy saved.
* 'WHMOC Waste Heat Measure OM Cost per Unit Energy Saved' and 'PEMOC Process Efficiency Measure OM Cost per Unit Energy Saved': the yearly operating and maintenance cost per unit of energy saved.
* 'WHMEL Waste Heat Measure Equipment Lifetime' and 'PEMEL Process Efficiency Measure Equipment Lifetime': how many years the measure's equipment lasts.
* 'WHMBDS Waste Heat Measure BAU Deployed Share by End Year' and 'PEMBDS Process Efficiency Measure BAU Deployed Share by End Year': the share of the measure's potential that the baseline already reaches by the final year of the run.  The model ramps this share up in a straight line from zero in the start year.  It caps what a policy can add, so a policy is credited only with deployment beyond what the baseline delivers.  A region whose baseline includes efficiency policy can use these inputs to represent it.

The savings potentials are shares of the energy that the measure acts on, so the physical savings scale with the energy the industry actually uses.  For waste heat measures, the fuel potential applies to the industry's fuel use in the five heat bands ('Industrial Heat Combustion Fuel Base for Measures', which includes all energy carriers other than electricity), and the electricity potential applies to its electricity use in the heat bands ('Industrial Heat Electricity Base for Measures').  For process efficiency measures, the bases are the industry's total fuel use and total electricity use ('Industrial Combustion Fuel Base for Measures' and 'Industrial Electricity Base for Measures').  Each base is the industry's energy use before measures are applied, so it already reflects fuel switching and efficiency standards.  The inputs are read from the PEaWHRP files as lists by industry and slot ('PEaWHRP WM Row' and 'PEaWHRP PM Row') and then arranged into the industry-by-slot arrays above.

<!-- TODO: PEaWHRP workbook column headers describe the fuel savings as a percent of the industry's total combustion fuel, but the waste heat equations apply them to heat-band fuel use only; staff to confirm which basis the potentials were sized on (P1 N18 covers the related energy-base mismatch) -->

Because heat recovery depends on there being heat to recover, we scale the waste heat measures by the 'Waste Heat Availability Index'.  The index compares last year's heating fuel use per unit of output with its start-year value, never above one.  If an industry electrifies its heat, its fuel-fired heating shrinks, the index falls, and the waste heat potential falls with it.  The process efficiency measures have no such index.

In the U.S. EPS, the measure potentials and costs come from Kermeli et al. (2022, *Energy efficiency potentials in the EU industry: impacts of deep decarbonization technologies*, Energy Efficiency 15), which reports savings and costs for individual measures in energy-intensive industries.  The U.S. input file converts the costs to U.S. dollars and fills gaps as follows.  Where Kermeli et al. do not cover a waste heat measure, the file adds generic economizer, condensing heat exchanger, and recuperator slots, sized from the literature potential and reduced by the heat recovery that burners already provide.  For the nineteen industries with no Kermeli measures, each carries one generic waste heat slot sized from the waste heat potential estimate of Bianchi et al. (cached in the file), at an assumed generic cost.  Capital costs for waste heat recovery equipment draw on U.S. Department of Energy steam tip sheets, Electric Power Research Institute (EPRI) report 1020134, and an industrial organic Rankine cycle capital cost survey.  Industry energy bases come from EIA's 2018 Manufacturing Energy Consumption Survey (Table 3.1).  Process efficiency measures exist in the U.S. data only for pulp, paper and printing; chemicals; glass; cement; iron and steel; and other metals, so the process efficiency measures have no effect in other industries.  Capital costs in the U.S. data are in 2012 dollars per BTU of annual savings capacity.

<!-- TODO: P1 22: waste heat recovery capex dollar year not stated for gap-fill and Bianchi-fill rows; P1 N18: model energy base differs from the 2018 MECS base used to size the percent savings (cement, steel, other metals electricity most) -->

### Cost Levels

Not every installation of a measure costs the same.  To let measures come in gradually as savings become more valuable, instead of switching on all at once, we split each measure's potential into five cost levels ('Measure Cost Level').  Each cost level holds a share of the potential ('MCLS Measure Cost Level Share') and multiplies the measure's cost by a factor ('MCLM Measure Cost Level Multiplier').  In the U.S. data, each level holds 20 percent of the potential, and the multipliers (0.62, 0.84, 1.00, 1.16 and 1.38) are the midpoints of five equal-probability slices of a normal distribution with a mean of 1 and a standard deviation of 0.3.  The multipliers affect only the adoption decision.  The cash flows use the unadjusted costs.

### Deciding Whether to Adopt a Measure

Firms adopt measures that pay back quickly.  We estimate the simple payback of each measure at each cost level as its capital cost divided by the yearly net savings:

* The yearly savings per unit of energy saved are the value of the energy saved ('Value of Waste Heat Measure Energy Savings' and 'Value of Process Efficiency Measure Energy Savings'), less the measure's operating cost.  The value is the average price of the fuel and electricity saved, weighted by how much of each the measure saves ('Blended Industrial Heat Fuel Cost per Unit Energy' and 'Blended Industrial Combustion Fuel Cost per Unit Energy', and the electricity price), plus any performance subsidy per unit of energy saved.  Prices include carbon taxes and other fuel taxes.
* The capital cost is the cost per unit of annual savings after any capital subsidy ('Waste Heat Measure Capital Cost per Unit Annual Energy Saved after Capital Subsidy' and 'Process Efficiency Measure Capital Cost per Unit Annual Energy Saved after Capital Subsidy').  Both costs are scaled by the cost-level multiplier.

If the net yearly savings are zero or negative, or the payback would exceed ten years, the model sets the payback to ten years ('Waste Heat Measure Simple Payback Period' and 'Process Efficiency Measure Simple Payback Period').  We also compute the payback at BAU prices and with no subsidies ('Waste Heat Measure Simple Payback Period at BAU Prices' and 'Process Efficiency Measure Simple Payback Period at BAU Prices'), using BAU fuel use and BAU prices.

Firms differ in how long a payback they accept.  The input 'PAC Payback Acceptance Curve' gives the share of firms that accept each simple payback, from zero to ten years, separately for each measure set.  The share falls as the payback gets longer.  A measure's tranche that is newly worthwhile ('Waste Heat Measure Tranche Economically Deployable' and 'Process Efficiency Measure Tranche Economically Deployable') is the increase in the accepting share, relative to the payback at BAU prices, divided by the gap between the share that accepts a zero-year payback and the share that accepts the BAU payback.  A measure whose payback falls to zero therefore becomes fully deployable.  The model treats firms that would accept the BAU payback as having already adopted, as the baseline energy use already reflects them.  A policy that shortens the payback, such as a higher carbon tax or a subsidy, therefore unlocks the firms with thresholds in between.  With no policy, the payback equals the BAU payback and the tranche is zero.

In the U.S. EPS, the curve is anchored on two studies of firms' responses to energy audit recommendations: Anderson and Newell (2004, "Information programs for technology adoption: the case of energy-efficiency audits", *Resource and Energy Economics* 26(1)), and Muthulingam et al. (2013, "Energy efficiency in small and medium-sized manufacturing firms: order effects and the adoption of process improvement recommendations", *Manufacturing & Service Operations Management* 15(4)).  Both find that about half of recommended projects are adopted at a payback of about one year.  The U.S. curve starts at 85 percent of firms at zero payback and falls to under one percent at ten years.  It has the same values for all three entries of the measure set: waste heat measures, process efficiency measures and industrial CHP conversion.

<!-- TODO: PAC workbook About describes the ceiling as (S(policy) - S(BAU)) / (1 - S(BAU)), but the equations divide by S(0) - S(BAU) so that a zero-year payback reaches 100 percent; confirm the About text is meant to be updated -->

### Deployment Over Time

For each industry, measure and cost level, we track the share of the potential that is deployed ('Deployed Fraction of Waste Heat Measure Potential' and 'Deployed Fraction of Process Efficiency Measure Potential').  It is a stock: it grows with new deployment and falls as the measure's equipment reaches the end of its lifetime.

New deployment ('New Waste Heat Measure Deployment This Year' and 'New Process Efficiency Measure Deployment This Year') aims at a target for the share deployed.  The target is the larger of two numbers, capped at the potential that the baseline has not already used up ('Waste Heat Measure Potential Remaining After BAU Deployment' and 'Process Efficiency Measure Potential Remaining After BAU Deployment'):

* the economic tranche described above, and
* the user's policy minimum, 'Min Fraction of Waste Heat Measure Potential Deployed' or 'Min Fraction of Process Efficiency Measure Potential Deployed', after the policy implementation schedule is applied.  This minimum is a standard: it requires the share of each measure's potential to be deployed whether or not the measure pays back.  It is set by industry and applies to every measure and cost level in that industry.

The model closes the gap between the target and the amount still deployed.  It does not close it all at once.  The economic channel starts only a fixed share of each year's unmet tranche, set by 'SoCEMDSiaY Share of Cost Effective Measure Deployment Started in a Year' (one fifth per year in the U.S. data, matching the convention for industrial carbon capture).  The policy minimum is not limited in this way: a binding standard deploys the whole unmet gap at once.  Equipment that reaches the end of its life is replaced in full, whenever the target still calls for it, because replacing worn-out equipment is routine maintenance and not a new adoption decision.

Equipment retires exactly one lifetime after it was installed ('Waste Heat Measure Deployment Retired This Year' and 'Process Efficiency Measure Deployment Retired This Year').  Unlike the equipment stock above, measures do not follow a retirement curve.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Waste Heat Measure Simple Payback Period', 'PAC Payback Acceptance Curve', 'Waste Heat Measure Tranche Economically Deployable', 'New Waste Heat Measure Deployment This Year', 'Deployed Fraction of Waste Heat Measure Potential', 'Waste Heat Measure Deployment Retired This Year'. Suggested filename: industry-efficiency-measures-WasteHeatDeployment.png -->

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Process Efficiency Measure Simple Payback Period', 'Process Efficiency Measure Tranche Economically Deployable', 'New Process Efficiency Measure Deployment This Year', 'Deployed Fraction of Process Efficiency Measure Potential', 'Process Efficiency Measure Deployment Retired This Year'. Suggested filename: industry-efficiency-measures-EfficiencyDeployment.png -->

### Applying the Measures to Energy Use

The share of each fuel's use that the measures avoid is the sum, across measures and cost levels, of the savings potential times the cost-level share times the deployed fraction.  For waste heat measures, we also multiply by the waste heat availability index.

* 'Fraction of Industrial Heat Fuel Use Avoided by Waste Heat Measures' and 'Fraction of Industrial Heat Electricity Use Avoided by Waste Heat Measures' apply to the heat bands.
* 'Fraction of Industrial Combustion Fuel Use Avoided by Efficiency Measures' and 'Fraction of Industrial Electricity Use Avoided by Efficiency Measures' apply to all processes.

Each fraction is capped at one.  One minus the fraction is a multiplier ('WHR Measure Energy Use Multiplier' and 'Efficiency Measure Energy Use Multiplier').  The multiplier on the electricity row uses the electricity fraction.  The multiplier on every other energy carrier (fuels and purchased heat) uses the fuel fraction.  We apply the waste heat multiplier first, to the heat bands, and then the efficiency multiplier to all processes.  The multipliers apply to energy use from both the whole stock and the new equipment, so measures reduce energy use in the preexisting stock as well as in new equipment.

Energy use reduces for the policy case only.  The multipliers feed the energy use that the Industry sector reports for the policy case, and through it, the fuel use, emissions, carbon taxes and electricity demand that depend on it.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Fraction of Industrial Heat Fuel Use Avoided by Waste Heat Measures', 'Fraction of Industrial Heat Electricity Use Avoided by Waste Heat Measures', 'Fraction of Industrial Combustion Fuel Use Avoided by Efficiency Measures', 'Fraction of Industrial Electricity Use Avoided by Efficiency Measures', 'WHR Measure Energy Use Multiplier', 'Efficiency Measure Energy Use Multiplier'. Suggested filename: industry-efficiency-measures-MeasureEnergyUse.png -->

### Policy Levers for Measures

Three levers are available for waste heat measures and three for process efficiency measures, each set by industry:

* the minimum share of potential deployed (a standard), described above;
* a capital subsidy: 'Perc Subsidy for Waste Heat Measure Capital Cost' and 'Perc Subsidy for Process Efficiency Measure Capital Cost' are the share of the capital cost the government pays, which shortens the payback used in the adoption decision;
* a performance subsidy: 'Waste Heat Measure Performance Subsidy' and 'Process Efficiency Measure Performance Subsidy' are payments per unit of energy saved, which add to the value of the savings and so shorten the payback.  The levers are entered per medium primary energy unit, the unit the web app displays (a million BTU in the U.S. EPS).  The model converts the currency in 'Waste Heat Measure Performance Subsidy in Dollars' and 'Process Efficiency Measure Performance Subsidy in Dollars', and divides by 'BpTPEU BTU per Medium Primary Energy Unit' where it uses the rate: in the value of the savings that the adoption decision reads, and in the amount paid, which multiplies the rate by the BTU saved.

Each lever has a "This Year" variable that applies the policy implementation schedule.

Carbon taxes and fuel taxes, which raise the value of energy saved, also bring measures forward through the payback test, because the prices in the payback include them.

## Cash Flows for Measure Equipment

The following cash flows are calculated on the Industry cash flow sheet.  The [Industry and Agriculture - Cash Flow](industry-ag-cash) sheet describes the rest of the industry cash flows.

* **Capital spending.**  New measure capital spending is the new deployment (times cost-level share, times the energy the measure acts on, times the capital cost per unit of annual savings, and for waste heat measures times the availability index), added over all measures ('New Waste Heat Measure Capital Expenditures', 'New Process Efficiency Measure Capital Expenditures', and the total 'New Measure Capital Expenditures', which also includes the capital spending on converting boilers to CHP).  The capital costs are the gross costs, before subsidies.  To avoid a circular calculation, the process efficiency bases use fuel use before waste heat savings, which slightly overstates process efficiency spending when waste heat measures are widely deployed.
* **Financing.**  The share of industry capital spending that firms finance ('SoICETAF Share of Industry Capital Expenditures That Are Financed') is split off ('New Measure Capital Expenditures That Are Financed').  The rest is paid up front ('New Measure Capital Expenditures That Are Not Financed').  The financed share is repaid in equal yearly payments ('Annual Financing Repayment for Newly Purchased Measure Equipment') using a capital recovery factor ('Capital Recovery Factor for Financed Measure Equipment') built from the industry's financing interest rate ('BCoISC Financing Interest Rate by Industry', the pretax cost of debt) and the repayment period for financed industry capital ('RPfFISCC Repayment Period for Financed Industry Sector Capital Costs', using the "other processes" row as the generic industry repayment period, as the industrial carbon capture financing does).  The repayments of past years' purchases continue until their repayment period ends ('Financing Repayments for Measure Equipment').
* **Operating and maintenance cost.**  Each year, the deployed measures that are still in service incur operating and maintenance costs ('Waste Heat Measure OM Expenditures', 'Process Efficiency Measure OM Expenditures', and the total 'Measure OM Expenditures', which also includes the operating cost of converted CHP).
* **Subsidies.**  The capital subsidy paid is the new capital spending times the subsidy share ('Waste Heat Measure Capital Subsidy Amount Paid' and 'Process Efficiency Measure Capital Subsidy Amount Paid').  The performance subsidy paid is the energy saved this year ('Waste Heat Measure Energy Savings This Year' and 'Process Efficiency Measure Energy Savings This Year', the deployed potential times the energy it acts on) times the subsidy per unit ('Waste Heat Measure Performance Subsidy Amount Paid' and 'Process Efficiency Measure Performance Subsidy Amount Paid').  The capital and performance subsidies for industrial CHP conversion are counted in the same totals ('Measure Capital Subsidy Amount Paid' and 'Measure Performance Subsidy Amount Paid').  Both are paid by the government to industry, and both count in the change in government cash flow.  The government funds them according to the weights in 'GRA for Industry Efficiency Measure Subsidies' (in the U.S. data, entirely by deficit spending).
* **Energy savings.**  The measures' effect on fuel and electricity spending needs no separate calculation: lower energy use flows through the fuel cost calculation as for any other change in industrial energy use.

Measure capital spending and operating and maintenance cost are counted in the industry sector's capital and O&M spending ('Industry Sector Change in Capital and OM Spending'), which is revenue to the nonenergy industries that supply them.  The operating and maintenance cost is also counted in the change in miscellaneous expenditures by industry.  The financing repayments are counted in the change in miscellaneous expenditures by industry and as revenue to the financial sector (ISIC 64T66).  The unfinanced capital spending, the repayments and the operating costs also enter the expenditure change that the Industry sector passes through to buyers.

<!-- SCREENSHOT NEEDED: View "Industry - Cash Flow" in EPS.mdl 5.0.0, showing 'New Measure Capital Expenditures', 'New Measure Capital Expenditures That Are Financed', 'Capital Recovery Factor for Financed Measure Equipment', 'Annual Financing Repayment for Newly Purchased Measure Equipment', 'Financing Repayments for Measure Equipment', 'Measure OM Expenditures', 'Measure Capital Subsidy Amount Paid', 'Measure Performance Subsidy Amount Paid'. Suggested filename: industry-efficiency-measures-MeasureCashFlows.png -->

The cost of new equipment that the industry buys to replace retired equipment, or to meet an efficiency standard, is a separate cash flow ('New Industrial Equipment Capital Cost', compared with its BAU twin).  It is described with the fuel choice calculation.

## Input Data

The following input data folders are used on this page (under `InputData/indst/` unless stated otherwise):

| Folder | Variable | Source in the U.S. EPS |
| --- | --- | --- |
| BPFUbIP | Fuel use shares by industrial process, with fallback shares | EIA MECS 2022 Table 5.2; EIA AEO 2023 special table (agriculture, mining, biomass); Madeddu et al. 2020; Deshpande et al. 2026 |
| PIFURfE | Fuel use reduction when electrified | EIA MECS Table 5.2; U.S. DOE furnace, boiler and turbine efficiency pages; Arpagaus et al. (2018); other references on the workbook's tab |
| IESD | Equipment retirement curves (by age and cumulative preexisting); decision window | EIA Form 860 (2023 data); Erumban (2008) |
| BIISRP | Site-specific retirement schedules and switch | Global Energy Monitor, Global Iron and Steel Tracker (Sept. 2025) |
| IFTQfEERP | Fuels qualifying for early retirement | no source needed (assumption) |
| BIEEI, IEMUEF, SYIEUEFbIPaF | Baseline efficiency improvement; minimum unit energy factors; start-year unit energy factors | EIA AEO Industrial Demand Module assumptions; Arpagaus et al. (2018); Agora Industry; U.S. DOE |
| EoIEPwEEI | Equipment price elasticity with respect to efficiency | U.S. DOE technical support documents; European Commission ecodesign studies |
| PEaWHRP | Waste heat and process efficiency measure potentials, costs, lifetimes, BAU deployed share | Kermeli et al. 2022; Bianchi et al.; DOE and EPRI cost sources |
| PAC | Payback acceptance curve | Anderson and Newell 2004; Muthulingam et al. 2013 |
| MCL | Cost-level multipliers and shares | Energy Innovation assumption |
| SoCEMDSiaY | Annual start rate for cost-effective measure deployment | no source needed (assumption) |
| PoONEUTiMEbIC | Mobile share of other nonprocess equipment energy | Global Change Analysis Model (JGCRI) outputs |
| ctrl-settings/MRV | Model Run Vintage list | model structure |
| ctrl-settings/GRA (GRA-indsteffmeasures) | Government funding of measure subsidies | model structure |

---
*This page was last updated in version 5.0.0.*
