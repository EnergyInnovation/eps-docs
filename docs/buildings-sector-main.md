---
title: Buildings Sector (main)
---
## General Notes

On this sheet, we calculate energy use and direct emissions from buildings and appliances.  Buildings come in four types: urban residential, rural residential, commercial, and data centers.  Everything on this page is calculated separately for each building type unless stated otherwise.  Data centers are described in their own section below.  Rather than consider *number* of buildings, we break each building type down into six energy-using or energy-related components:

* heating
* cooling and ventilation
* envelope
* lighting
* appliances
* other energy-using components

Except for the "envelope" component, energy use is tracked on a BTU basis and is modified by various policies, such as efficiency standards, accelerated retrofitting, and component electrification.  Envelope is used as a multiplier that affects the energy use of the "heating" and "cooling and ventilation" components.  In the BAU case, this multiplier is 1.  It can be improved via policies to represent improvement in the thermal insulation of buildings.  After this process, the envelope number is multiplied by the "heating" and "cooling and ventilation" energy use figures to reduce their energy use if there were any envelope improvements.  Thus, improvements for "heating" and "cooling and ventilation" components in this model refer specifically to the mechanical systems providing these services, and improvements resulting from improved insulation, windows, doors, etc. are handled via the envelope component.  Users should keep this in mind when setting policy levers for each component type.

Note that water heaters, which are categorized as part of a building's "heating" systems in some data sources, are treated as part of the "appliances" component category in this model because water heater energy use should not be significantly affected by building envelope.

## Data Centers

The EPS treats data centers as a fourth building type. They have the same six components, the same fuels, and the same calculations as the other building types, and their electricity use is added to the buildings sector's electricity demand. Three things are specific to data centers: where their BAU energy use comes from, where their on-site generation comes from, and which policies reach them.

<!-- SCREENSHOT NEEDED: View "Buildings - Main" in EPS.mdl 5.0.0, showing 'DCLGA Data Center Load Growth Assumption', the three 'BDCL BAU Data Center Load' scenario variables, 'BAU Data Center Load', 'BAU Components Energy Use Including Data Centers' and the three 'BDCBtMC' capacity scenario variables feeding 'BAU Distributed Electricity Source Capacity Including Data Centers'. Suggested filename: buildings-sector-main-DataCenters.png -->

### BAU Energy Use

For urban residential, rural residential, and commercial buildings, BAU energy use by fuel and component comes from the input data variable 'BCEU BAU Components Energy Use'. Data centers are not in that variable. Instead, 'BAU Components Energy Use Including Data Centers' takes 'BCEU BAU Components Energy Use' for the three non-data-center building types, and for data centers it sets every fuel to zero except electricity. Data center electricity use in each component equals 'BAU Data Center Load' (in megawatt-hours) converted to BTU.

'BAU Data Center Load' is chosen from three scenarios, 'BDCL BAU Data Center Load Low', 'Mid' and 'High', by the control setting 'DCLGA Data Center Load Growth Assumption'. A setting of 0 selects the mid scenario, 1 selects the low scenario, and any other value selects the high scenario. The default is 0 (mid). The setting is meant to be chosen once for a region and then left alone. Data center energy use in the start year ('SYCEU Start Year Components Energy Use') is a fixed input equal to the scenarios' start-year load, which is the same in all three scenarios in the U.S. input data, so it does not change with the setting. Each scenario gives load for each of the six components. In the U.S. input data, only two are nonzero: facility load (cooling, ventilation, and power distribution), which is booked on the 'cooling and ventilation' component, and information technology (IT) load, which is booked on the 'other component' component.

In the U.S. EPS, the scenarios are built from EPRI's *Powering Intelligence 2026* data center projections through 2030. After 2030, the low scenario follows EIA's Annual Energy Outlook 2026 (data center servers, Alternative Electricity and Transportation case), and the mid and high scenarios follow Evolved Energy Research's 2024 U.S. Annual Decarbonization Perspective. Historic demand comes from the International Energy Agency's *Key Questions on Energy and AI* (2026). The split between facility and IT load follows a power usage effectiveness path in the input workbook. The commercial building input data ('BCEU') has the estimated data center load removed, so data center electricity is not counted twice. <!-- TODO: verify: sources are taken from the About tab of bldgs/BDCL (read from file); the figures behind them were not checked against the primary publications -->

Because data centers are an ordinary building type, their energy use responds to the policy levers and price effects that reach them (see below). Data center load is therefore not necessarily the same in the BAU and policy cases.

### Behind-the-Meter Generation

On-site electricity generation at data centers, such as gas turbines run behind the meter, is part of the distributed generation calculations described later on this page. 'BAU Distributed Electricity Source Capacity Including Data Centers' takes the input 'BDESC BAU Distributed Electricity Source Capacity' for the three non-data-center building types. For data centers, it picks one of 'BDCBtMC BAU Data Center Behind the Meter Capacity Low', 'Mid' or 'High' using the same 'DCLGA' setting, so the generation assumption always matches the load scenario. In the U.S. input data, behind-the-meter capacity at data centers is natural gas combined cycle capacity, sized to serve 25% of the growth in data center load since 2025 and held flat after 2035. The 25% share rests on S&P Global Market Intelligence's estimate that behind-the-meter resources will serve about one quarter of new data center demand by 2030, with corroboration from a Rabobank report (both as cited in the input workbook's About tab). <!-- TODO: verify: S&P Global and Rabobank statements are quoted from the bldgs/BDESC About tab only; the documents were not opened -->

### Which Policies and Effects Reach Data Centers

* The efficiency standard, fuel shifting, retrofitting, distributed solar subsidy, non-BAU distributed solar, and distributed solar capacity requirement levers all have a value for data centers, set to zero by default. See the sections below.
* Improved labeling and contractor education and training do not apply to data centers: the model equations set their percentage improvement to zero for data centers. The rebate program does not apply either: data centers keep their BAU quality-level shares and the rebate payment for them is zero.
* The distributed solar carve-out assigns no new capacity to data centers: the model splits the carve-out's extra installations among the three non-data-center building types only. The distributed solar capacity requirement is set separately for each building type, but each type's requirement is capped at its maximum distributed solar capacity ('MDSC Maximum Distributed Solar Capacity'), which is zero for data centers in the U.S. input data, so in the U.S. it adds no data center capacity either.
* The response of energy use to energy prices applies to data centers. In the U.S. input data, the behavioral elasticity of service demand ('EoBSDwEC') is zero for data centers, and the equipment-choice elasticity ('EoCEDwEC') is small. See the fuel price sections below. Data centers pay the commercial price for fuels other than electricity. For electricity they pay the commercial price plus a data center price difference, described on the [Electricity Sector (rates)](electricity-sector-rates) page.
* In the U.S. input data, BAU spending on data center building components ('BASoBC') is zero, because no source was found. Policies aimed at data centers therefore change their energy use but not their equipment spending. See the [Buildings Sector (cash flow)](buildings-sector-cash) page.
* In the U.S. input data, the retrofit program has no effect on data centers, because their retrofit energy savings ('BRESaC') are zero. Their retrofit cost per unit of energy saved copies the commercial value so that the variable is defined.
* The hourly shape of data center demand comes from its own load factors ('Adjusted Load Factors for Data Centers'), set separately for each component. See the [Electricity Sector (main)](electricity-sector-main) page.

## Estimating BAU New Components Energy Use

Our source data include projections for energy use, disaggregated by fuel type and by component.  However, the source data do not specify what fraction of that energy use in each year is from new building components (i.e. those that entered service in the current model year, whether for use in new buildings or to replace old components in existing buildings).  Most of the policies in the Buildings Sector affect newly sold components, so it is necessary to estimate the fraction of energy use each year that is due to these components.  This estimate is handled via the following structure, which starts from 'BAU Components Energy Use Including Data Centers' and multiplies it by the input 'SoCEUtiNTY Share of Components Energy Use that is New This Year':

<!-- TODO: screenshot may need replacement — the view now starts from 'BAU Components Energy Use Including Data Centers' and 'BAU Data Center Load' -->
![estimating BAU new components' energy use](/img/buildings-sector-main-EstNewComponents.png)

The input data variable 'Share of Components Energy Use that is New This Year' is based on the average lifetime of each component and adjusted during calibration to ensure there are no sharp discontinuities in energy use during the model run. 

## Policy Effects for New Components

<a id="eff-stds"></a>

### Efficiency Standards and R&D

The following structure implements the energy efficiency standards and energy efficiency R&D policies for building components:

![efficiency standards and energy efficiency R&D policies](/img/buildings-sector-main-Efficiency.png)

The implementation of these policies is straightforward, as the user settings of these policy levers explicitly define their effects.  We conservatively assume that newly sold building components just meet the reduction in energy use required by the standard.  The R&D policies are defined to be additional R&D beyond any that may be needed to satisfy requirements of other policies, such as R&D by building component manufacturers done in order to meet efficiency standards.

The efficiency standard lever, 'Reduction in E Use Allowed by Component Eff Std', has a setting for each component and each building type, including data centers. A standard on the "envelope" component works through the envelope multiplier described above: it lowers the heating and cooling energy of new components, and the envelope's own spending is tracked on the [Buildings Sector (cash flow)](buildings-sector-cash) page.

<a id="device-labeling"></a>

<a id="contractor-ed"></a>

### Improved Labeling and Contractor Education and Training

The following structure implements two Boolean policies (i.e., policies that can only be set to "on" or "off" rather than set to a range of different values): improved device labeling and improved contractor education and training.  Both policies act on the three non-data-center building types only; for data centers the percentage improvement is zero ('Percentage Eff Improvement due to Improved Labeling' and 'Percentage Eff Improvement due to Contractor Edu and Training', which feed 'New Components Potential Energy Use after Labeling and Training').

<!-- TODO: screenshot may need replacement — 'Percentage Eff Improvement due to Improved Labeling' and 'Percentage Eff Improvement due to Contractor Edu and Training' now carry a separate data center equation set to zero -->
![improved device labeling and contractor education and training policies](/img/buildings-sector-main-LabelingTraining.png)

Energy efficiency labeling reduces the energy use of specific types of devices- appliances, heating equipment (i.e. central air furnace), and cooling / ventilation equipment (e.g. air conditioning units).  Contractor education and training improves the performance of building envelope components, reducing energy spent on heating and cooling.  In both cases, these are Boolean policies because specific labeling interventions and specific training programs were studied in our input data sources; it does not make sense to allow a user to implement a fraction of a labeling program or a fraction of a training program.

<a id="rebate"></a>

### Rebate Policy and Component Quality Levels

The EPS supports multiple quality levels for building components.  For the U.S. version of the simulator, there are only two quality levels: standard-compliant and rebate-qualifying.  The structure that handles these quality levels, as well as the rebate policy, is shown in the following screenshot.  The rebate program does not change the quality mix for data centers, which always keep their BAU shares ('BFoCSbQL BAU Fraction of Components Sold by Quality Level'):

<!-- TODO: screenshot may need replacement — 'Fraction New Components by Quality Level' now has a separate data center equation that ignores the rebate program -->
![rebate policy and component quality levels](/img/buildings-sector-main-QualLevels.png)

When the rebate policy is disabled, "Fraction New Components by Quality Level" and "BAU Fraction of Components Sold by Quality Level" are the same, so there is no "Perc Change in Energy Use Due to Quality Level Shifting."  When the rebate policy is enabled, specific market share changes by quality level occur, causing more components of higher quality levels and fewer components of low quality levels to be sold each year.  The differences in energy use (to provide the same building services) are taken in as input data ('PEUDfSbQL Perc E Use Difference from Std by Quality Level') and typically relate to how the quality levels were defined.  In the U.S. dataset, we use standard-compliant components vs. Energy Star components to define our categories and set our energy use differences by quality level, due in part to the availability of data regarding Energy Star market shares and energy use.

The rebate program is a Boolean lever because only rebates of particular magnitudes have been studied in the literature.  Typical rebate values represented by this lever are $50-100 for a clothes washer and $25-50 for a dishwasher or refrigerator.

### Effect of Fuel Price on New Component Efficiency

In response to higher fuel prices, individuals sometimes choose to buy more efficient components and manufacturers may choose to offer more efficient components for sale.  Conversely, if fuel becomes cheaper, components with lower efficiencies are more likely to be purchased.  The following structure handles this effect:

![fuel price effect on new building components](/img/buildings-sector-main-FuelPriceEffects.png)

The energy use of new components is compared with the energy use of that same set of components after application of those policies that reduce the energy use of new components (such as efficiency standards, contractor training, etc.) to determine the "Perc Change in New Component Energy Use per Unit Floor Area."  We don't actually work in terms of floor area -- this term is simply a way to express the fact that the components being compared provide services to the same set of buildings in the BAU and non-BAU cases, and we're capturing specifically the policy-caused energy efficiency improvements.

In the next step, we combine this change in energy use with the difference in fuel cost (disaggregated by fuel), which may be driven by other policies (such as a carbon tax or fuel taxes), most of which are handled on the [Fuels page](fuels).  This gives us a percentage change in cost to provide services to a given building area, disaggregated by component and by fuel type.  We apply an elasticity of new component energy demand with respect to energy cost in constant-elasticity form (the ratio of policy to BAU energy cost is raised to the power of the elasticity) to convert this into a percentage change in the energy efficiency of newly sold components.  For small cost changes this closely matches multiplying the percentage change in cost by the elasticity, but it gives diminishing responses to large price changes, such as those driven by a high carbon tax.  This percentage change is multiplied by the total energy use from the most recent prior calculation ("New Components Potential Energy Use after Quality Level Shifts") to give the potential energy use after price-efficiency feedbacks.  For electricity, residential and commercial buildings are charged the price of their own customer group, and data centers are charged the commercial price plus a data-center difference (see the [Electricity Sector (rates)](electricity-sector-rates) page).

The fuel costs used here are 'Buildings Fuel Cost per Unit Energy' (policy case) and 'BAU Buildings Fuel Cost per Unit Energy', each by fuel and building type. Each is the sector's pretax fuel cost plus the taxes or subsidies on that fuel in that building type ('Buildings Fuel Other Tax or Subsidy Amount per Unit Energy' and its BAU twin, plus any carbon tax), and never less than zero. Data centers use the commercial sector's pretax cost and fuel taxes for every fuel, and add the data center difference for electricity. 'Perc Change in Buildings Fuel Cost per Unit Energy' is the policy-case cost divided by the BAU cost, minus 1, so the change is measured against the BAU cost, as in the transportation sector. Where the BAU cost is zero, the change is zero.

<a id="component-elec"></a>

### Fuel Shifting

A policy is available to shift newly sold components from their BAU fuel types to another fuel type, as shown below. This is typically used to represent electrification, but users can specify shifting to a different fuel source using the input data variable 'Recipient Buildings Fuel Fractions.'

![building component electrification](/img/buildings-sector-main-Electrification.png)

The implementation of this policy is relatively straightforward, because the user directly specifies the percentage of new components to be shifted to electricity (or other fuel source).  The one complication is that we must make an adjustment to account for the fact that electricity is used more efficiently than other fuels on an energy unit basis (less heat losses, etc.).  The fuel used to generate the electricity, and associated efficiencies, are handled in the [Electricity Supply](electricity-sector-main) sector, not in the Buildings sector.  (We make a very similar adjustment in the [Transportation Sector](transportation-sector-main) and [Industry Sector](industry-ag-main) when implementing the other sector specific electrification policies.)

The lever 'Fraction of New Bldg Components Shifted to Other Fuels' has a setting for each component and building type, including data centers. The extra purchase cost of electrified equipment is tracked on the [Buildings Sector (cash flow)](buildings-sector-cash) page. The model has an incremental cost input only for the heating, appliances, and other components of the three non-data-center building types; every other combination, including all data center components, has an incremental cost of zero.

## Envelope Effects

At this stage, we are done applying policies and economic effects that alter the efficiency and fuel use of new building components.  The next step is to convert changes in envelope efficiency into changes in energy use, as envelope components do not themselves use energy.  As noted above, envelope is handled as a multiplier that starts at '1' in the BAU and can be reduced to less than '1' if any policies improving the performance of envelope components are enabled.  We multiply the envelope multiplier by energy use from the "heating" and "cooling and ventilation" component types to reflect the increased performance they get from envelope improvements relative to the BAU case in the current model year.  This is done inside a single variable, as shown in this screenshot:

![envelope effects](/img/buildings-sector-main-Envelope.png)

<a id="retrofitting"></a>

## Retrofitting Calculations

The retrofitting policy applies only to preexisting buildings.  We first determine the share of buildings that existed in the model start year that are surviving in each year of the model run, using the average building lifetime.  We then apply the user's selected policy setting for Share of Preexisting Buildings Subject to Retrofitting to Date to the share of surviving buildings. Finally, we apply a percentage reduction in energy consumption by component for a typical retrofit to the share of existing buildings subject to retrofitting. In the U.S., retrofits are set to reduce energy consumption for the heating and cooling end uses for residential and commercial buildings, and have no effect on data centers. The retrofit lever, 'Share of Preexisting Buildings Subject to Retrofitting', has a setting for each building type, including data centers. The surviving share falls linearly from 1 to 0 over the lifetime of the building's envelope component. The percentage reduction comes from the input 'BRESaC Percent Energy Savings from Retrofitting by Component'. The reduction is applied to the stock's energy use after price feedbacks (described below), so it removes energy use that would otherwise have been used.

The energy saved each year, and the money spent to save it, are the basis of the retrofit cost calculation on the [Buildings Sector (cash flow)](buildings-sector-cash) page.

<!-- TODO: P1 row 20 and N44: the BRESaC saving fractions depend on which end uses are counted in the denominator (residential leaves out 'Other Uses'; commercial leaves out computers, data center servers and 'Other Uses'), and the multifamily cost basis differs from the single-family one; prose and numbers change if the rule is settled -->
<!-- TODO: screenshot may need replacement — retrofit variables now feed 'Amount Spent on Retrofitting Buildings' on the cash flow view -->
![retrofitting calculations](/img/buildings-sector-main-Retrofitting.png)

## Finding Components Energy Use

After accounting for policy effects for newly sold components and applying the envelope modifier, we track the potential energy use for the entire stock of building components. We will add in the retrofitting effects later in the calculation flow. We add the energy use for newly sold components to last year's energy use, subtracting out the energy use from retiring components (calculated using the average lifetime of each building component). The relevant structure is shown below:

![tracking potential energy use differences](/img/buildings-sector-main-CumulDiff.png)

We next consider building occupants' behavioral responses to higher or lower energy prices.  We first determine the change in cost of the fuel that would be needed to run all components at "potential" - that is, before the influence of behavioral response to prices.  (This refers to changes in how buildings and appliances are used, not changes in what products are purchased.  Price-based changes in what products are purchased are handled by a different section of this page, discussed above.)  This is challenging, because the component electrification policy shifted a certain amount of energy use between fuel types (and our elasticities for building service demand with respect to energy cost are disaggregated by fuel type).  If we simply compare the BAU and policy cases when the component electrification policy is enabled, it would appear that more electricity was required and less other fuels were required to provide the same services, when what actually happened is that the quantity of services provided by components that use each fuel type has changed.

Accordingly, we construct a "Hypothetical BAU" case that considers what the energy use of components would have been in the BAU case if only the component electrification policy were to act upon that case.  First, we apply the electrification policy to the BAU New Components Energy Use, as shown in the following screenshot:

![electrification policy in the hypothetical BAU case](/img/buildings-sector-main-HypoElec.png)

Next, we apply envelope effects, and then we track the hypothetical energy use for the entire building stock in a manner analogous to that which we did for the Policy case, as shown in the following screenshot:

![hypothetical BAU case](/img/buildings-sector-main-HypoCumulDiff.png)

We multiply the hypothetical energy use by the BAU cost of fuels in the buildings sector (by fuel) to get the amount spent on fuels in the hypothetical BAU case.  We also calculate the amount spent on fuels in the policy case by multiplying the fuel use in the policy case by the fuel costs in the buildings sector in the policy case.  The following screenshot shows this portion of the model:

![spending on fuel in the policy and hypothetical BAU cases](/img/buildings-sector-main-CostsByCase.png)

We find the percentage change in fuel cost between these two cases.  Then we raise the ratio of policy to BAU energy cost of operating components to the power of the "Elasticity of Building Service Demand wrt Energy Cost" (the same constant-elasticity form as above) to obtain a percentage change in energy use by building components due to price-demand feedbacks.  This is different from the similar elasticity above, which applied only to new components, because that elasticity affects which types of components were purchased and installed.  This elasticity affects all components (not just new components), and effects are recalculated each year based on energy cost per unit area -- you do not "lock in" lower or higher energy use for the lifetime of a component that was just purchased.  See the next screenshot for the relevant structure:

![behavioral response to energy cost changes](/img/buildings-sector-main-BehavioralResponse.png)

Next, we subtract the reduction in energy use due to retrofitting (calculated above) from the components energy use.

![removing reduction in energy use due to retrofits](/img/buildings-sector-main-RemoveRetrofitEnergy.png)

After the adjustments above, we have to apply a correction factor to account for the fact that input data in bldgs/BCEU may not be perfectly in sync with input component lifetime data in bldgs/CL. We find the correction factor within Vensim based on the values in BCEU compared to the calculated BAU version of energy use for building stock (for data centers, the input energy use is the data center load from bldgs/BDCL, as in 'BAU Components Energy Use Including Data Centers'), as shown below:

<!-- TODO: screenshot may need replacement — 'BAU Correction for Difference in Input vs Calculated BAU Components Energy Use' now reads 'BAU Components Energy Use Including Data Centers' -->
![calculating BAU energy use correction factor](/img/buildings-sector-main-CorrectionFactor.png)

We also apply the correction factor to the policy driven percent change in components energy use, then adjust total energy use for the calculated policy-driven and BAU corrections. 

![applying energy use correction factor](/img/buildings-sector-main-ApplyingCorrection.png)

Finally, we adjust energy use for the 'Exogenous GDP Adjustment,' which is not used in the U.S. model. This feature can be used to adjust energy and service demand for the COVID-19 induced recession or other economic shocks that are not reflected in collected input data. Because the U.S. EPS input data already reflects COVID-19, the U.S. model does not rely on this feature. It is in use in certain international EPS models. This adjustment is applied only after the correction factor to avoid interfering with the correction factor calculations.

![exogenous GDP adjustment](/img/buildings-sector-main-GDPAdj.png)

## Distributed Solar PV Calculations

The model factors in the amount of distributed electricity generation capacity from a variety of sources on-site at buildings.  In the U.S. EPS, most of this capacity is solar PV on homes and businesses, and behind-the-meter natural gas generation at data centers.  The structure also includes four policies that allow the user to increase the amount of distributed solar PV capacity beyond the BAU case.  All of these calculations are done by building type, so data centers have their own capacity.

First, we read in data on the projected BAU capacity of distributed generation sources over the model run ('BDESC BAU Distributed Electricity Source Capacity' for residential and commercial buildings, and the data center scenario inputs described above for data centers). We calculate the increase in distributed capacity in the BAU by looking at the year-over-year change from inputs.  We assume retirements of distributed capacity are not significant during the model run timeframe, as they are dominated by solar, which consists mostly of relatively recent equipment. We also read in input data on the maximum distributed solar capacity of each building type ('MDSC Maximum Distributed Solar Capacity'). BAU solar capacity is limited to this maximum, which prevents downstream errors from inputs that exceed the physical potential.  The following screenshot shows this structure:

<!-- TODO: screenshot may need replacement — 'BAU Distributed Electricity Source Capacity Including Data Centers' now feeds 'BAU Distributed Electricity Source Capacity' -->
![BAU distributed electricity capacity](/img/buildings-sector-main-DistBAUTracking.png)

<a id="distributed-solar-subsidy"></a>

The first policy that can impact distributed generation is a boolean that, if turned on, causes the model to read in a non-BAU projection of distributed generation capacity ('CiDESCTY Change in Distributed Electricity Source Capacity This Year', which is zero for data centers in the U.S. input data). This enables the user to easily implement projections from other sources. The second policy to influence distributed generation is a subsidy for distributed solar. The model calculates the effect such a subsidy using an elasticity of distributed solar deployment with respect to subsidy price, which modifies the BAU increase in distributed solar capacity. In this deployment calculation, the additional subsidy lever is treated as a share of the distributed solar costs that are not subsidized in the BAU, hence the inclusion of the BAU percent subsidy variable here. The payment calculation on the [Buildings Sector (cash flow)](buildings-sector-cash) page instead adds the lever to the BAU share directly.

![effect of subsidy and nonBAU policy on distributed capacity](/img/buildings-sector-main-DistnonBAUandElasticity.png)

The third policy that can impact distributed generation is a policy specifying a minimum cumulative installed capacity to exist in a given year. For example, this policy could reflect a region's binding target of X GW of rooftop solar be installed by 2030. The increase in new installations needed to meet the capacity requirement is added to the prior year's total installed capacity to determine the total capacity required.  The requirement is set separately for each building type ('Min Required Rooftop Solar Capacity'), and each type's requirement is capped at its maximum distributed solar capacity ('MDSC Maximum Distributed Solar Capacity').

![effect of minimum capacity policy on distributed capacity](/img/buildings-sector-main-DistMinimumCapacity.png)

<a id="solar-carve-out"></a>

The total installations required to meet the capacity requirement in the last step are used to deteremine how much additional solar, if any, is required this year by the fourth and final distributed generation policy: a carve-out policy requiring a minimum share of all electricity generation to come from distributed solar in a year.

To calculate the effects of the distributed solar carve-out policy, we multiply the total electricity demand (with a one-year delay to avoid circularity) by the minimum allowable fraction of electricity to come from distributed solar PV to find the quantity of distributed solar PV output we require in the current year.

![minimum required output from distributed solar](/img/buildings-sector-main-MinOutputFromDistSolar.png)

We convert this minimum output to capacity using rooftop solar capacity factors for each electricity timeslice.

![effect of the carve-out on distributed PV deployment](/img/buildings-sector-main-CarveOutEffect.png)

The distributed solar installations required by the capacity minimum are subtracted from the installations required by the carve-out, yielding any incremental builds required to meet the carve out.  These incremental builds are assigned to the non-data-center building types in proportion to each type's remaining potential solar capacity ('Distributed Solar Capacity Caused by Capacity Requirement This Year', which despite its name holds the carve-out builds); data centers are assigned none.

<!-- TODO: verify: the comment on 'Distributed Solar Capacity Caused by Capacity Requirement This Year' says the capacity is assigned in proportion to the solar capacity each type already has, but the equation uses 'Remaining Potential Solar Capacity by Building Type'; prose follows the equation -->

![comparing minimum builds of distributed PV](/img/buildings-sector-main-MinimaComparison.png)

Finally, we compare the builds required under each of the three cases. 

First, if the non-BAU distributed solar capacity boolean is turned on, the model ignores the capacity minimum and carve-out policies' effects. We do this because if the user is using exogenous capacity projections, these policies are likely superfluous and can cause confusion around results.

Second, if the non-BAU distributed solar capacity boolean is turned off, the model compares the new installations driven by the BAU and any subsidies vs. the new installations needed to meet the capacity requirement and carve out. This makes the subsidy policy non-additive to the other two, as a subsidy would more often be used to make a solar mandate affordable for consumers rather than to surpass the ambition of the target itself.

![determining distributed generation caused by policies](/img/buildings-sector-main-DistSolarSumming.png)

The model then calculates a cumulative total amount of distributed generation deployed due to policies.

![cumulative total distributed capacity caused by policies](/img/buildings-sector-main-CumulCapCausedByPolicies.png)

We sum the total capacity in the BAU case with the distributed solar PV capacity caused by policies to find the total distributed capacity (of each power source) in the policy case.  For sources other than solar PV, policy-case capacity equals BAU capacity.  We subtract out the BAU electricity source capacity (of each source) and multiply by the distributed source capacity factor to convert the change in capacity to a change in output.  Note that although these calculations could be simpler if we only wanted to obtain the change in output from distributed solar, we use the variables "Distributed Electricity Source Capacity" and "Change in Output from Distributed Sources" as outputs (e.g. on the "Web Application Support Variables" tab) and as inputs on the "Electricty Supply - Main" tab, so we need to calculate them explicitly, as shown below:

<!-- TODO: screenshot may need replacement — 'Distributed Electricity Source Capacity' now reads 'BAU Distributed Electricity Source Capacity Including Data Centers' for non-solar sources -->
![distributed capacity and change in distributed capacity](/img/buildings-sector-main-DistCap.png)

The electricity that distributed capacity actually supplies is calculated hour by hour, separately for each building type, in 'Hourly Output from Distributed Electricity Capacity by Building Type' (and its BAU twin). For each source, hourly output is the capacity multiplied by an hourly expected capacity factor for that electricity timeslice and hour (the start-year seasonal factors for distributed sources, 'SYSHECF'). For solar PV, output in each hour cannot exceed the electricity demand of the same building type in that hour ('Buildings Sector Electricity Demand by Hour'), so on-site solar never supplies more than the building type uses at that moment, and the model has no exports from distributed solar. Other sources, such as behind-the-meter gas, are not capped. The grid then sees the building demand net of this output, as described on the [Electricity Sector (main)](electricity-sector-main) page.

When we calculate how much a building type pays for electricity, we subtract the annual output of on-site sources that have no fuel cost (solar PV, solar thermal, onshore and offshore wind, hydro, and geothermal) from its electricity use, because households and businesses do not pay the utility for power they generate themselves. Output from sources that burn fuel, such as behind-the-meter gas, is not subtracted, so the building type pays the electricity rate for that output. The model does not compute the gas burned or its cost: the gas is not in building or electricity sector fuel use, although its emissions are counted. See the [Buildings Sector (cash flow)](buildings-sector-cash) page.

<!-- TODO: G19 (settled: confirmed in equations; Dan decides the design): no natural gas use or gas cost is computed for behind-the-meter gas output. The output is netted from the hourly grid load ('Total Electricity Demand by Hour before Net Imports', 'Electricity Demand by Hour by Customer Group') and its emissions are counted, but the building type is billed for it as grid electricity ('Building Components Energy Use Excluding Zero Cost Distributed Fuel Use', 'Electricity Billed by Customer Group'), and the gas burned is missing from natural gas demand and primary energy. Measured on 9858f25e (R3-measurements-dec.md), U.S. default run, data centers only, in 2030, 2040 and 2050: 90, 128 and 128 TWh of output; 0.64, 0.90 and 0.88 quads of gas not counted; $7.7, $10.8 and $10.5 billion billed at the grid rate. A model comment hints that retail billing is a deliberate stand-in for fuel cost. Prose changes once the design is decided. -->

## Outputs

To get total electricity demand from the Buildings sector, we separate out electricity from other fuels and convert the units to MWh.  This includes data center electricity use. We then convert annual demand to hourly demand for each building type, using the hourly load factors for residential buildings, commercial buildings, and data centers ('Buildings Sector Electricity Demand by Hour' and its BAU twin). The web app outputs report data center electricity use ('Output Data Center Electricity Use', in the policy case) and the rest of the sector's electricity use ('Output Buildings Sector Electricity Use Excluding Data Centers') separately, along with hourly demand for residential buildings, commercial buildings and data centers ('Output Residential Building Electricity Demand by Hour and Component', 'Output Commercial Building Electricity Demand by Hour and Component' and 'Output Data Center Electricity Demand by Hour') and the same demand on the net peak summer and winter days.

<!-- TODO: screenshot may need replacement — the view now includes the hourly demand variables for the data center building type -->
![net electricity demand from the Buildings Sector](/img/buildings-sector-main-NetElecDemand.png)

Lastly, we calculate pollutant emissions from the Buildings Sector.  We multiply the energy use for building components (summed across components) by the emissions indices for each pollutant and for each fuel type, to obtain the direct pollutant emissions from building components.  We also calculate emissions from on-site distributed electricity sources, such as behind-the-meter natural gas generation, by multiplying their annual output by each source's pollutant emissions intensity per MWh (the fuel emissions intensity times the average heat rate for that source), allocated to building types by each type's share of that source's annual output ('Share of Distributed Electricity Emissions by Building Type').  Direct and distributed-source emissions are summed to give buildings sector pollutant emissions, and we also sum emissions across building types in a separate output variable, for ease of reporting total pollutants from this sector, when this is desired by the user.  These steps are shown in the following screenshot:

<!-- TODO: P2 known leak (BAU buildings distributed-generation emissions): 'BAU Buildings Sector Pollutant Emissions' adds 'Distributed Electricity Sources Buildings Pollutant Emissions', which is built from policy-case output and emissions intensities, so BAU emissions can move when policy levers change; prose changes if the fix merges -->
<!-- TODO: screenshot may need replacement — 'Share of Distributed Electricity Emissions by Building Type' now divides each type's annual output by total annual output, and data centers are a fourth building type -->

![outputs from Buildings Sector - Main](/img/buildings-sector-main-Outputs.png)

---
*This page was last updated in version 5.0.0.*
