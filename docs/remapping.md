---
title: Remapping Subscript Elements
---

## Contents

| Section | Remapping Potential |
| ------- | ----------------- |
| [About Subscript Elements and Remapping](#about-subscript-elements-and-remapping) | |
| [Power Plant Types](#power-plant-types)                                           | good |
| [Industries](#industries)                                                       | limited |
| [Industrial Process Emissions Policies](#industrial-process-emissions-policies) | very limited |
| [Industrial Process](#industrial-process)                                       | impossible |
| [Industrial Measures](#industrial-measures)                                     | impossible |
| [Cash Flow Entities](#cash-flow-entities)                                       | impossible |
| [Building Type](#building-type)                                                 | good |
| [Building Component](#building-component)                                       | limited |
| [Vehicle Type and Cargo Type](#vehicle-type-and-cargo-type)                     | good |
| [Fuels](#fuels)                                                                 | very limited |
| [Hydrogen Production Pathway](#hydrogen-production-pathway)                     | limited |
| [Land Use Policy](#land-use-policy)                                             | good |
| [Settings and Inputs for Newer Structures](#settings-and-inputs-for-newer-structures) | not applicable |


## About Subscript Elements and Remapping

The Energy Policy Simulator (EPS) uses subscripts (array dimensions) to manage data.  Examples of subscripts include "Industry Category," "Building Type," "Electricity Source," and so forth.  Each subscript contains various elements.  For example, the "Building Type" subscript contains four elements: urban residential, rural residential, commercial, and data centers.  All subscripts and their elements can be viewed by [downloading the model](download), opening it in Vensim Model Reader, and clicking the "Subscripts" button.

When adapting the EPS to a new geography, we are sometimes asked if we can add additional elements to a subscript or modify the elements that are inside a subscript, in order to better match the available subscript elements to the particularities of that geography.  Extending a subscript (adding additional elements) requires a structural edit to the core EPS executable (EPS.mdl, EPS.vpmx) and can be tedious, due to the careful connections that must be made throughout the model to ensure all calculations are completed and the new elements are added to the appropriate output graphs.  On the other hand, changing the meaning of an existing subscript element can be done entirely in input data (e.g. by modifying the Excel and CSV input data files).  We call this "remapping" a subscript element.

Remapping a subscript is possible, but caution must be taken.  In some cases, the model structure treats certain elements differently from others, based on the model's understanding of what those subscript elements mean.  This can make certain output graphs inaccurate if remapping is done inappropriately.  This documentation page aims to help clarify which subscript elements may be remapped and under what constraints.

## Power Plant Types

There are 24 elements of the "Electricity Source" subscript. This does not include distributed generation, which is handled in the Buildings sector and is not part of this subscript.  Remapping of power plant types is possible given the following constraints:

- The power plant types that use fuel can only be remapped to plant types that use another fuel provided by the same cash flow entity.  For example, hard coal and lignite are both provided by the "coal suppliers" cash flow entity.  You can remap one of these elements to another fuel provided by "coal suppliers" (such as anthracite, bituminous, or sub-bituminous coal), or even to cogeneration from district heating facilities that burn coal (being careful to adjust the heat rate to account only for any fuel use assigned to these facilities in the District Heating sector).  But you cannot remap "lignite" to a fuel provided by a different cash flow entity, such as "black liquor" (which would be supplied by the "biomass and biofuel suppliers" cash flow entity).  Otherwise, positive and negative cash flows associated with the fuel for the remapped power plant will be assigned to the wrong cash flow entity.

- The two hydrogen-fired plant types ('hydrogen combustion turbine es' and 'hydrogen combined cycle es') burn hydrogen from the region's hydrogen supply sector, so they cannot be remapped to plants that burn another fuel.

- The four coal plant types (hard coal, lignite, and each with CCS) form the 'coal electricity source' subrange.  The cement module sums their generation, and the ratio of policy to BAU generation scales the supply of fly ash for cement ('Coal Electricity Generation for Fly Ash Supply' and its BAU twin), so a region should keep coal-burning plant types in these four slots and should not put other fuels there.

- Some calculations use a plant type's CO<sub>2</sub> intensity as the CO<sub>2</sub> intensity of its fuel in general.  'CO2 Emissions Intensity by Fuel for All Fuels' takes the values for hard coal, natural gas, biomass, lignite and municipal solid waste from the matching power plant types (for natural gas, from 'natural gas combined cycle es').  The steel and cement modules use these values in their fuel CO<sub>2</sub> calculations ('Steel Fuel CO2 Emissions Intensity', 'Cement Fuel CO2 Emissions Intensity'), and so does the accounting of CO<sub>2</sub> embedded in exported fuels.  A remapped plant type should therefore keep an emissions intensity that represents its fuel.

- For distributed generation in buildings, output from onshore wind, solar PV, solar thermal, offshore wind, hydro and geothermal sources (the 'Zero Fuel Cost Electricity Source' subrange) is treated as free electricity that the building does not buy.  A distributed source that burns fuel should not be remapped to one of these types.

Remember that when remapping, you likely will need to update not only a variety of variables within the electricity sector (e.g. start year capacity, heat rate, expected capacity factors, etc.) but also pollutant emissions intensities and pollutant emissions intensity improvement rates (in the Fuels section).

## Industries

The 25 elements of the "Industry Category" subscript are listed on the [Industry and Agriculture - Main](industry-ag-main) page.

- Four industries supply energy: coal mining 05, oil and gas extraction 06, refined petroleum and coke 19, and energy pipelines and gas processing 352T353 (the 'energy industries within industry category' subrange).  Their change in production ('Percent Change in Production due to Policies') follows the modeled change in domestic fuel production, or for energy pipelines and gas processing, the change in natural gas demand, rather than the calculation used for other industries.  Their revenues are linked to the energy-supplying cash flow entities (coal suppliers, and natural gas and petroleum suppliers).  There are other, complex ways in which these industries are handled differently from other industries.  Remapping one of these industries would invalidate these calculations.

- Agriculture and waste management are displayed individually in output graphs and are not displayed as part of the "Industry" sector in the web interface.

- Agriculture has special handling with respect to the "shift from animal to nonanimal products" policy lever ('Percent Animal Products Shifted to Nonanimal Products'), though this lever could be disabled in the web interface.

- Industries are structurally associated with particular process emissions types (in 'Industry Process Emissions Policy to Pollutant Mappings') and policy levers (in the industry-specific equations for 'This Year Decrease in Process Emissions by Policy and Industry').  These associations are also present in difficult-to-change input data (indst/BPE and indst/PERAC).  This rules out any remapping that would change the type of process emissions that an industry emits or which policies can be used to reduce those process emissions.

- Three industries have dedicated modules and are named directly in many equations: iron and steel 241, cement and other nonmetallic minerals 239, and chemicals 20.  They cannot be remapped; see the next section.

- However, other nonenergy industries that are not associated with specific process emissions may be remapped.  There are several regional EPS models that combine several industry categories together due to input data limitations.  For example, some regions may group 'road vehicles' and 'nonroad vehicles' together into a single 'vehicles' category.  However, it is important to remember that industries are structurally associated with particular ISIC Code categories used in the input-output model (in the 'Industry Category ISIC Code' mapping).  If industry variables are remapped, any file including ISIC codes must be carefully redone to reflect the same categorization.

### Industries with Dedicated Modules

The equations name these three categories directly.  A region must keep each one for the industry its module represents, must not merge another industry into it, and must supply the module's input data.

- **Iron and steel 241.**  The steel module's two blast furnace pathways (traditional BF BOF and BF BOF with CCS) cannot be remapped: the change in their hot metal output scales the supply of slag for cement, and the converter scrap share lever acts only on them ('Steel Pathway Converter Flag').  The [steel module](industry-steel) supplies the category's process energy (the five heat bands, cooling, machine drive and other processes), its fuel feedstock use, its process CO<sub>2</sub>, and its change in production ('Percent Change in Production due to Policies' for this category is the change in total steel demand).  The category's import share, CCS, free allocation and new equipment capital cost also have their own equations that read the steel module.  Only facility HVAC, facility lighting and other nonprocess energy use the generic industry equipment structure.  As a result, the generic levers that change the fuel mix or efficiency of new process equipment (electrification, fuel switching, equipment efficiency standards) do not change steel production energy; steel policies act through the steel levers.  The module's inputs are in InputData/indst/_steel.

- **Cement and other nonmetallic minerals 239.**  The [cement module](industry-cement) supplies kiln fuel use, calcination and kiln CO<sub>2</sub>, cement CCS, the cement import response and the cement part of free allocation.  The rest of the category (for example lime, gypsum and ceramics) stays in the generic structure.  At the start of the run, the model splits the category's input data into the cement part and this residual ('Cement Carveout Share of Energy by Fuel', 'Cement Carveout Share of Process CO2'), so the category must contain cement.  It may also contain other nonmetallic minerals, which keep the generic treatment.  The module's inputs are in InputData/indst/_cement.  The module has two cement types ('Cement Type': portland cement and blended cement) and five substitute materials ('Cement Substitute Material': calcined clay, limestone, fly ash, slag, natural pozzolan).  These cannot be remapped, because equations name individual elements: slag and fly ash are the by-product materials ('Cement Byproduct Substitute Material'), and their supply follows blast furnace hot metal output and coal generation, so a region must enter by-product supply inputs (`CBSS`) that match its own steel and coal sectors (see [below](#settings-and-inputs-for-newer-structures)).  A region also sets the clinker content of each cement type and the BAU blended share (`CTI`), and the cost of raw meal substitutes (`CRMSC`).  This category's fuel emissions intensities ('Industrial Fuel Pollutant Emissions Intensities This Year' for 239) also serve as the combustion intensities for fuel burned in cement kilns, district heat, hydrogen production and carbon removal (geoengineering), so they should describe ordinary fuel combustion.

- **Chemicals 20.**  This category uses the generic structure, with the [chemicals module](industry-chemicals) adding changes in feedstock use ('Change in Industrial Feedstock Use due to Chemicals Levers'), changes in process CO<sub>2</sub> ('Change in Process Emissions due to Chemicals Levers'), electricity for electrified heat (in the 'heat above 1000 C' process) and a cap on the share of process CO<sub>2</sub> that can be captured ('Max Capturable Fraction of Industry CO2').  These terms are zero for every other category, except that the recycled feedstock option books its waste-sector CO<sub>2</sub> change and its capital cost to water and waste 36T39.  The module's inputs are in InputData/indst/_chemicals.  The credit settings `BFDCCS`, `BFSCCS` and `BFICApU` say how much reported CO<sub>2</sub> falls when bio feedstock replaces fossil feedstock, and a region must set them from its own greenhouse gas inventory rules (see [Industry - Chemicals](industry-chemicals#setting-the-credit-settings-for-another-region)).  `CCTSS` describes the design of the region's chemicals carbon contracts for difference (1 if plants pay back the excess when the carbon price passes the strike price, 0 if they don't).  This category's fuel emissions intensities are also used as the CO<sub>2</sub> intensity of heavy or residual fuel oil and of LPG in 'CO2 Emissions Intensity by Fuel for All Fuels'.

## Industrial Process Emissions Policies

There are 11 industrial process emissions policies.  They form the "Industry Process Emissions Policy" subscript, which is a subset of the "Policy" subscript.  The policies apply to 18 combinations of industry and policy, which form the "Industry by Process Emissions Policy" subscript.  Each policy lever represents a "bucket" of different technical strategies (summed up from a major EPA report, for non-CO<sub>2</sub> gases), and the exact composition of those buckets can change, as long as the following guidelines are respected:

- Each policy's name can be updated in the web interface.  Abatement potential and cost data can be updated in indst/PERAC.  This can represent a variety of differences in technical measures and approaches to broadly abate the same gas from the same industry.

- Each policy can only affect a specific set of industries (in the industry-specific equations for 'This Year Decrease in Process Emissions by Policy and Industry').  A new policy must affect those same industries, or a subset of them (e.g. by setting its potential to zero for the industry/industries you don't want it to affect).  The remapped policy cannot affect an industry that the original policy did not.

- The pollutant (greenhouse gas) affected by each policy cannot be changed, as this is part of model structure (in 'Industry Process Emissions Policy to Pollutant Mappings').

- The methane capture policy cannot be remapped, as it reduces the natural gas demand of the industry capturing the methane by the amount captured ('Change in Methane Captured by Industry').

- The livestock measures policy cannot be remapped, as its effects scale down with increasing use of the "shift from animal to nonanimal products" lever.

- The cement measures policy cannot be remapped.  Its lever ('Fraction of Cement Measures Achieved') is the clinker substitution lever of the cement module.  It lowers the clinker-to-cement ratio from its BAU value ('BCtCR BAU Clinker to Cement Ratio') toward the lowest achievable ratio ('MACtCR Minimum Achievable Clinker to Cement Ratio'), limited each year by 'CSPAbY Clinker Substitution Potential Available by Year'.  Its emissions reductions come from the lower clinker demand in the module, not from the PERAC cost curve: the PERAC reduction path for this policy is set to zero in the equations ('Reduction Achieved by Marginal Cost' and 'This Year Decrease in Process Emissions by Policy and Industry' for cement measures).  Regional data on clinker substitution therefore belong in the cement module inputs, not in PERAC.  See [Industry - Cement](industry-cement#clinker-to-cement-ratio-and-clinker-substitution). <!-- TODO: verify with the cement module owners: the non-BAU process emissions additions channel for cement measures ('Non BAU Process Emissions Additions at BAU Production Levels', off by default) is still live and would book additions to the non-cement residual of category 239 (the equation comment flags this for team review). -->

For example, you could consolidate all F-gas measures into a smaller number of levers (by default, four levers), or remap "Crop and Rice Measures" to a different policy that affects methane and nitrous oxide in the agriculture industry.

## Industrial Process

The 11 elements of the "Industrial Process" subscript are five heat bands (heat below 100 C, heat 100 to 200 C, heat 200 to 500 C, heat 500 to 1000 C, and heat above 1000 C), three other process uses (cooling, machine drive, and other processes), and three facility uses that are not part of the production process (facility HVAC, facility lighting, and other nonprocess).

- Industrial processes cannot be remapped.  The heat bands are defined by temperature in the model structure.  All five form the 'industrial heating process' subrange, which the clean industrial heat subsidies and thermal batteries use.  The two lowest bands form the 'low temperature heating process' subrange, where heat pump capital costs and heat pump cost learning apply.

- The eight process uses (the five heat bands, cooling, machine drive, and other processes) form the 'industrial process end use' subrange.  The steel and cement modules spread their energy across these process uses, while the three facility uses stay in the generic structure.

- Several equations use one element as a reference: 'heat above 1000 C' for the financing terms of the steel and cement modules and for chemicals electrified heat, and 'other processes' for the financing of industrial CCS equipment and of efficiency and waste heat recovery measures.

- Every industry's input data that is split by process (for example fuel use shares by process, equipment shareweights and capital costs), and every lever set by industry and process, must use these elements with their temperature meanings.

## Industrial Measures

The three elements of the "Measure Set" subscript are waste heat measures, process efficiency measures and industrial CHP conversion.

- Measure sets cannot be remapped.  Firms adopt each measure on payback through the same 'PAC Payback Acceptance Curve' structure, but each element has its own cost, saving and fuel equations: the two efficiency measures follow the slots defined in `indst/PEaWHRP`, and CHP conversion follows the structure on the [Industrial Combined Heat and Power](industry-chp) page.  A region may change what the slots in the first two sets mean in its input data, but not the CHP element.

## Cash Flow Entities

The nine cash flow entities (entities to whom the EPS can assign positive and negative cash flows) are: government, nonenergy industries, labor and consumers, foreign entities, electricity suppliers, coal suppliers, natural gas and petroleum suppliers, biomass and biofuel suppliers, and other energy suppliers.

- Cash flow entities cannot be remapped.  The finances of the five energy-supplying cash flow entities are structurally linked to the sales and prices of associated fuels.  The other four broad entities also have model structure defining aspects of their cash flows.  For example, tax revenues go to the "government" and the labor fraction of operations and maintenance costs goes to "labor and consumers."

## Building Type

The four elements of the "Building Type" subscript are: urban residential, rural residential, commercial, and data centers.

- The urban residential, rural residential, and commercial building types may be remapped freely, as long as the resulting categories are non-overlapping and, together with data centers, encompass all buildings.  For example, the "urban residential" subscript can be remapped to "residential" and contain data for all residential buildings, without regard to an urban/rural split.  The "commercial" buildings subscript could be split into two types of commercial buildings, such as "private nonresidential buildings" and "public nonresidential buildings."  Keep in mind that building fuel prices come from the sector prices in fuels/BFPaT: urban and rural residential buildings pay the residential buildings sector price, and commercial buildings and data centers pay the commercial buildings sector price.  The sector totals group the building types the same way.  A remapped type should therefore stay on the residential or commercial side it was assigned to.

- Data centers should not be remapped to another kind of building.  Their BAU energy use is electricity only, read from 'BDCL BAU Data Center Load' (low, mid or high growth, chosen by 'DCLGA Data Center Load Growth Assumption') rather than from 'BCEU BAU Components Energy Use'.  Their on-site generation comes from the BDCBtMC inputs, they are a separate electricity customer group with their own electricity price, and the rebate, device labeling, contractor training and distributed solar carve-out policies do not apply to them.  See [Buildings Sector - Main](buildings-sector-main).  If a region's commercial building data already include data centers, either remove the data center load from the commercial data or leave the data center inputs at zero, so the load is not counted twice. <!-- TODO: verify that a run with all data center inputs (BDCL, BDCBtMC) at zero is clean for a region without data center data. -->

## Building Component

The six elements of the "Building Component" subscript are: heating, cooling and ventilation, envelope, lighting, appliances, and other components.

- Heating, cooling and ventilation, and envelope cannot be remapped.  Envelope improvements are structurally used as a multiplier that reduces the energy demand of heating and cooling systems.  (The "heating" subscript here represents heating the air in a building, not operating a water heater.  Water heaters are part of the "appliances" subscript.)  Envelope elements themselves do not consume energy.

- The lighting, appliances, and "other components" subscripts can be remapped freely, so long as the total amount of energy used in buildings (except to operate industrial machinery or electricity generation equipment) is equal to the sum of the energy used by all of the "building component" subscript elements.  For example, it would be possible to remap "appliances" to "cooking equipment," so long as the energy used by all non-cooking appliances were added to the "other components" category.

## Vehicle Type and Cargo Type

The six elements of the "Vehicle Type" subscript are: LDVs, HDVs, aircraft, rail, ships, and motorbikes.  The two elements of the cargo type subscript are: passenger and freight.

- Vehicle types can be remapped freely within the same cargo type.

- If remapping a freight vehicle to a passenger vehicle, or vice versa, you must remember to use different units (e.g. passenger-miles or freight ton-miles) in various input variables for that one vehicle type, and you must update WebAppData to switch the vehicle type from the passenger travel demand graph to the freight travel demand graph (or vice versa) without changing the output variable name.

- No special handling is required when remapping between a non-road and an on-road vehicle mode, but you may wish to check to ensure the LCFS policy is correctly set to cover or exclude the remapped vehicle type in trans/BVTStL.

## Fuels

Fuels appear in a variety of subscripts, including "All Fuels" and sector-specific fuel subscripts, such as "Industrial Fuel" or "Transportation Fuel."

- Fuels are structurally assigned to specific cash flow entities (producers), as well as to specific sectors and equipment types (consumers).  Any changed fuel must be produced by the same cash flow entity and used by the same sectors as the original fuel.  For example, "biofuel gasoline" may represent corn ethanol, cellulosic ethanol, or some other sort of liquid biofuel used in on-road vehicles, by changing its properties in variables such as fuels/PEI and fuels/BFPaT.

- If the remapped fuel is used in the same sectors but in different types of equipment, this may necessitate changes in numerous variables in the relevant sector.  For example, remapping "biofuel gasoline" to "bio-jet fuel" would require changes in the transportation sector that specify which fuel types different vehicle technologies and vehicles may use.  This is likely to be even more difficult in other sectors, such as electricity supply and industry.  Therefore, it is strongly recommended that the remapped fuel be one used by the same types of equipment or industries as the original fuel.

## Hydrogen Production Pathway

The hydrogen production pathway subscript includes seven pathways: electrolysis with grid electricity, electrolysis with guaranteed clean electricity (dedicated off-grid generation; in the U.S. EPS, onshore wind and solar PV), natural gas reforming, natural gas reforming with CCS, coal gasification, biomass gasification, and hydrocarbon partial oxidation.

- Four pathways have roles written into the equations, and they cannot be remapped to a different kind of production: electrolysis with guaranteed clean electricity (the only pathway that serves green hydrogen demand), natural gas reforming with CCS (the only pathway with carbon capture equipment), natural gas reforming (the reference cost for the hydrogen contract for difference), and electrolysis with grid electricity (the pathway that provides demand response).

- Coal gasification, biomass gasification, and hydrocarbon partial oxidation may be remapped by changing the input data.  Because the pathway choice is cost-driven, the replacement needs its own values in the `hydgn` inputs: fuel intensity (FIoHP), capital and operating costs (HPEC, HPEO, HPVOS), percent excess capacity (HPPECbP), start-year capacity (SYAHPC), BAU subsidy and subsidy duration (BSfHPbP, HPSD), shareweight (HPS), the low carbon flag (HPQaLC), measured pollutant emissions (HPPEI, or -1 where emissions are calculated from fuel use), water use (WCoHPbP), and the industries that receive its capital spending (SoHPCCbRIC).  The spread of production costs for these pathways is also taken from a matching power plant type ('Normalized Standard Deviation of Dispatch Costs Mapped to Hydrogen Production Pathways': hard coal plants for coal gasification, biomass plants for biomass gasification, and heavy or residual fuel oil plants for hydrocarbon partial oxidation), so a remapped pathway should use a fuel similar to its original one.  See [Hydrogen Supply](hydrogen-supply).

## Land Use Policy

The six land use policies are a subset of the "Policy" subscript and also are used in the "Land Use Policy" subscript  The elements are: forest set asides, afforestation and reforestation, forest management, avoid deforestation, peatland restoration, and forest restoration.

- All of the land use policies except "forest management" can be freely remapped, so long as the new policy preserves or changes land in a way that continually reduces emissions or sequesters CO<sub>2</sub> relative to the BAU case *on all lands that have been affected by the policy in any prior year of the model run*.  For example, "afforestation and reforestation" introduces trees to a certain number of acres per year, but all of the acreage that has been afforested sequesters CO<sub>2</sub> every year, as the trees continue to grow.  These land use policies are structurally set up to function this way.

- The "forest management" policy can be freely remapped, so long as the new policy only reduces emissions or sequesters CO<sub>2</sub> on lands that are targeted by that policy in that year.  Any lands that were targeted in prior years *do not continue to abate emissions*, unless those lands are freshly targeted by the policy.  For example, a policy of bringing goats to eat invasive plants and keep their population in check could be represented, as long as the invasive species soon returns (in a year or two) if the goats cease to be brought to a previously-grazed area.

- Land use policies were designed to facilitate remapping, and also, there is the expectation that no EPS deployment is likely to use all of the available subscript elements.


## Settings and Inputs for Newer Structures

Some structures need inputs that a region must set or keep, though no subscript element is remapped.  Each item names the page that describes the mechanism.

- **Industrial CHP** ([Industrial Combined Heat and Power](industry-chp)).  A region replaces the start-year fuel, generation and useful heat in `indst/ICHP` (`SYICFU`, `SYICEG`, `SYICUHO`) with its own statistics, and sets the grid sales share (`SoICGStG`), the eligible processes (`ICEP`) and the technical potential (`ICTPS`).  The structure assumes that industrial electricity in `indst/BIFU` is electricity bought from the grid and that fuel burned in industrial CHP is already part of industrial fuel use.  If a region's BIFU electricity includes what plants make for themselves, grid demand is overstated and lost CHP output is counted twice, so take that electricity out first.  Leaving `SYICFU` at zero turns off the accounting for existing CHP; the conversion levers then start from no CHP.  Setting `ICTPS` to zero for an industry allows no conversion there.

- **District heat CHP** ([District Heating](district-heating)).  `dist-heat/BESSDHC` is 1 for the power plant types that supply district heat CHP.  When those plants generate less than in the BAU case, the share of district heat from CHP falls in proportion, and dedicated heat plants burn more fuel.  All zeros (the U.S. setting) means power plant generation has no effect on the CHP share.  That is right only where district heat CHP is not in the modeled power plant fleet.  Where it is, zeros keep CHP heat flowing after its plants have retired.

- **Chemicals credit settings and contract for difference** ([Industry - Chemicals](industry-chemicals#setting-the-credit-settings-for-another-region)).  `BFDCCS` and `BFSCCS` are the shares (0 to 1) of the downstream and plant stack CO<sub>2</sub> that the inventory stops counting when bio feedstock replaces fossil feedstock, and `BFICApU` is the waste incineration CO<sub>2</sub> avoided, in grams per BTU of fossil feedstock replaced.  If the inventory's method can't be established, enter zero: the feedstock switch is still modeled and paid for, but it cuts no reported CO<sub>2</sub>.  A value that is too high credits cuts the inventory would not show.  `CCTSS` is 1 for two-sided contracts, 0 for one-sided ones, and 1 where the region has no contract program.

- **Cement types and by-product supply** ([Industry - Cement](industry-cement), [Blended Cement and Raw Meal](blended-cement-and-raw-meal)).  `CTI` holds the clinker content of each cement type and the BAU blended share.  The model uses only the ratio of policy to BAU clinker content, applied to the region's own `BCtCR` ratio.  With both clinker contents at zero, the blended share and Portland additions levers do nothing.  `CBSS` holds the slag and fly ash ground into each ton of cement today, and the additional supply cement could draw on (such as imports).  Fly ash and slag follow coal generation and blast furnace hot metal output relative to BAU, and calcined clay fills any shortfall.  Without data on additional supply, enter zero, and the limit binds fully.  `CRMSC` is the net cost per ton of limestone replaced in raw meal, and `CSMI` holds the cost, heat and share of each substitute material.

- **CO2 storage** ([Carbon Capture and Sequestration (CCS)](ccs)).  A region enters its yearly injection capacity, in metric tons of CO<sub>2</sub>, in `BCSIC`.  This depends on the region's storage geology and projects, so U.S. values should not be carried over: they grow large enough that the limit would rarely matter.  A region with no storage of its own can enter zero.  Every captured ton then pays the backstop cost, or the base cost times the highest multiplier if that is lower.  `CSCbU` holds the cost multiplier by share of capacity used (a GCAM-based judgment that can be kept), the backstop cost (the price of the outside option, such as shipping CO<sub>2</sub> abroad) and the price adjustment time.  A backstop cost below the region's base transport and storage cost is ignored.  A multiplier of 1 at every level of use turns the limit off.  The limit raises cost only: capture that does not respond to price can exceed capacity and still counts as stored.

- **Labor market** ([Input-Output Model](io-model)).  'BELMO Boolean Enable Labor Market Offset' switches the offset (on by default).  A region supplies its own BAU unemployment rate (`BUR`).  Where much work is informal, use a broader measure that counts people who want more hours, because a low headline rate makes the job market look too tight and removes too much of a policy's job gain.  The minimum unemployment rate in `LMPR` must be above zero.  For a state or province, the Region tab of the `LMPR` workbook adds workers who move in from the rest of the country.  The pay, employer and workforce responses (`LMPR`) and the adjustment time (`LMAT`) rest mostly on U.S. and cross-country studies and should be reviewed.

- **Remanufacturing** ([Remanufacturing](remanufacturing)).  A region supplies the six inputs in `indst/REM`: technical potential, price discount and imported share by industry, the displacement ratio, the material inputs per dollar of remanufactured sales, and the share of steel recovered from scrapped products.  The potentials matter most, because the levers are shares of them: a potential of zero means the levers do nothing for that industry.  The workbook has U.S. and China potentials.  A displacement ratio of 1 assumes each remanufactured product replaces one new product; a lower ratio means buyers purchase more in total.

- **Surplus by-product gas** ([Industry - Fuel Choice](industry-fuel-choice#selling-surplus-gas)).  `SoSBGS` sets the share of surplus by-product gas that each industry sells into the national gas supply (1 for every U.S. industry).  Use a lower value, down to zero, for industries with no route to the gas network.  Gas that is not sold is flared at the plant (its CO<sub>2</sub> is counted there) or, for captured methane, destroyed.

- **Electricity pollutant emissions intensity improvement** ([Fuels](fuels)).  The rates for electricity in `fuels/PEIIR` are a yearly series by power plant type for each pollutant, entered on the Electricity Rates tab.  Enter zero where no improvement is expected, as the U.S. data do.  A pollution control program can be entered as high rates in the years it runs and zero afterward.  The rate in a year's column shows up in the next year's emissions intensity.

---
*This page was last updated in version 5.0.0.*
