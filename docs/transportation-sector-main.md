---
title: Transportation Sector (main)
---
## General Notes

The main sheet of the Transportation sector works in terms of several quantities, the most important of which are cargo-distance transported, number of vehicles, and amounts of fuel consumed. There are two types of "cargo" in the Energy Policy Simulator (EPS): passengers and freight. Thus, "cargo-distance" refers to passenger-miles and freight ton-miles transported.

### Vehicle Types

The U.S. model divides vehicles into 11 non-overlapping categories based on the type of cargo they typically carry (passengers or freight) and the basic type of vehicle involved (light-duty road vehicles, heavy-duty road vehicles, aircraft, rail, ships, and motorbikes). Below are the specific meaning of each of the 11 categories. Categories may vary slightly between different EPS regions (for example, the India EPS represents two-wheelers and three-wheelers).

* Passenger LDVs = most light-duty road vehicles (such as cars and SUVs)
* Freight LDVs = light and medium commercial trucks
* Passenger HDVs = buses (including school, transit, and intercity buses)
* Freight HDVs = all other heavy road vehicles (mostly freight trucks)
* Passenger aircraft = commercial passenger flights (not general aviation)
* Freight aircraft = all other commercial flights (not general aviation)
* Passenger rail = intercity, transit, and commuter rail
* Freight rail = all other rail
* Passenger ships = recreational boats (not commercial passenger ferries)
* Freight ships = cargo ships
* Passenger motorbikes = registered motorcycles

This includes the vast majority of vehicle energy use and emissions. Excluded vehicle types include general aviation aircraft, military vehicles, passenger ferry boats, non-truck construction vehicles, non-truck agricultural vehicles, and small electric craft such as scooters and golf carts. (Note that in most non-U.S. adaptations of the Energy Policy Simulator (EPS), the "Passenger ships" category is used to represent passenger ferries, and recreational boats are excluded.) Some of the emissions from excluded vehicle types are tracked in the industry sector, such as emissions from construction vehicles.

### Vehicle Technologies

The model also tracks vehicle technology, grouping vehicles into several technology categories. The vehicle technology categories used in the EPS are:

* battery electric vehicle = electric, on-road vehicles that do not possess an internal combustion engine
* natural gas vehicle = on-road vehicles designed to burn natural gas, such as CNG or LNG
* gasoline vehicle = on-road vehicles designed to burn petroleum gasoline, biofuel gasoline, or a blend of the two (and cannot accept electricity from the electric grid)
* diesel vehicle = on-road vehicles designed to burn petroleum diesel, biodiesel, or a blend of the two (and cannot accept electricity from the electric grid)
* plug-in hybrid vehicle = on-road vehicles that possess both an internal combustion engine (for gasoline or diesel) and an electric motor, and which can be charged from the electric grid
* LPG vehicle = vehicles designed to burn propane, also known as liqufied petroleum gas (LPG)
* hydrogen vehicle = vehicles powered by a hydrogen fuel cell

Not every vehicle technology will be used for each vehicle type (for example, we do not track technologies such as plug-in hybrid rail that are not in use today or expected to be used in the future).

### Vehicle Stock, Vintages, Loading and Fuel Economy Units

The model tracks the number of vehicles of each vehicle type, cargo type and vehicle technology. Within each of these it also tracks vehicles by *vintage*, meaning the year the vehicle was bought. The 'Vehicle Vintage' subscript has one element for each model year; its list is read from input data, and in the U.S. model it runs from 1965 through 2050. Vehicles in the start year (the year before the first simulated year) are spread across past vintages using the input 'SYVSbV Start Year Vehicle Share by Vintage'. Vehicles bought in each simulated year join that year's vintage. Tracking vintages lets the model retire vehicles by age, and lets older vehicles have different fuel economy and different annual mileage than newer ones.

*Vehicle loading* is the average number of passengers (or tons of freight) that each vehicle carries. Cargo distance (passenger-miles or ton-miles) divided by loading gives *vehicle distance* (vehicle-miles). Fuel economy in the model is measured in vehicle-miles per BTU of energy, so fuel use is vehicle distance divided by fuel economy. A change in how many passengers or tons each vehicle carries therefore changes fuel use even when cargo distance does not change. The variable 'Output Fleet Avg Fuel Economy' converts fleet average fuel economy into the familiar units of each vehicle type (such as miles per gallon) for display.

## Calculating Cargo Distance Transported

The EPS begins by determining the demand for transportation services, which is measured in units of cargo-distance, separated by vehicle type. Start year transportation service demand in the BAU case is taken in as the product of several input data variables: start year vehicles by technology, average vehicle loading, and average annual distance traveled by vehicle type. This demand is then modified in successive years by the input data variable for 'BAU cargo distance transported relative to start year,' as shown in the following screenshot:

![cargo distance calculation](/img/transportation-sector-main-CargoDistCalc.png)

Cargo distance transported is then modified for macroeconomic feedbacks from the [Input-Output Model](io-model) (see the [Macroeconomic Feedbacks page](macro-feedbacks)), as shown in the screenshot below. We choose to modify freight travel by the weighted average percent change in industry's indirect and induced contribution to Gross Domestic Product. 

![transportation macroeconomic feedbacks](/img/transportation-sector-main-TranspMacroFeedback.png)

<a id="tdm"></a>

Next, we modify cargo distance transported by the Transportation Demand Management (TDM) policy lever, as shown in the screenshot below. TDM refers to a spectrum of different policies that generally attempt to reduce passenger usage of light-duty vehicles. These include improving public transit systems, zoning for higher density along transit corridors, zoning for mixed use neighborhoods and developments, building walking and biking paths, and congestion pricing and parking fees on light-duty vehicles. The effect is to decrease passenger usage of LDVs, aircraft, and motorbikes, while increasing passenger usage of HDVs (buses) and rail. The magnitudes of these effects are geography-specific and are customizable in the input data variable RTMF Recipient Transportation Mode Fractions.

TDM can also be applied to freight transport, which represents mode shifting and logistics. It decreases the freight ton-miles transported by HDVs (trucks) through better freight logistics and/or increases the freight ton-miles transported by rail.

![cargo distance adjustments for transportation demand management](/img/transportation-sector-main-CargoDistTDM.png)

We also calculate how policy-driven changes in the cost of driving affect the distance each vehicle travels. We determine the percent change in fuel cost per unit vehicle distance (for example, dollars of fuel per vehicle-mile) by calculating that cost in both the policy and the BAU scenarios.

The model structure for the fuel cost per unit vehicle distance in the policy scenario is shown in the screenshot below. The calculation for the BAU scenario mirrors this same structure, but using BAU versions of each variable. In both sets of calculations, we institute a one-year time delay to avoid circularity. For this reason, we need a value for the fuel economy of each vehicle type and technology in the start year. This value, 'Start Year Fleet Avg Fuel Economy', is calculated once at the start of the run from the start-year vehicles by vintage and the fuel economy of each vintage (see [Tracking Fleet Average Fuel Economy](#tracking-fleet-average-fuel-economy) below). We then combine last year's transportation sector fuel used with the cost of transportation fuels used by each technology to determine a weighted average fuel cost per unit energy by vehicle technology. We then divide that quantity by last year's fleet average fuel economy of each vehicle type and technology (in vehicle-miles per BTU) to determine the fuel cost per unit vehicle distance ('Fuel Cost per Unit Vehicle Dist'). Because fuel economy is already per vehicle-mile, no loading adjustment is needed at this step. In the first simulated year, last year's fuel used is estimated from start-year cargo distance, start-year loading and start-year fuel economy ('Est Start Year Transportation Sector Fuel Used').

<!-- TODO: screenshot may need replacement — the fuel cost structure now divides by fleet fuel economy in vehicle-miles per BTU and is named 'Fuel Cost per Unit Vehicle Dist' (was 'Fuel Cost per Unit Cargo Dist') -->
![fuel cost per unit cargo distance](/img/transportation-sector-main-FuelCostPerCargoDist.png)

For non-electricity transportation fuels, the fuel cost per unit energy is the same regardless of which type of vehicle uses it. Electricity is a special case: the price an EV owner effectively pays per unit of energy depends on whether they charge at a private (home or depot) charger or at a public charger, and public charging is generally more expensive per unit energy than private charging. The model therefore tracks an electricity fuel cost per unit energy by vehicle and cargo type, blending the underlying electricity price with a public-versus-private charging mix and a 'Ratio of Public Charging Costs to Private Charging Costs' input. In the U.S. model, public charging costs about 2.4 times as much as private charging per unit energy. For most vehicle types, the private-charging share is read in as input data. For passenger LDVs, the share is determined endogenously from a lookup against the BEV share of last year's passenger LDV fleet (sourced from a study of home charging access in the United States). The private share starts near 97% when BEVs are a negligible part of the fleet and falls to about one-third as the fleet approaches full electrification, reflecting that more EV drivers without home charging rely on public chargers. As a result, the effective electricity price for passenger LDVs moves toward the higher public rate as BEV adoption grows. The underlying electricity price for vehicle charging is itself built on the [Electricity Sector (rates)](electricity-sector-rates) page. By default, vehicle charging is billed at building rates: passenger cars charged at private chargers pay a mix that follows the home rate, and other charging follows the business rate.

<!-- TODO: verify whether the public/private ratio double counts the business-rate premium when the default pooling of vehicle charging with building customer groups is on; not traced (flagged by the electricity rates drafter, T12) -->

![EV public/private charging ratio](/img/transportation-sector-main-PublicPrivateCharging.png)

We compare this figure with its corresponding BAU variable to determine the percentage change in fuel cost per unit vehicle distance that is attributable to the policies. Thus, policies that increase fuel cost will tend to make driving more expensive, and policies that improve fuel economy will tend to make it less expensive. Literature on fuel economy improvements often discusses a "rebound effect," referring to the tendency to increase driving in response to the fuel savings that come from increased fuel efficiency. However, if increased fuel price is a driver of the increase in fuel economy, the "rebound" could be positive or negative, depending on whether the increased cost outweighs the increased efficiency, or vice versa. The 'Elasticity of Demand for Vehicle Use wrt Fuel Cost' is applied to the percentage change in fuel cost per unit vehicle distance in constant-elasticity form for each vehicle type, cargo type and technology. For small cost changes this is nearly identical to multiplying the percentage change by the elasticity, but for large cost changes it produces diminishing responses and cannot reduce vehicle use by more than 100%. The result ('Perc Change in Avg Annual Dist Traveled by Vehicle Type') is applied to the cargo distance after TDM effects. To do this, the model first splits the cargo distance across vehicle technologies in proportion to each technology's share of last year's mileage-weighted vehicles (a vehicle's weight falls as it ages; see [Tracking the Vehicle Fleet](#tracking-the-vehicle-fleet)), then applies each technology's own percent change to its share. The result is the cargo distance transported in the policy case:

<!-- TODO: screenshot may need replacement — the percent change is now computed per vehicle technology from fuel cost per unit vehicle distance, and the cargo distance is allocated by mileage-weighted vehicles -->
![percent change in fuel cost per unit cargo distance](/img/transportation-sector-main-PercChangeFuelCost.png)

The final cargo distance adjustment in the model structure is to account for the 'Exogenous GDP Adjustment,' which is not used in the U.S. model. This feature can be used to adjust energy and service demand for the COVID-19 induced recession or other economic shocks that are not reflected in collected input data. Because the U.S. EPS input data already reflects COVID-19, the U.S. model does not rely on this feature. It is in use in certain international EPS models. 

![exogenous GDP adjustment](/img/transportation-sector-main-ExogenousGDP.png)

<a id="vehicle-loading"></a>

## Splitting Travel Changes between Fleet Size, Use per Vehicle and Loading

When policy-case travel differs from BAU travel (because of TDM or macroeconomic feedbacks), the model must decide how the difference is met: by more or fewer vehicles, by driving each vehicle more or less, or, for some vehicle types, by changing how full vehicles are. A separate policy lever, 'Percent Increase in Average Vehicle Loading', changes how many passengers or tons each vehicle carries, which changes vehicle distance without changing cargo distance. The rebound effect from fuel cost changes is not part of this split: it changes the distance each vehicle travels directly (see [Calculating New Cargo Distance Transported](#calculating-new-cargo-distance-transported)).

<!-- SCREENSHOT NEEDED: View "Transportation - Main" in EPS.mdl 5.0.0, showing 'Travel Demand Ratio to BAU', 'Travel Demand Ratio from Mode Shifting', 'Vehicle Loading Multiplier', 'Maximum Loading Multiplier', 'Vehicle Distance Ratio to BAU', 'Fleet Size Ratio to BAU' and 'Vehicle Utilization Multiplier from Travel Change'. Suggested filename: transportation-sector-main-FleetSizeAndUse.png -->

### Travel Demand Ratios

'Travel Demand Ratio to BAU' is the cargo distance after mode shifting divided by BAU cargo distance. 'Travel Demand Ratio from Mode Shifting' is the cargo distance after mode shifting divided by the cargo distance after macroeconomic feedbacks, so it isolates the TDM effect.

### The Vehicle Loading Lever

The lever 'Percent Increase in Average Vehicle Loading' is set by cargo type and vehicle type. It follows the implementation schedule of the mode shifting (TDM) policy, which gives 'Percent Increase in Average Vehicle Loading This Year'. The 'Vehicle Loading Multiplier' is one plus that value, but never more than the 'Maximum Loading Multiplier'.

The maximum is set by how full vehicles already are. 'Maximum Vehicle Loading' is the start-year loading ('SYAVLo Start Year Average Vehicle Loading') divided by the input 'SYVUR Start Year Vehicle Utilization Rate', which is the start-year loading as a share of the practical maximum. 'BAU Vehicle Utilization Rate' is BAU loading divided by that maximum. 'Maximum Loading Multiplier' is the larger of one and the inverse of the BAU utilization rate. It is the factor by which loading could rise above BAU before vehicles are full. Where BAU loading already equals the maximum, the lever has no effect.

'Average Vehicle Loading after Policies' is BAU loading ('BAU Average Vehicle Loading') times the loading multiplier times 'Loading Multiplier from Absorbed Travel' (described below). Fuel use is calculated from this policy-case loading. 'Vehicle Distance Ratio to BAU' is the travel demand ratio divided by the loading multiplier, so a loading increase lowers vehicle distance. The policy-case loading feeds new cargo distance, new vehicle distance and fuel use, but not the vehicle choice cost per mile ('New Vehicle Cost per Mile' reads the input 'AVLo Average Vehicle Loading').

### How the Fleet and Use per Vehicle Respond

Two inputs say how much of a change in travel is met by a change in fleet size. 'EoFSwTD Elasticity of Fleet Size wrt Travel Demand' applies to changes from macroeconomic feedbacks, and 'EoFSwMS Elasticity of Fleet Size wrt Mode Shifting' applies to changes from mode shifting. For vehicle types not flagged in 'VAUL' (described below), the drop in vehicle distance from the loading lever is treated like mode shifting and is also split by 'EoFSwMS'. An elasticity of one means the fleet grows or shrinks one-for-one with travel and miles per vehicle stay at BAU levels. An elasticity of zero means the BAU fleet carries all of the change by being used more or less.

For vehicle types whose BAU fleet follows household ownership (see [Calculating Number of New Vehicles](#calculating-number-of-new-vehicles)), the macroeconomic fleet response comes from the ownership curve. 'Vehicles per Household Ratio to BAU' compares the curve at last year's policy-case GDP with the curve at BAU GDP (using 'Last Year GDP Ratio to BAU' and 'BAU GDP per Household'), and equals 1 when the macroeconomic feedback loops are disabled. For the other types, 'Fleet Size Ratio from Macroeconomic Feedback' is the travel change from macroeconomic feedbacks alone (cargo distance after macroeconomic feedbacks divided by BAU cargo distance, computed as 'Travel Demand Ratio to BAU' divided by 'Travel Demand Ratio from Mode Shifting'), raised to the 'EoFSwTD' elasticity.

'Use per Vehicle Multiplier at BAU Fleet Mix' is the change in use per vehicle that would remain if the fleet changed only by the amount these elasticities imply. Some vehicle types absorb extra travel as fuller vehicles instead of extra miles. These are flagged in the input 'VAUL Vehicle Absorbed Use as Loading'; in the U.S. they are buses, passenger rail and passenger aircraft, where new riders fill empty seats on trips that already run. For those types, the part of the change not met by the fleet goes into loading instead of miles, and 'Loading Multiplier from Absorbed Travel' carries this value. Absorbed travel and the loading lever share the same room: the absorbed loading can rise only to the maximum loading multiplier divided by the lever's 'Vehicle Loading Multiplier'. Travel beyond that point is met by more vehicles. For these types, a loading-lever change alone leaves use per vehicle unchanged, so the drop in vehicle distance falls on the fleet (adjusted by 'RUoMV', below). For all other types, 'Loading Multiplier from Absorbed Travel' is 1 and extra travel is extra miles for each vehicle.

<!-- TODO: P2 Q13 (settled, G54): P2 calls the ELSE branch of 'Use per Vehicle Multiplier at BAU Fleet Mix' dead. It is not: 'Fleet Size Ratio to BAU' reads the multiplier for every vehicle type with no VAUL test, so the branch is live for all types not flagged in VAUL. The prose above is right; Q13 should not be acted on. Open from G54: for buses, passenger rail and passenger aircraft the loading lever cuts the fleet only (use per vehicle unchanged); confirm that is intended. -->

'Fleet Size Ratio to BAU' then accounts for the fact that vehicles added or removed because of a travel change are not average vehicles. The input 'RUoMV Relative Use of Marginal Vehicles' says how much more (or less) distance a marginal vehicle carries than the average vehicle of its type. We divide the vehicle distance ratio by the use per vehicle multiplier to get the fleet change implied at the BAU fleet mix, and then divide that change (the ratio minus one) by the relative use of marginal vehicles. If a marginal vehicle carries twice as much as an average one, the fleet changes half as much. In the U.S. input data this input is above one only for buses, because mode-shifted riders board transit buses and coaches that carry far more passenger-miles than the category average (school buses make up most of the bus fleet and do not take these riders).

Finally, 'Vehicle Utilization Multiplier from Travel Change' is the vehicle distance ratio divided by the fleet size ratio and by the loading multiplier from absorbed travel. It multiplies the average annual distance each vehicle travels, as described in the next section. In the BAU case these multipliers do not apply.

## Calculating New Cargo Distance Transported

Next, we must determine the share of the cargo distance transported that is attributable to new vehicles, meaning those purchased in the current model year. (This includes vehicles purchased to replace older vehicles as well as vehicles purchased that do not replace older vehicles and thus increase the total fleet size.) The model finds this as a remainder. Vehicles that survive from last year (last year's vehicles across all vintages, less 'Retiring Vehicles') are assumed to carry the average annual distance per vehicle ('Average Annual Dist Traveled by Vehicle Type Weighted by Technology') times the policy-case loading ('Average Vehicle Loading after Policies'). Whatever cargo distance those vehicles do not carry is assigned to new vehicles ('New Cargo Dist Transported'), and it cannot fall below zero. Dividing by loading gives 'New Vehicle Distance Traveled' in vehicle-miles.

In the BAU case, the average annual distance per vehicle ('BAU Average Annual Dist Traveled per Vehicle') is BAU cargo distance divided by the BAU fleet and BAU loading. If there are no vehicles it falls back to the input 'BAADTbVT BAU Average Annual Dist Traveled by Vehicle Type'. In the policy case, we start from the BAU value and adjust it for each technology by the percent change in distance due to fuel cost (the rebound effect described above), average across technologies using last year's mileage-weighted vehicles, and then multiply by the 'Vehicle Utilization Multiplier from Travel Change'.

'BAU Average Vehicle Loading' equals the input 'AVLo Average Vehicle Loading' for most vehicle types. For vehicle types that absorb extra travel as fuller vehicles and whose BAU fleet is not set by household ownership, it is the lower of the input loading and the loading implied by BAU cargo distance, the BAU fleet and the normal miles per vehicle. Loading therefore falls below the input value when travel is lower than the fleet could carry. The model then fills vehicles up to the input value before it buys more of them. In the U.S. input data, the post-2020 recovery in bus and passenger rail ridership is carried this way: start-year loading is below the normal loading in 'AVLo'.

The BAU case has a parallel set of variables on the "Transportation - BAU" sheet.

<!-- TODO: screenshot may need replacement — new cargo distance is now the remainder after surviving vehicles; there is no input share of cargo distance for new vehicles -->
![new cargo distance transported](/img/transportation-sector-main-NewCargoDist.png)

## Calculating New Vehicle Fuel Economy

### Fuel Price Effects

The fuel economy of new (that is, newly sold) vehicles is modified based on four factors: fuel price, the R&D policy, the LDVs feebate policy, and the fuel economy standards policy.  The following screenshot shows the calculation of the percentage change in fuel economy due to policy-driven changes in fuel prices:

![change in fuel economy due to fuel price effects](/img/transportation-sector-main-ChngFuelEcon.png)

The cost of transportation fuels per unit energy is calculated on the [Fuels page](fuels) and referenced here. On the [Fuels page](fuels), policies such as the carbon tax and fuel taxes can cause the fuel costs in the policy case to be higher than in the BAU case.  On the "Transportation - BAU" sheet, we perform a similar calculation to obtain a corresponding BAU value. This allows us to compare the two values, obtaining a percentage change in fuel cost per unit energy due to our policy package.  This change is applied through an elasticity of new vehicle fuel economy with respect to fuel cost, which reflects the behavior of both manufacturers (who may choose to make more efficient vehicles in response to fuel price increases) and the behavior of consumers (who will select more efficient vehicles from the available options offered by manufacturers at a given time). As with vehicle use, the elasticity is applied in constant-elasticity form.

Vehicle fuel economies are differentiated by vehicle type and vehicle technology, but not by the fuel used in a given vehicle type/technology combination.  Accordingly, we obtain percent changes in fuel economy for each vehicle type/technology combination by weighting by fuel types used in each of these vehicles.

We then multiply these percent changes by the BAU new vehicle fuel economy. That value ('BAU New Vehicle Fuel Economy') is read from the input 'NVFEbV New Vehicle Fuel Economy by Vintage' for the vintage of the current year, in vehicle-miles per BTU. The same input also holds the fuel economy of vehicles bought in past years, which sets the starting fleet average (see [Tracking Fleet Average Fuel Economy](#tracking-fleet-average-fuel-economy)).

<!-- TODO: screenshot may need replacement (ChngFuelEcon) — new vehicle fuel economy after fuel price effects now starts from 'BAU New Vehicle Fuel Economy' (this year's NVFEbV vintage) -->

### Feebate

The feebate policy, which applies only to new passenger LDVs of every technology except battery electric vehicles, has a specific effect on new LDV fuel economy based on the results of a study.  We multiply the user's selected feebate setting by the effect of a feebate observed in that study to obtain the percent change in fuel economy due to the feebate, then apply that percent change to the new vehicle fuel economy:

![feebate effect](/img/transportation-sector-main-FeebateEffect.png)

<a id="fuel-econ-std"></a>

### Fuel Economy Standards

The improvement caused by the fuel economy standards policy is implemented directly as a percentage improvement to fuel economy (relative to the new vehicle fuel economy after fuel price and feebate effects in that year) for vehicles, with users able to differentiate by cargo mode and vehicle type. A further input data variable controls which vehicle technologies are subject to the standard. By default, this input data variable is set to apply fuel economy standards to only gasoline, diesel, and LPG onroad vehicles and diesel offroad vehicles in the U.S. The EPS does not currently allow users to select an emissions standard that would then be endogenously met through a combination of fuel economy improvements in internal combustion vehicles as well as an increase in the number of zero-emission vehicles sold. However, the separate Zero-Emission Vehicle Sales Standard policy (covered later in this documentation), or other policies that increase the penetration of zero-emission vehicles such as incentives can be applied in tandem with fuel economy improvements. 

![fuel economy standards](/img/transportation-sector-main-FuelEconStds.png)

### R&D

All R&D policies are defined as being additional to any R&D required to comply with other policies, such as tighter fuel economy standards.  The user explicitly defines a desired improvement in fuel economy for new vehicles of each technology when setting the R&D lever.

![effect of R&D](/img/transportation-sector-main-RnDEffect.png)

## Calculating NPV of Lifetime Vehicle Cost

In order to decide which vehicle technologies will be selected by purchasers to fill the need for new cargo-distance from a given vehicle type in the current year, the model needs to know the price of each vehicle technology as seen by purchasers.  There are three components to this price: the upfront cost of the vehicle; the discounted lifetime cost of operating, maintaining, and -- for passenger-LDV battery electric vehicles (BEVs) -- installing home charging equipment for the vehicle; and a set of shadow costs applied to electric passenger light-duty vehicles to represent perceived non-monetary barriers (range anxiety, charging-station availability, and broader consumer preference factors).  This section of the model calculates these costs and combines them into a single NPV of Lifetime Vehicle Cost, which is then converted to a per-mile cost for use in the vehicle choice function.

### NPV of Lifetime Annual Expenditures

First, we take the average transportation fuel cost per unit energy weighted by fuel type and divide it by the technology-specific new vehicle fuel economy values we calculated earlier (in vehicle-miles per BTU), giving us the fuel cost per unit vehicle distance of each new vehicle type and technology ('New Vehicle Fuel Cost per Unit Vehicle Distance'). As noted in the cargo-distance discussion above, electricity prices in this calculation are also differentiated by vehicle and cargo type to reflect the public/private charging mix.

<!-- TODO: screenshot may need replacement — the structure now ends at fuel cost per unit vehicle distance; there is no longer a cargo distance step or a conversion using loading -->
![new vehicle fuel cost per unit cargo distance](/img/transportation-sector-main-FuelCostPerCargDist.png)

We then multiply this by the average distance traveled by each vehicle type in a year to estimate the annual fuel expenditures to be expected for this newly sold vehicle in each year over the lifetime of the vehicle.  (This is based on current model year fuel prices, not projections of future fuel prices.  So in model year 2030, the fuel prices will be based on 2030 values, not on a series of values beginning in 2030 and ending in the last year of the vehicle's lifetime.  This better reflects the decision-making process of purchasers with limited information about future prices.)

<!-- TODO: screenshot may need replacement — annual fuel expenditures no longer divide by loading -->
![annual fuel expenditures for a new vehicle](/img/transportation-sector-main-AnnFuelCost.png)

We then add in annual expected vehicle maintenance, insurance, parking, and licensing, registration, and property tax costs. Vehicle maintenance, insurance, and licensing, registration, and property tax costs are differentiated by vehicle type and technology (as the cost to maintain or insure an electric vs. a gasoline car, for example, can vary significantly), and parking costs are differentiated by vehicle type only. These values are all read in as input data.

For passenger light-duty BEVs, we also add a one-time charging-equipment installation cost. Most EV buyers who do not already have a Level 2 home charger purchase and install one. The model multiplies a per-installation cost by the share of new passenger LDV EV purchases requiring an installation. That share is set to one minus the BEV share of the existing passenger LDV fleet, on the assumption that BEV buyers in households that already include a BEV typically already have a working home charger. The resulting installation cost adds to the NPV of Lifetime Annual Expenditures only for passenger LDV BEVs and is zero for all other vehicle/cargo/technology combinations.

Finally, we convert this stream of expected fuel and other expenditures over the vehicle's lifetime into a net present value (NPV) value, using an average vehicle ownership period and a discount rate adopted by vehicle buyers.  We use an ownership period rather than vehicle lifetime as some vehicle types, for example freight trucks, are typically retained by the original buyer for a period much shorter than the vehicle's lifetime.  A high discount rate is generally appropriate here, as vehicle buyers tend to undervalue future fuel savings (or costs) in their calculus of what vehicle to buy today.  This is one of three factors that contributes to the NPV of Lifetime Vehicle Cost:

![net present value of fuel costs over vehicle lifetime](/img/transportation-sector-main-NPVFuelCost.png)

<a id="ev-subsidy"></a>

### New Vehicle Price

The model adds these annual costs to the upfront price of the new vehicle. Prices for most vehicle technologies in future years are taken in as input data.  For battery-equipped vehicles, we separately calculate the cost of the battery using endogenous learning curves -- their cost declines are linked to their cumulative deployment. An average battery pack price (in $/kWh) in the model start year is read from input data, and the price falls endogenously as calculated on the [Endogenous Learning](endogenous-learning) page. The starting price is treated as a passenger-LDV battery pack price; for other vehicle types and cargo modes, the model applies a 'Battery Pack Price Multiplier' (sourced from NREL's Annual Technology Baseline) to scale the price for freight LDVs, HDVs, and nonroad vehicles.

![endogenous battery learning](/img/transportation-sector-main-BatteryCost.png)

Subsequently, the model takes into account any subsidies for vehicle batteries. This section of code is built to reflect assumptions about the 45X advanced manufacturing tax credits from the U.S. Inflation Reduction Act. These credits offer a $45/kWh credit to producers for domestically produced batteries. The credit can be passed through to consumers in the form of lower upfront vehicle prices. However, we assume only a share is actually passed through. The model structure therefore has multipliers on the subsidy value for both the fraction of vehicle batteries produced domestically and the fraction of subsidy passed through to customers. This structure can be adapted to reflect battery manufacturing subsidies with their own requirements in other regions. 

![battery production subsidy](/img/transportation-sector-main-EndogenousEVLearning.png)

Next, the post-subsidy battery manufacturing price is converted to a retail-price-equivalent (RPE) basis by multiplying by a 'Battery Pack Markup' factor. This markup follows NREL ATB methodology, applying a retail price equivalent factor of 1.5 for light-duty vehicles and 1.2 for medium- and heavy-duty vehicles to estimate retail prices from manufacturing costs.

Lastly, the marked-up battery cost is converted from $/kWh to $/vehicle by multiplying by the battery capacity of each vehicle type, then added to the non-battery portion of new vehicle price. (reminder: for non-battery-equipped vehicles, this input variable is the full cost of the vehicle)

![battery size](/img/transportation-sector-main-BatterySize.png)

All vehicle prices are then modified based on the percent difference in new vehicle fuel economy in the policy case relative to the BAU case ('Perc Change in New Vehicle Fuel Economy') and an elasticity of vehicle price with respect to fuel economy, to account for the increase in price due to more efficient car components.  This is calculated separately for each vehicle type and technology, so we are comparing (for example) more vs. less efficient battery electric LDVs, not comparing battery electric and gasoline LDVs.

![effect of changes in fuel economy on new vehicle price](/img/transportation-sector-main-FuelEconPriceEffect.png)

Next, we adjust the price of each vehicle technology for policy case R&D, if the model user has set one of these R&D levers to a non-zero value.

![effect of the R&D policy lever on new vehicle price](/img/transportation-sector-main-RnDPriceEffect.png)

Finally, we adjust the vehicle price based on BAU subsidies and any additional subsidies that may have been specified by the user for this model run.

![effect of subsidies on new vehicle price](/img/transportation-sector-main-SubsidyEffect.png)

### Shadow Costs for Electric Passenger LDVs

The third component of the NPV of Lifetime Vehicle Cost is a set of shadow costs applied only to electric passenger light-duty vehicles. These shadow costs are added to the calculated new vehicle price for the calculations determining which vehicles are purchased by consumers, but are not included in the actual costs tracked in the model's cash flow calculations. They are meant to represent perceived non-monetary barriers to EV adoption in consumer purchasing decisions. The model represents three such barriers as separate, additive shadow costs:

* **Range anxiety shadow cost.** Reflects buyers' concern about the distance an EV can travel between charges. Sourced from a Department of Energy study. A policy lever ('Reduce EV Range Anxiety') allows users to scale this shadow cost down.
* **Charging availability shadow cost.** Reflects the relative scarcity of EV chargers compared to gas stations. Calculated as a logarithmic function of the ratio of the projected number of EV chargers to the number of gas pumps; falls toward zero as charger deployment approaches parity with gas pump deployment. Affected by the EV Charger Deployment policy lever.
* **Consumer preference shadow cost.** Reflects broader non-monetary preference factors beyond range and charger availability — for example, perceptions of unfamiliar technology and concerns about resale value. Calibrated against historical light-duty vehicle sales data (see [Forsythe et al., PNAS 2023](https://www.pnas.org/doi/10.1073/pnas.2219396120) and the U.S. Energy Information Administration Annual Energy Outlook). The shadow cost decays as the BEV share of the existing passenger LDV fleet grows: it is multiplied by `1 − BEV share of last year's passenger LDV fleet`, on the assumption that as more BEVs reach the road, the perception barriers represented by this shadow cost diminish.

The three shadow costs are summed with the new vehicle price and the NPV of Lifetime Annual Expenditures (the latter already including the EVSE installation cost described above) to produce the NPV of Lifetime Vehicle Cost variable:

![effect of range anxiety, charging availability, and consumer preference shadow costs on perceived vehicle price](/img/transportation-sector-main-RngAnxiety.png)

### New Vehicle Cost per Mile

The vehicle choice function described in the next section compares technologies in cost-per-mile units rather than in total NPV terms, so that vehicles with different annual usage patterns and different ownership periods can be compared on a like-for-like basis. We compute the New Vehicle Cost per Mile by dividing the NPV of Lifetime Vehicle Cost by the product of the average annual distance traveled, vehicle loading, and ownership period for each vehicle type, cargo type, and technology. This per-mile metric is used internally by the vehicle choice function; it is not exposed in cash flow tracking or in outputs outside the transportation sector.

## Calculating Number of New Vehicles

Now that we know the New Vehicle Cost per Mile for each vehicle technology, we have the information we need to determine both the number of new vehicles and what technologies will be selected.

We begin by determining how many new vehicles are demanded, separately by vehicle type and cargo type. In the BAU case, we first find the fleet needed ('BAU Fleet Needed'). New vehicles demanded ('BAU New Vehicles Demanded') is the amount by which the fleet needed exceeds the vehicles that survive from last year ('BAU Surviving Fleet', which is last year's fleet less retiring vehicles), rounded up to a whole vehicle and never below zero. Because the model only adds vehicles through purchases and removes them through retirement by age, a fleet that is larger than needed shrinks only as vehicles retire. It is never sold back.

The BAU fleet needed is found in one of three ways, depending on the vehicle type.

* **Household ownership.** For vehicle types flagged in the input 'BFfHO BAU Fleet from Household Ownership' (passenger cars in the U.S. input data), the fleet is the number of households times 'BAU Vehicles per Household'. Vehicles per household follows a saturating (Gompertz) curve in BAU GDP per household: the saturation level ('VpHCS Vehicles per Household Curve Saturation') times exp(curve position × exp(income response × GDP per household)), where the income response is 'VpHCIR Vehicles per Household Curve Income Response'. The model sets the curve position at the start of the run so that the curve passes through the start-year vehicles per household. For these types, miles per vehicle is an output (cargo distance divided by fleet and loading) instead of an input.
* **Travel at normal use.** For the other vehicle types, 'BAU Fleet Needed at Normal Use' is BAU cargo distance divided by the product of the normal annual distance per vehicle ('BAADTbVT') and the normal loading ('AVLo').
* **Fill existing vehicles first.** For vehicle types flagged in 'VAUL Vehicle Absorbed Use as Loading' that are not on household ownership (in the U.S., buses, passenger rail and passenger aircraft), the fleet needed is the larger of the normal-use fleet and last year's fleet grown at the minimum rate in 'MBFGR Minimum BAU Fleet Growth Rate'. This keeps the BAU fleet from shrinking, and from growing more slowly than that minimum rate, while loading is still below normal. (In the U.S. input data the minimum rate is zero except for passenger rail, at about 0.7% a year.)

In the policy case, 'New Vehicles Demanded' is the BAU new vehicles demanded plus the policy-driven change in new vehicles needed. That change is new vehicle distance traveled divided by average annual distance per vehicle in the policy case, minus the same ratio in the BAU case. As a result, policy-case sales equal BAU sales when no policy is active. Policies that reduce travel or raise loading reduce purchases. Because vehicles are not sold back, a large travel reduction lowers the fleet only as fast as vehicles retire.

<!-- TODO: screenshot may need replacement — new vehicles demanded now comes from the BAU fleet needed and surviving fleet (no 'Additional New Vehicles Calibration Variable'; the policy adds the change in new vehicle distance over average annual distance) -->
![new vehicles demanded](/img/transportation-sector-main-NewVehDemanded.png)

<!-- SCREENSHOT NEEDED: View "Transportation - BAU" in EPS.mdl 5.0.0, showing 'BFfHO BAU Fleet from Household Ownership', 'BAU Vehicles per Household', 'BAU Fleet Needed', 'BAU Fleet Needed at Normal Use', 'BAU Surviving Fleet' and 'BAU New Vehicles Demanded'. Suggested filename: transportation-sector-main-BAUFleet.png -->

To determine what technologies of vehicle purchasers will buy (e.g. how many of the new passenger LDVs will be battery electric, how many will use a gasoline engine, etc.), we must allocate the demand by technology. We therefore need to implement a vehicle choice function, which we want to base on cost. However, we don't want to simply allocate all new vehicle demand to the cheapest option. While we track average vehicle costs in the model, in reality each vehicle technology spans a range of costs. The image below represents a simplified example of prices for gasoline engine and battery electric vehicles, where each technology has its own normal distribution with an unique midpoint on the cost axis (X-axis). The Y-axis is the quantity of vehicles of a given technology that can be sold in this year at a given cost. The volume inside these curves corresponds to a quantity of vehicles sold: cost (X) multiplied by quantity per unit cost (Y). We know the total amount of vehicles we need to sell, which is the volume under a portion of the black “Total” curve. Accordingly, demand is satisfied from left to right on the cost axis, filling in the volume under each individual vehicle technology's bell curve, until a total amount of volume has been filled in equal to the quantity of new vehicles needed this year. If this point is reached anywhere between the “3” and “6” numbers on the cost axis in the example diagram above, then a non-trivial number of gasoline engine vehicles and a non-trivial number of battery electric vehicles will be sold, and neither gasoline engine vehicles nor battery electric vehicles will be sold at the maximum possible rate this year.

![example vehicle choice logic](/img/transportation-sector-main-CurvesAllocation.png)

We take a similar approach in the EPS by implementing what is known as a logit choice function. Its cost input is the New Vehicle Cost per Mile derived in the previous section. The function's behavior is controlled by two components. The first is a logit exponent, which determines purchasers' sensitivity to cost. The second is the technology shareweights, which can be calibrated based on historical sales. These shareweights capture non-cost factors such as consumer preferences, barriers to market entry, etc. The exponent and shareweight selections will determine the shapes and distributions of the curves for each vehicle technology. The following screenshot shows how this structure is implemented in the EPS:

![allocation by vehicle technology](/img/transportation-sector-main-VehTechAllocation.png)

<a id="ev-mandate"></a>

After the cost-based vehicle allocation, we check to see if the share of zero-emission vehicles (ZEVs) meets the minimum required ZEV sales percentage in each subregion, which can be modified by two policy levers. Up to 60 subregions can be defined; in the U.S. model there are 51 regions, representing the states and the District of Columbia.  The first lever allows the user to define non-BAU ZEV sales requirements for each subregion -- in the U.S. representing changes to the Advanced Clean Cars and Trucks rules of California and follower states.  The second policy lever allows the user to define alternative, region-wide minimum sales shares -- in the U.S.  this would represent changes to the Environmental Protection Agency's tailpipe standards for new vehicles. 

![ZEV Mandate](/img/transportation-sector-main-ZEVMandate.png)

The vehicle technologies that qualify as ZEVs are determined through input data, and are set to EVs, plug-in hybrids, and hydrogen vehicles in the U.S. model. Users can also choose to change which vehicles qualify for the standard as part of a policy package with the Use Non BAU ZEV Qualifying Vehicles policy lever. 

![new vehicles demanded](/img/transportation-sector-main-QualifyingZEVs.png)

Before applying the standard, we calculate how many vehicles are sold in each subregion, then determine the share of vehicles that contribute to meeting the standard in each subregion based on user selected settings for which vehicles qualify. If the ZEV standard is met naturally, we keep the pre-ZEV standard allocation. Otherwise, we scale up ZEVs sales such that the standard is hit and scale down non-ZEV sales so as to avoid changing the total number of vehicles sold. This gives us the number of new vehicles by subregion.

![ZEV sales share without ZEV standard](/img/transportation-sector-main-ZEVSalesShare.png)

For some vehicle types -- typically off-road vehicles like ships and planes -- there are no ZEV-qualifying vehicles sold in the BAU scenario. As a result, the above approach does not work; we cannot scale up zero ZEV sales to meet a minimum sales share. For these vehicle types, we assume equivalent shareweights for all ZEV-qualifying technologies, allowing each technology (battery electric, hydrogen-fueled, etc.) to compete for a share of the required sales. Each technology's New Vehicle Cost per Mile thus determines which technology will be sold to meet a minimum sales requirement. 

![ZEV sales share for other vehicle types](/img/transportation-sector-main-OffRoadZEVs.png)

Finally, the number of vehicles of all types sold in each subregion are summed, applying a minimum quantization to account for rounding errors. 

![summing all sales](/img/transportation-sector-main-SummingSales.png)

## Tracking the Vehicle Fleet

Now that we know the numbers, types, and technologies of new vehicles sold this year, we are able to update the composition of the vehicle fleet (the total set of vehicles in the modeled region). The following screenshot shows the relevant structure:

<!-- TODO: screenshot may need replacement — the fleet is now a stock by vintage ('Last Year Vehicles by Vintage') with Weibull survival-based retirement -->
![tracking the vehicle fleet](/img/transportation-sector-main-TrackVehFleet.png)

<!-- SCREENSHOT NEEDED: View "Transportation - Main" in EPS.mdl 5.0.0, showing 'Last Year Vehicles by Vintage', 'Retiring Vehicles', 'Vehicle Survival Rate by Vehicle Type Cargo Type Engine and Vintage', 'VWSbV Vehicle Weibull Scale by Vintage', 'VWLbV Vehicle Weibull Location by Vintage', 'VWSPbV Vehicle Weibull Shape Parameter by Vintage', 'Vintage Age' and 'This Year Vintage Flag'. Suggested filename: transportation-sector-main-VehicleVintages.png -->

The composition of the vehicle fleet changes gradually over time, as more and more vehicles of various types and technologies are integrated into the fleet. Therefore, we use a level variable (one whose value is remembered from timestep to timestep and is affected by inflows and outflows) to track these vehicles by type, cargo type, technology and vintage ('Last Year Vehicles by Vintage'). The starting value is the start-year vehicles by technology ('SYVbT Start Year Vehicles by Technology') times their share in each past vintage ('SYVSbV'). Each year, new vehicles are added to the current year's vintage, and retiring vehicles are removed from the vintages of the same technology.

How many vehicles retire depends on age. Each vintage has a Weibull survival curve, S(a) = exp(-(max(0, a - location) / scale) ^ shape), where a is the vehicle's age in years. The location, scale and shape come from the inputs 'VWLbV Vehicle Weibull Location by Vintage', 'VWSbV Vehicle Weibull Scale by Vintage' and 'VWSPbV Vehicle Weibull Shape Parameter by Vintage', which are set by cargo type, vehicle type and vintage (but not by technology). The variable 'Vehicle Survival Rate by Vehicle Type Cargo Type Engine and Vintage' turns the curve into a retirement fraction. Despite its name, it is the share of a vintage's remaining vehicles that retire this year: one minus S(age) divided by S(age - 1), where age ('Vintage Age') is the current year minus the vintage year. 'Retiring Vehicles' for each technology is the sum across vintages of last year's vehicles times this fraction. We take the retiring vehicles out of each vintage in proportion to that vintage's share of the technology's retirements. Policies change what is bought but not how vehicles retire, so retirement depends only on the age mix of the fleet.

In the U.S. input data, the curves for passenger LDVs, freight LDVs (classes 2b-6) and heavy trucks (classes 7-8) are fitted to survival curves in EIA's National Energy Modeling System (as published with AEO 2026). The passenger LDV curve for each model year is a mixture of car and light-truck curves, matched to those survival rates and to S&P Global registration ages. Other vehicle types use a default curve whose median life comes from the average vehicle lifetime table ('AVL') and whose shape is taken from EPA MOVES5 survival data (heavy-duty vehicles, motorcycles) or set to 2. The model itself reads only the three Weibull inputs, not the lifetime table.

<!-- TODO: P1 item for the Weibull workbooks: the three Weibull workbooks and SYVSbV hold pasted copies of the lifetime and start-year fleet inputs, so an edit to AVL or SYVbT does not reach the model until those copies are refreshed (KB vehicle-vintaging.md); source citations here are from the About tabs of VWSbV, VWLbV and VWSPbV, not the primary documents -->

Vensim doesn't update level variables with the current year's inflows and outflows; the current year's flows affect the level variable in the next year.  We want to adhere to the user-defined policy implementation schedule without introducing a one-year delay.  (If the user wanted a one-year delay, he/she would have put it into the policy implementation schedule.)  Accordingly, we manually add the current year's inflows and outflows to the cumulative total to obtain the variable "Vehicles," representing all vehicles in the simulated model year. We do something similar with all other level variables in the EPS.

Older vehicles are driven less than newer ones. 'Vehicle Relative Annual Mileage by Vintage' is one minus 'APDiVMwA Annual Percent Decline in Vehicle Mileage with Age' raised to the vehicle's age. Multiplying each vintage's vehicles by this value and summing gives the mileage-weighted vehicles ('Mileage Weighted Last Year Vehicles' at the start of the year and 'Mileage Weighted Vehicles' after this year's purchases and retirements). We use these to decide how the cargo distance is shared among vehicle technologies ('Cargo Dist Transported Allocated by Last Year Vehicle Technologies' and 'Cargo Dist Transported by Vehicle Technology'), so technologies with newer fleets carry more per vehicle. The input decline rates are 3.3% a year for passenger LDVs and 4.9% for freight LDVs in the U.S. data, and zero for aircraft, rail and ships.

'Last Year Percent Vehicle Stock by Vehicle Technology' is each technology's share of the vehicles across all vintages (not mileage-weighted). It is used by the calculations described above that depend on the BEV share of the passenger LDV fleet: the consumer preference shadow cost, the share of new BEV purchases that need a home charger installation, and the private-charging share for passenger LDVs.

## Tracking Fleet Average Fuel Economy

Fleet average fuel economy changes as vehicles with different fuel economies enter and leave the fleet. We track it with a second level variable by vintage, as shown in the screenshot below. 'Last Year Vehicles over Fuel Economy by Vintage' holds the number of vehicles of each vintage divided by their fuel economy, which is proportional to the energy they use per mile. New vehicles ('New Vehicles over Fuel Economy') are added to the current vintage, and retirements ('Retiring Vehicles over Fuel Economy') are removed from each vintage with the same retirement fractions as the vehicle counts.

<!-- TODO: screenshot may need replacement — fleet fuel economy is now tracked by vintage with vehicles-over-fuel-economy levels; the percentage-change bookkeeping is gone -->
![tracking fleet average fuel economy](/img/transportation-sector-main-TrackFleetFuelEcon.png)

<!-- SCREENSHOT NEEDED: View "Transportation - Main" in EPS.mdl 5.0.0, showing 'NVFEbV New Vehicle Fuel Economy by Vintage', 'Last Year Vehicles over Fuel Economy by Vintage', 'New Vehicles over Fuel Economy', 'Retiring Vehicles over Fuel Economy', 'Start Year Fleet Avg Fuel Economy' and 'Fleet Avg Fuel Economy'. Suggested filename: transportation-sector-main-FleetFuelEconomy.png -->

The fuel economy of the vehicles already in the fleet in the start year comes from the input 'NVFEbV New Vehicle Fuel Economy by Vintage', which gives the fuel economy of new vehicles of each vehicle type, cargo type, technology and model year, in vehicle-miles per BTU. Vintages up to the start year describe the start-year fleet. Vintages from the first simulated year onward are the BAU fuel economy of newly sold vehicles. 'Start Year Fleet Avg Fuel Economy' is calculated once, at the start of the run, as the mileage-weighted average across the start-year vintages.

Each year, 'Fleet Avg Fuel Economy' is the mileage-weighted vehicles divided by the mileage-weighted sum of vehicles over fuel economy (surviving vehicles of each vintage plus new vehicles). This is an average in energy per mile, weighted by distance driven, which is the right average for computing fuel use from vehicle distance. If a technology has no vehicles, the fleet average falls back to the new vehicle fuel economy or, if that is zero, to the start-year value. Policies that improve new vehicle fuel economy therefore reach the fleet average only as improved vintages replace older ones. The BAU case has the same structure ('BAU Fleet Avg Fuel Economy'), using the BAU new vehicle fuel economy. 'Percent Change in Fleet Avg Fuel Economy' compares the policy and BAU fleet averages.

In the U.S. input data, passenger LDV history through 2024 uses the EPA Automotive Trends Report (all-vehicle real-world miles per gallon by model year, converted at 114,000 BTU per gallon), truck history uses EIA's National Energy Modeling System on-road miles per gallon by age, and passenger rail uses 2024 National Transit Database fuel and service data plus Amtrak. Forecast vintages are built from AEO 2026 new-vehicle fuel economy tables, scaled to the history for each vehicle type. Buses, aircraft, freight rail, ships and motorbikes have no model-year history, so their history is flat at the start-year fleet average.

<!-- TODO: P1 item NVFEbV fuel economy derate year is still open and the input values may change if it is adopted; sources above are from the NVFEbV About tab (read from file), primary reports not opened -->

<a id="lcfs"></a>

## Calculating Fuel Shifts Caused by the Low Carbon Fuel Standard (LCFS)

The next, large piece of the model calculates how the fuel used by each vehicle type and technology is affected by the low carbon fuel standard (LCFS), both a BAU LCFS (if any) and a policy case LCFS setting. There are multiple ways a LCFS policy could be defined, depending on how the policy is written. For purposes of the Energy Policy Simulator, it defines the percentage of energy used by vehicles that is free of carbon emissions (carbon-free energy, CFE), after an adjustment for the increased efficiency of electricity relative to fuels that are combusted. In the U.S. EPS, we follow the U.S. Environmental Protection Agency’s methodology and assign zero carbon emissions to biofuels, though users can edit this assumption through input data. Electricity has zero carbon emissions for purposes of the LCFS calculations (though the generation of electricity, which is handled in the Electricity Sector of the model, may result in carbon emissions there). Fuels are compared to the "reference fuel" for their vehicle type. For LDVs and motorbikes, the reference fuel is "petroleum gasoline," while for HDVs, it is "petroleum diesel." For example, if a particular biofuel gasoline has 50% of the carbon intensity of petroleum gasoline, then half of the energy in that fuel would be considered CFE and half would not.

The first step is to determine the amount and types of fuel that would be used in the transportation sector in the absence of an LCFS policy.  We take in the percentages of fuel used by different vehicle technologies, which is only relevant for certain technologies.  Gasoline engine and diesel engine vehicles can burn either petroleum fuels or biofuels, while plug-in hybrids can consume electricity, a petroleum fuel, or a biofuel.  Other vehicle technologies only consume a single fuel type.  We take the cargo-distance transported by each vehicle type and technology, divide it by the average vehicle loading to get vehicle distance, and divide again by the fleet average fuel economy (in vehicle-miles per BTU) to get the energy used. We then multiply by these percentages to obtain total quantities of each fuel. The BAU case has the same calculation using BAU loading and BAU fleet fuel economy.

<!-- TODO: screenshot may need replacement (FuelBeforeLCFS) — fuel is now cargo distance divided by loading and fleet fuel economy, using the policy-case loading ('Average Vehicle Loading after Policies') -->

![fuel that would be used in absence of LCFS](/img/transportation-sector-main-FuelBeforeLCFS.png)

Next, we filter out vehicle types that are not regulated under the LCFS policy. This can be customized through an input data variable or adjusted in a policy scenario using the non-BAU LCFS vehicle types lever and input data. The policy list replaces the BAU list in every year in which the lever's scheduled value ('Boolean Use Non BAU LCFS Vehicle Types This Year') is above zero, so a ramped schedule switches it on at the start of the ramp. For the U.S., we filter out aircraft so that they neither are bound by nor contribute to satisfying the LCFS. For visual clarity, the model separates regions of the structure that are subject to filtering by vehicle type behind blue bars.

![filtering out unregulated vehicle types](/img/transportation-sector-main-VehTypeFilter.png)

Next, we make an adjustment for the efficiency of electricity. Electricity is converted into the mechanical motion of a car much more efficiently than combustible fuels are converted into motion. If we don't account for this, the quantity of electricity used will be very small, making it hard to satisfy an LCFS requirement based on raw CFE. Therefore, we work in units of electricity that have been adjusted to have the same efficiency as the combustible reference fuels (gasoline or diesel). This allows us to calculate LCFS compliance more simply, and we undo the adjustment at the end of the calculations, so we ultimately demand the correct amount of electricity. For visual clarity, the model separates regions of the structure that are subject to the electricity efficiency adjustment behind orange bars.

![electricity efficiency adjustment](/img/transportation-sector-main-ElecEffAdj.png)

Next, the model converts fuel types to CFE. Reference fuels (petroleum gasoline and petroleum diesel) have zero CFE. Every other fuel has an amount of CFE equal to its carbon intensity ratio (relative to its reference fuel) multiplied by the amount of that fuel being used. For visual clarity, the model separates regions of the structure that are working in CFE units behind green bars.

![carbon free energy adjustment](/img/transportation-sector-main-CFEAdjustment.png)

Next, we calculate the required increase in CFE by comparing the amount of CFE prior to application of the LCFS (as a fraction of the energy in fuel used by regulated vehicle types after electricity adjustment) with the required LCFS percentage. The required percentage is the sum of any BAU LCFS percentage and any user-specified policy case LCFS percentage.

![required increase in CFE](/img/transportation-sector-main-ReqdCFEInc.png)

Next, we need to determine the quantity by which CFE may be increased from shifting to each eligible fuel for each vehicle type and vehicle technology. To do this, we begin by taking in (as input data) the maximum percentage of each fuel that is usable by each vehicle technology. The model provides this input as separate BAU and non-BAU CSV files for every supported vehicle/cargo/technology combination. A policy lever ('Use Non BAU Max Fuel Consumption by Veh Type') allows users to apply the non-BAU set of maximums in policy scenarios, which is useful when modeling regulatory or market changes that expand the share of biofuels, hydrogen, or electricity that a given vehicle technology can accept. Because the non-BAU maximums may be lower than the blend shares a region's BAU LCFS already achieves, the model does not allow this lever to push low-carbon fuel use below BAU levels: when the lever is enabled, the CFE assigned to biofuel gasoline, biofuel diesel, and plug-in hybrid electricity is floored at the BAU LCFS assignment for that vehicle type and technology, scaled by the ratio of policy-case to BAU fuel use by regulated vehicles of that technology (see below). We convert this to percentage points of fuel increase relative to the BAU percentages, then we apply the same three filters or conversions applied to the fuel that would have been used in the absence of an LCFS. That is, we filter out non-regulated vehicle types, adjust for electricity efficiency, and convert to CFE. We then use this quantity to divide, proportionally, the required increase in CFE by vehicle type and by fuel. (We make a small adjustment to correct for the fact that plug-in hybrids could shift their petroleum fuel consumption to either electricity or biofuels, to avoid exceeding the total quantity of energy that may be shifted.)

![assigning CFE increases by vehicle type and by fuel](/img/transportation-sector-main-AssigningCFEByVehByFuel.png)

We then assign the CFE increases to vehicle technologies, which can be done explicitly based on the known fuel and vehicle types. Biofuel gasoline is assigned to gasoline vehicles, biofuel diesel to diesel vehicles, and the electricity increase to plug-in hybrids (battery electric vehicles already use only electricity, so the standard cannot shift more of their energy use to electricity). When the non-BAU maximum fuel lever is enabled, each of these assignments is the larger of the policy-case requirement and a floor equal to the BAU case's LCFS-driven CFE for the same vehicle type and fuel, scaled by the ratio of policy-case to BAU fuel use by regulated vehicles of that technology. The floor ensures that tighter non-BAU blend limits do not remove low-carbon fuel already used under the BAU LCFS, while scaling with fleet size so that it shrinks as vehicles of that technology are replaced. When the floor binds, the achieved LCFS percentage can exceed the required percentage.

![assigning CFE increases by vehicle technology](/img/transportation-sector-main-AssigningCFEByVehTech.png)

Finally, we sequentially reverse the three filters/adjustments undertaken earlier that allowed us to work in terms of the necessary quantities. First, we convert back from CFE to energy, and we apply negative shifts to the reference fuels equal in magnitude to the positive shifts in the low-carbon fuels (for diesel-technology vehicles, the displaced energy is split between petroleum diesel and heavy or residual fuel oil in proportion to their use before the LCFS, and for aircraft, biofuel displaces jet fuel), to preserve the same quantity of energy use (keeping in mind that the electricity efficiency adjustment is still in effect, artificially making its efficiency equal to that of the other energy sources, so we can shift between them accurately).

![convert CFE to energy use](/img/transportation-sector-main-ConvToEnergy.png)

Next, we undo the electricity efficiency adjustment. This reduces the quantity of electricity used back to its true value (after the LCFS effects). Finally, we add in the fuels assigned to the non-regulated vehicle types (aircraft in the U.S. model), which are part of the total fuel used in the transportation sector but were exempted from the entire LCFS calculation process. This results in the final value of total fuel used.

![undoing electricity efficiency adjustment and adding non-regulated vehicle types](/img/transportation-sector-main-TotFuelUsed.png)

Note that while the methodology to calculate the effects of the LCFS policy accounts for electric vehicles’ contribution to meeting the standard, it does not endogenously deploy additional electric vehicles. Instead, it only shifts the fuel types used within existing vehicles.   

<a id="conv-pol-stds"></a>

## Calculating Emissions and Electricity Use

We convert the fuel use of known fuel types into emissions, by applying Transportation Sector emissions intensities by fuel. We break this calculation into two parts to account for the fact that some of the twelve pollutants tracked in the model are separately regulated for vehicles. Which pollutants are separately regulated is set by vehicle type in the input 'SRPbVT Separately Regulated Pollutants by Vehicle Type'. In the U.S. input data, for road vehicles and motorbikes these are VOCs, CO, NO<sub>X</sub>, PM<sub>10</sub>, PM<sub>2.5</sub>, SO<sub>X</sub>, BC, and OC; for rail and ships, VOCs, CO, NO<sub>X</sub>, PM<sub>10</sub>, BC and OC; and for aircraft, VOCs and NO<sub>X</sub>. For separately regulated pollutants, changes in fuel economy do not necessarily lead to changes in the emissions of these pollutants per mile traveled. That is because vehicle manufacturers may design vehicles to meet fuel economy and conventional pollutant standards separately to narrowly comply with each standard. Users may apply the Conventional Pollutant Standard to address these separately regulated pollutants. 

The emissions intensities for each pollutant are calculated on the Fuels sheet, which is covered on the [Fuels page](fuels) of the documentation. Emissions of pollutants that are not separately regulated (including CO<sub>2</sub> and other GHGs) are calculated by multiplying the amount of fuel used by the emissions intensities, so they fall in step with fuel use as fuel economy improves. For separately regulated pollutants, the model also multiplies by one plus the percent change in the fleet average fuel economy, which offsets the effect of fuel economy improvements on per-mile emissions; changes to these pollutants therefore come through the emissions intensities, including the effects of the Conventional Pollutant Standard policy. The percent change used here is 'Percent Change in Fleet Avg Fuel Economy', the policy-case fleet average fuel economy relative to the BAU fleet average. The model also reports the CO<sub>2</sub> intensity of new vehicles in grams per mile ('New Vehicle CO2 Emissions Intensity by Vehicle Technology'), which is the CO<sub>2</sub> intensity of the fuels the technology uses divided by its new vehicle fuel economy.

Transportation sector electricity use is broken out separately and converted to MWh (no efficiency adjustment is needed here, because we are already working in units of electricity- this is a strict unit conversion from BTU to MWh). This is summed with other sources of electricity demand to provide an input to the Electricity Sector. For the web interface, 'Output Transportation Electricity Demand by Hour and Vehicle Type' spreads each vehicle type's annual electricity demand across the hours of each timeslice using the transportation sector's hourly load factors.

![emissions and electricity demand](/img/transportation-sector-main-EmisElecDmd.png)

## LCFS Credit Estimates

Some jurisdictions, such as California, use the concept of an "LCFS credit" in their LCFS legislation. The EPS does not work in this type of unit directly, preferring instead to use CFE and decarbonization percentages, as these units are more fundamental and related to physical quantities than LCFS credits. However, to improve the utility of the model for regions that do use an LCFS credit methodology, this section performs calculations that estimate some costs related to LCFS credits.

We first calculate the reduction in CO<sub>2</sub> emissions due to the LCFS policy using the previously calculated change in fuel use due to the LCFS and difference in carbon intensities of each fuel type relative to the reference fuel. We then multiply this value by input data on the grams of CO<sub>2</sub>e avoided per each credit to find the total number of LCFS credits generated. 

![quantity of fuel needed to generate one LCFS credit](/img/transportation-sector-main-FuelPerCredit.png)

Finally, we find the resulting LCFS credit price. The price of an amount of low-carbon fuel needed to generate one LCFS credit buys two things: the credit itself, plus the fuel (to do useful work). The value of each low-carbon fuel is estimated via the value of the energy-equivalent amount of its corresponding reference fuel, as they can perform the same work. Accordingly, the LCFS credit value is based on the increment between the costs of the low-carbon fuel and the energy equivalent amount of its reference fuel. (Note that this involves a simplification, as the ease of using the underlying fuel in vehicles is not taken into account. For example, it is easier to use diesel than an energy equivalent amount of natural gas due to the fact that most existing HDVs are designed to use diesel.)

We take in input data on the incremental cost to produce a unit of fuel used to meet the LCFS (compared to the reference fuel). This is multiplied by the change in fuel use to find the incremental costs of fuel production. Finally, we calculate the LCFS credit price as the minimum of either a price cap (if one exists), or the incremental costs divided by the number of LCFS credits generated. (In practice, whether or not the cap is "reached" in each year would depend on whether or not there was potential in that year to obtain the required number of LCFS credits from the fuel types capable of generating these credits at a cost below the cap.)

![LCFS credit price and price cap](/img/transportation-sector-main-CreditPrice.png)

---
*This page was last updated in version 5.0.0.*
