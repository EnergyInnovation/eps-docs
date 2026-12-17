---
title: Hydrogen Supply
---

## General Notes

The Hydrogen Supply sector is one of three sectors in the Energy Policy Simulator (EPS) that produce an energy carrier used by other sectors.  The other two energy carrier supply sectors are [Electricity](electricity-sector-main) and [District Heating](district-heating). All three energy carrier supply sectors produce a quantity of energy (hydrogen, electricity, or district heat) determined by the demand for these energy carriers in all of the sectors of the EPS, with the largest demand coming from the [Transportation](transportation-sector-main), [Buildings](buildings-sector-main), and [Industry](industry-ag-main) sectors.

(Secondary petroleum products can be produced in the [Industry](industry-ag-main) sector and used in various sectors, but this production is not wholly based on domestic demand, given international markets and [fuel imports/exports](fuels), so the term "energy carriers" in the EPS only refers to electricity, district heat, and hydrogen.)

All calculations for hydrogen supply (Policy case, BAU case, and cash flow) are handled on one sheet in the Vensim model.  The sheet has a Policy Scenario section, a BAU Scenario section with the same structure, and a Hydrogen Cash Flows section.  As is the case for other sectors, the documentation here only discusses the policy case and cash flow, not the BAU case.  Most policy-case variables named below have a twin with the prefix 'BAU' that uses the BAU inputs and none of the hydrogen policy levers, and the cash flows are the difference between the two.

The sheet follows this order.  We first total the demand for hydrogen and split it into three grades (green, low carbon, and other).  We then meet each grade with hydrogen plants that already exist, and build new plants for what is left over.  The cost of new plants sets the price of hydrogen that buyers see.  Fuel use, emissions, capital spending, and cash flows follow from how much each production pathway produces.

## Hydrogen Production Pathways

Hydrogen, H<sub>2</sub>, is a colorless, flammable gas that produces water vapor (H<sub>2</sub>O) when it burns. As hydrogen combustion doesn't have any direct carbon dioxide (CO<sub>2</sub>) emissions, the contribution of hydrogen to global warming depends on the manner in which the hydrogen was produced.

Today, [according to the International Energy Agency](https://webstore.iea.org/download/direct/2803), roughly 75% of the world's hydrogen is produced from natural gas, and 23% is produced from coal (with most coal-based hydrogen production occurring in China).  Most of the remaining 2% is produced as a byproduct of chlor-alkali electrolysis in the production of chlorine and caustic soda. Less than 0.1% of global hydrogen comes from water electrolysis -- that is, using electricity to split water into H<sub>2</sub> and O<sub>2</sub> gases. Producing hydrogen using zero-carbon electricity, or another zero-carbon pathway, is necessary for hydrogen to be a key technology that supports net zero emissions economy-wide.

The EPS has seven hydrogen production pathways, the elements of the 'Hydrogen Production Pathway' subscript:

- electrolysis (grid electricity)
- natural gas reforming (grey H<sub>2</sub>)
- coal gasification (black H<sub>2</sub>)
- biomass gasification
- hydrocarbon partial oxidation (another form of grey H<sub>2</sub>)
- electrolysis with guaranteed clean electricity (green H<sub>2</sub>)
- natural gas reforming with CCS (blue H<sub>2</sub>)

([Partial Oxidation](https://en.wikipedia.org/wiki/Partial_oxidation) is a less widely used process for hydrogen production in which hydrocarbons like natural gas, heavy fuel oils, or residue streams in refineries are converted into H<sub>2</sub> and CO. Some of the fuel is fully combusted to CO<sub>2</sub>.)

Each pathway is described by input data, which a region can change:

- 'FIoHP Fuel Intensity of Hydrogen Production': the energy of each fuel used per unit of hydrogen energy produced, by pathway and fuel.  Because it is a ratio of energies, it has no units.  Because it is given by fuel, one pathway can use several fuels (for example, steam reforming uses natural gas plus a little electricity).  In the U.S. EPS, the values come from NREL's *Hydrogen Pathways: Updated Cost, Well-to-Wheels Energy Use, and Emissions for the Current Technology Status of Ten Hydrogen Production, Delivery, and Distribution Scenarios* (2013), with the rate of improvement over time from the IEA's *The Future of Hydrogen* (2019) assumptions annex and partial oxidation data from El-Shafie et al. (2019).  The natural gas reforming rows are the exception: they come from NETL's *Comparison of Commercial, State-of-the-Art, Fossil-Based Hydrogen Production Technologies* (2022), Case 1, on a higher heating value basis (about 1.30 units of natural gas energy per unit of hydrogen energy), because the model counts hydrogen at its higher heating value.  The workbook's About tab says the other pathways still use the NREL ratios over a lower heating value of hydrogen and are flagged for staff review.
- 'SYAHPC Start Year Annual Hydrogen Production Capacity': the capacity of each pathway in the first year of the model, measured as annual production in BTU of hydrogen.  In the U.S. EPS, nearly all of it is natural gas reforming, and the total is set to match start-year industrial hydrogen demand from the industry inputs.  <!-- TODO: P1 hydgn/SYAHPC About: the About tab cites an EFI share but the cell is 0.5 x transport hydrogen demand (50/50 basis); reword once staff decide the basis -->
- Costs and plant characteristics, described in the sections on cost, capital, and operating expenses below.

Some pathways have a special role in the equations, and a region cannot freely swap them.

- 'electrolysis with guaranteed clean electricity' is the only pathway that serves green demand.  It draws its electricity from dedicated, new off-grid power plants (onshore wind and solar PV in the U.S. input data) rather than from the grid.
- 'natural gas reforming with CCS' is the only pathway that has carbon capture equipment, and the equations that cost and account for captured CO<sub>2</sub> name it.  Together with the green pathway, it makes up the low carbon tier in the U.S. input data (see "Choosing Grades and Pathways" below).
- 'natural gas reforming' is the reference pathway for the contract for difference lever, and its dispatch cost spread is taken from natural gas combined cycle plants.
- 'electrolysis' is the pathway whose spare capacity provides demand response to the grid.

Other pathways, such as [thermochemical water splitting](https://www.energy.gov/eere/fuelcells/hydrogen-production-thermochemical-water-splitting) (pink H<sub>2</sub>), can be substituted for the remaining pathways by changing the input data, as described on the page on [Remapping Subscript Elements](remapping). 

Note that the hydrogen supply sector represents _dedicated_ hydrogen production, not hydrogen produced as a byproduct of industrial operations aiming at producing a different product, so we don't include byproduct hydrogen from the production of chlorine and caustic soda in this sector of the model.

## Hydrogen Demand and Grades

Eight EPS sectors can demand hydrogen as a fuel: transportation, electricity, residential buildings, commercial buildings, industry, district heat and hydrogen, LULUCF, and geoengineering.  ('Hydrogen Demand by Sector' is zero for LULUCF.)  This only includes hydrogen purchased from hydrogen suppliers, not hydrogen produced and consumed within the same industrial facility.  Each sector's demand comes from its own sheet.  The electricity sector's demand is last year's fuel use of the hydrogen power plants, so that the hydrogen sector does not depend on this year's dispatch.  Industry's demand includes hydrogen bought through the fuel shifting levers ([Industrial Electrification and Hydrogen](industry-elec-and-hydrogen)) and for chemicals hydrogen injection ([Industry - Chemicals](industry-chemicals)).

We then divide each sector's demand into three grades:

- **Green** hydrogen, made by electrolysis with guaranteed clean electricity.
- **Low carbon** hydrogen, made by any pathway the region counts as low carbon.  The input 'HPQaLC Hydrogen Production Pathways Qualifying as Low Carbon' flags these pathways with a 1.  In the U.S. EPS, they are electrolysis with guaranteed clean electricity and natural gas reforming with CCS.  Regions should set the flags to match their own definition, as the input workbook's About tab explains (for example, the European Union's definition in Directive (EU) 2024/1788, Article 2(11), or the tiers of the U.S. 45V credit).
- **Other** hydrogen, made by any pathway.

The grade shares by sector are 'Green Share of Hydrogen Demand by Sector' and 'Low Carbon Share of Hydrogen Demand by Sector'.  Each is the largest of three things:

1. A fixed share from input data ('SoHDTiGaLCbS Share of Hydrogen Demand That is Green by Sector', and the matching low carbon input).  In the U.S. EPS, these are zero for every sector.
2. The share required by a policy lever: 'Required Green Share of Hydrogen Demand by Sector' and 'Required Low Carbon Share of Hydrogen Demand by Sector' (and the industry versions).  See [Required Clean Hydrogen Shares](required-clean-hydrogen-shares).  Each sector's lever, and each industry category's lever, has its own entry in the policy implementation schedule, so the phase-in can differ by sector and by industry.
3. A share that buyers choose on price, described next.

The low carbon share is capped so that the green and low carbon shares together never exceed 100% of a sector's demand, so the green requirement is met first.  The shares for the electricity sector also include the share required by electricity portfolio standards, described below.

The hydrogen demand of each grade, summed over sectors, is 'Green Hydrogen Demand' and 'Low Carbon Hydrogen Demand'.  'Other Hydrogen Demand' is 'Total Hydrogen Demand' less those two.  Each of these is domestic demand reduced by the share met by imports, plus exports of that grade (see "Imports and Exports").

<!-- TODO: screenshot may need replacement — the demand and pathway-split structure shown here was rebuilt; the view now shows hydrogen demand by sector and grade, and a separate allocation section for new capacity -->
![summing hydrogen demand and apportioning it by production pathway](/img/hydrogen-supply-DemandByPathway.png)

<!-- SCREENSHOT NEEDED: View "Hydrogen Supply" in EPS.mdl 5.0.0, sections "Hydrogen Demand by Sector and Grade" and "Choosing Hydrogen Grades on Price", showing 'Hydrogen Demand by Sector', 'Green Share of Hydrogen Demand by Sector', 'Low Carbon Share of Hydrogen Demand by Sector', 'Green Hydrogen Demand', 'Low Carbon Hydrogen Demand' and 'Other Hydrogen Demand'. Suggested filename: hydrogen-supply-GradeShares.png -->

### Buyers Choosing a Grade on Price

Clean hydrogen costs more than other hydrogen unless it is subsidized.  A buyer that earns a credit for using clean hydrogen may therefore choose it voluntarily.  'Clean Hydrogen Buyer Credit by Sector' is zero in every sector except industry.  In industry, it is the clean industrial heat production credit rate (the policy lever plus the BAU rate), averaged over last year's hydrogen use, counting only the use for industrial heating (heating earns the credit and feedstock does not).  See [Clean Industrial Heat Subsidies](clean-industrial-heat-subsidies).

For each of the green and low carbon grades, we take the buyer credit less the grade's premium over other hydrogen ('Green Hydrogen Premium' and 'Low Carbon Hydrogen Premium' are differences between the new-build costs of the grades, described below) and divide by a fraction of the cost of other hydrogen, 'Hydrogen Grade Choice Response Range' (0.25 in the model, a judgment value).  The result is limited between 0 and 1, and it is the share of demand that moves to the grade.  If the two shares together exceed 1, we scale both down.  The shares then enter the "largest of three things" comparison above.  The same shares set 'Clean Share of Industry Hydrogen Demand', which counts toward the clean heat credits' eligibility rules for industrial fuels.

### Electricity Portfolio Standards

Hydrogen power plants can count toward a renewable portfolio standard or clean electricity standard.  'Clean Hydrogen Share Required by Elec Portfolio Standards' makes the hydrogen those plants burn meet the same standard.  For the RPS, it is the legally required percentage times the larger qualification (a value from 0 to 1) of the two hydrogen plant types for that standard.  For the CES, it is the amount by which the CES requirement exceeds the RPS requirement on the same basis, because a CES includes the RPS.  The RPS-based share raises the green share for the electricity sector, and the CES-based share raises the low carbon share.  See [Renewable Portfolio Standard / Clean Energy Standard](renewable-portfolio-standard).

## Hydrogen Production Capacity

We track the capacity of each pathway as annual output (BTU of hydrogen per year), in two stocks.

- **Preexisting capacity** starts from 'SYAHPC' and retires each year according to 'PHERP Preexisting Hydrogen Equipment Retirement Profile', the share of the remaining preexisting capacity that retires each year, beginning with the first model year (2025 in the U.S. EPS).  The U.S. profile assumes an average equipment life of 20 years and a Weibull survival curve; the life comes from Spath and Mann, *Life Cycle Assessment of Hydrogen Production via Natural Gas Steam Reforming* (NREL, 2001).  The FoHERbA workbook (below) cites Erumban (2008), *Lifetimes of Machinery and Equipment: Evidence from Dutch Manufacturing*, for the survival curve.
- **Capacity installed during the model run** is tracked by the year it was built ('Model Run Vintage').  Each vintage retires according to its age, using 'FoHERbA Fraction of Hydrogen Equipment Retiring by Age', which comes from the same survival curve.

'Surviving Hydrogen Production Capacity' is the sum of the two stocks, and 'Hydrogen Production Capacity' adds the capacity built this year.  Capacity is never retired because it is idle or unprofitable.  Retirement follows the schedules above, so when demand for a pathway falls, its capacity stays in the stock and runs less.  'Hydrogen Production Capacity Factors by Pathway' is production divided by capacity.  We use it to scale subsidy payments to what plants actually produce.

<!-- SCREENSHOT NEEDED: View "Hydrogen Supply" in EPS.mdl 5.0.0, section "Cost-Driven Allocation of New Hydrogen Production Capacity and Stock Tracking" (policy and BAU), showing the stock tracking of preexisting capacity and of capacity installed during the model run, from 'Last Year Preexisting Hydrogen Production Capacity' to 'Hydrogen Production Capacity'. Suggested filename: hydrogen-supply-CapacityStocks.png -->

## Choosing Grades and Pathways: Existing Plants First, Then New Plants

For each grade we meet demand in two steps.  First we use capacity that survives from earlier years.  Then we build new capacity for the remainder.  The grades are handled in order: green, then low carbon, then other.

1. **Green.**  Green demand is met first from surviving capacity of electrolysis with guaranteed clean electricity ('Surviving Capacity Used for Green Hydrogen Production').  If demand is larger, 'New Green Hydrogen Production Capacity This Year' is the shortfall.  New green capacity is all electrolysis with guaranteed clean electricity, so there is no choice between pathways.
2. **Low carbon.**  Low carbon demand is met from the surviving capacity that is left after green demand, on the pathways flagged in 'HPQaLC' ('Surviving Capacity Used for Low Carbon Hydrogen Production').  If it is not enough, 'Total New Low Carbon Hydrogen Production Capacity This Year' is the shortfall.  The two totals ('Total Surviving Capacity Used for Low Carbon Hydrogen Production' and 'Total New Low Carbon Hydrogen Production Capacity This Year') add up the surviving capacity of electrolysis with guaranteed clean electricity and natural gas reforming with CCS by name, while the split among pathways reads the HPQaLC flags.  A region whose flags differ from those two pathways should check these totals.  <!-- TODO: model lead (V8): the low carbon totals name the two pathways instead of reading HPQaLC; if a region flags another pathway, its surviving capacity is not counted toward the total, and if it unflags one of the two, the total counts capacity the allocation cannot use, so low carbon demand can go unmet. Prose changes if the totals are rewritten to use the flags -->
3. **Other.**  Other demand is met from all the surviving capacity still unused, on any pathway, and any shortfall is built as new capacity ('Total New Other Hydrogen Production Capacity This Year').

**Existing plants.**  Where surviving capacity of several pathways competes for the same demand, we dispatch it from the cheapest plants to the most expensive, using an allocation function of the kind the model also uses for battery charging in the [electricity sector](electricity-sector-main).  The function leaves a soft edge, so a plant slightly more expensive than the marginal plant still produces some hydrogen.  The width of the edge for each pathway is its dispatch cost times a normalized standard deviation of dispatch costs, which we borrow from the electricity sector's plant types ('Normalized Standard Deviation of Dispatch Costs Mapped to Hydrogen Production Pathways').  The dispatch cost, 'Hydrogen Production Dispatch Cost', is the cost of new hydrogen from the pathway before subsidies, less capital and fixed operating costs (which are sunk for a plant that already exists) and less the production subsidy that the surviving plants actually receive this year.  Variable operating costs, fuel, and carbon costs stay in.  For natural gas reforming with CCS, the whole net capture cost also stays in, including the levelized capital cost of the capture equipment, which is sunk for an existing plant.  <!-- TODO: model lead (V8): 'Hydrogen Production Dispatch Cost' removes only 'Levelized Capital and Fixed OM Cost per Unit New Hydrogen Production', so blue hydrogen's dispatch cost keeps the levelized CCS capital cost inside 'Net CCS Cost per Unit New Blue Hydrogen Production'; confirm whether intended -->

**New plants.**  A new plant chooses its pathway by cost.  The share of new low carbon capacity, and the share of new other capacity, that each pathway gets is a logit function of the cost of new hydrogen from that pathway:

- 'New Low Carbon Hydrogen Production Capacity Shares This Year' and 'New Other Hydrogen Production Capacity Shares This Year' are each pathway's shareweight times an exponential of its cost, divided by the sum of the same quantity across pathways.  The low carbon version only counts pathways flagged in 'HPQaLC'.
- 'HPS Hydrogen Production Shareweights' sets the weights by pathway and year.  They are not caps: a pathway with a small weight can still gain a large share if it is cheap enough.  They are judgment values in the U.S. EPS (the weights of electrolysis with guaranteed clean electricity and of reforming with CCS are equal and follow an S-curve), and the HPS workbook's About tab gives the evidence used.  A weight of zero does exclude a pathway: in the U.S. input data, coal gasification, biomass gasification and partial oxidation have zero weight, so no new capacity is built on them.
- 'HPLC Hydrogen Production Logit Coefficient' controls how sharply shares respond to cost.  It must be negative, so that lower costs raise shares.  <!-- TODO: P1 hydgn/HPLC: the workbook is a copy of the industrial equipment logit coefficient (labelled IELC, source "none (to be set via calibration)"); the -20 value was not calibrated for hydrogen -->
- The costs used are 'Cost per Unit New Hydrogen Production', which includes subsidies, described next.  The cost is for a plant built this year, so a policy that lowers the cost of a pathway shifts new capacity toward it in the same year.

There is no limit on how much capacity can be built in a year, and no inertia in the shares, so the mix of new capacity responds immediately to cost changes.

<!-- TODO: screenshot may need replacement — the pathway shifting policy structure no longer exists in the model; this image shows the removed structure and should be dropped once staff approve -->
![hydrogen production pathway shifting policy](/img/hydrogen-supply-PathwayShifting.png)

<!-- SCREENSHOT NEEDED: View "Hydrogen Supply" in EPS.mdl 5.0.0, section "Hydrogen Production Dispatch Cost", showing 'Hydrogen Production Dispatch Cost', 'Hydrogen Production Dispatch Cost Parameters as Vector', 'Surviving Capacity Used for Low Carbon Hydrogen Production' and 'Surviving Capacity Used for Other Hydrogen Production'. Suggested filename: hydrogen-supply-DispatchCost.png -->

Production on each pathway this year, 'Hydrogen Production by Pathway', is the surviving capacity used plus the new capacity.  New capacity runs at full output in the year it is built.  'This Year Change in Hydrogen Produced by Pathway' is the change in production from last year.  It is for reference only, and no other calculation uses it: capital spending follows new capacity (see [Capital Expenditures](#capital-expenditures)).

## Cost of New Hydrogen Production

'Cost per Unit New Hydrogen Production' is the levelized cost of hydrogen from a new plant, in dollars per BTU of hydrogen ('Output Cost per Unit New Hydrogen Production' restates it in the region's output currency per kilogram).  We build it in three steps.

**Cost before CCS.**  'Cost per Unit New Hydrogen Production before CCS' is the sum of three terms.

- 'Levelized Capital and Fixed OM Cost per Unit New Hydrogen Production': the equipment capital cost divided by a discount factor that turns it into an annual cost, plus fixed operating cost, all multiplied by one plus the pathway's excess capacity.  The capital cost is 'Hydrogen Production Equipment CapEx', the input 'HPEC' reduced by the R&D lever ('RnD Hydrogen Capital Cost Perc Reduction').  The fixed operating cost is the input 'HPEC Hydrogen Production Equipment OpEx' times one minus 'HPVOS Hydrogen Production Variable OpEx Share'.  The discount factor, 'Discount Factor to Levelize Capital Costs', is one divided by 'Capital Recovery Factor for Hydrogen Producers', which comes from the cost of capital ('BCoHSC BAU Cost of Hydrogen Sector Capital') and the repayment period ('RPfFHSCC Repayment Period for Financed Hydrogen Sector Capital Costs').
- 'Variable OM Cost per Unit New Hydrogen Production': the variable share of operating cost.  We do not scale it by excess capacity, because it is paid on each unit produced.
- 'Fuel and Feedstock Cost per Unit New Hydrogen Production': for each pathway, the sum over fuels of the fuel intensity ('FIoHP') times the fuel's price ('Hydrogen Fuel Cost per Unit Energy').  That price is the district heat and hydrogen sector's pretax price for the fuel, after any fuel price deregulation or policy-driven price change, plus fuel taxes and carbon tax for the sector (see [Fuels](fuels)), and it cannot be negative.  Electrolysis with guaranteed clean electricity is the exception.  It uses its total fuel intensity (all electricity) times 'Off Grid Electricity Cost per Unit Energy', the cost of the new off-grid wind and solar that serve it, weighted by the shares in which they are built, plus the cost of transmission converted to an annual cost.  <!-- TODO: verify: 'Off Grid Electricity Cost per Unit Energy' is defined on the Industry - Main view and is shared with thermal batteries; confirm which page should carry its description -->

The excess capacity factor 'HPPECbP Hydrogen Production Percent Excess Capacity by Pathway' is the share by which a plant must be larger than its average output.  Capital and fixed operating costs are per unit of full-load capacity, so a plant that runs part of the time needs one plus HPPECbP units of capacity per unit of annual output (HPPECbP equals one divided by the capacity factor, minus one).  The same factor scales capital and operating spending in the cash flows, so the choice and the cash flows see the same utilization.  <!-- TODO: P1 N32: the electrolysis capacity factor basis (HPPECbP 0.735 for green electrolysis, a capacity factor of 0.576, although the source plant is stated at 0.51) is unresolved -->

**Capture costs for blue hydrogen.**  For natural gas reforming with CCS only, 'Cost per Unit New Hydrogen Production Before Subsidies' adds 'Net CCS Cost per Unit New Blue Hydrogen Production' to the cost before CCS.  The net cost is the cost of capture and storage less the carbon tax rebate on the captured CO<sub>2</sub> (see "Carbon Capture on Blue Hydrogen").

**Subsidies.**  'Cost per Unit New Hydrogen Production' is the cost before subsidies, less the production subsidy ('Subsidy for Hydrogen Production by Pathway') times 'Discount Factor to Levelize Subsidy', less the capital grant ('Capital Subsidy per Unit New Hydrogen Production').  The production subsidy is paid per unit produced for a limited number of years, so we convert it to an equivalent annual amount over the plant's repayment period: 'Discount Factor to Levelize Subsidy' is the present value of the payments over the subsidy duration divided by the present value over the repayment period, capped at 1.  The capital grant is levelized in the same way as capital cost.  See "Subsidies and Cash Flows" below.

The same quantities by grade give 'This Year Green Hydrogen Cost', 'This Year Low Carbon Hydrogen Cost', and 'This Year Other Hydrogen Cost'.  Green is the cost of electrolysis with guaranteed clean electricity.  Low carbon and other are the costs of the pathways weighted by their shares of new capacity for the grade, as in the logit above.  The weights do not depend on how much of the grade is demanded, so the price of a grade cannot feed back on buyers' choice of grade through the production mix.

<!-- SCREENSHOT NEEDED: View "Hydrogen Supply" in EPS.mdl 5.0.0, sections "Cost of New Hydrogen Production before CCS", "CCS Cost of New Blue Hydrogen Production" and "Levelized Cost of New Hydrogen Production", showing the chain from 'Levelized Capital and Fixed OM Cost per Unit New Hydrogen Production' to 'Cost per Unit New Hydrogen Production'. Suggested filename: hydrogen-supply-LevelizedCost.png -->

## The Price of Hydrogen

The price that each sector pays for hydrogen follows the modeled cost of new hydrogen rather than a fixed price path.  This lets production subsidies, the carbon tax, carbon capture credits, and the clean hydrogen requirements reach every buyer.

**Cost by sector.**  'This Year Hydrogen Cost by Sector' is the cost of the three grades weighted by the sector's grade shares: green share times green cost, plus low carbon share times low carbon cost, plus the rest times other cost.  'This Year Industry Hydrogen Cost' is the industry sector's value.  The input 'BAEPAbCiPC Boolean Are Energy Prices Affected by Changes in Production Costs' for hydrogen is 1 in the U.S. input data.  The setting 'Toggle Whether Policies Affect Energy Prices' for hydrogen turns off the effect of policy on the price paid by sectors other than industry.

**Industry.**  Industry buys at the modeled cost in the same year.  'Industrial Fuel Cost per Unit Energy' for hydrogen is 'Hydrogen Cost Paid by Industry Category' plus taxes and subsidies.  Every industry pays the blended cost of the industry sector, except iron and steel, which pays for the clean hydrogen it is required to use at the cost of that grade.  When industry chooses new equipment, the model looks ahead at fuel prices.  For hydrogen it uses 'Smoothed Industry Hydrogen Cost', an average over two years of each grade's cost, weighted by the industry sector's grade shares, so a one-year swing in cost does not change equipment choices (see [Industry - Fuel Choice and Equipment Costs](industry-fuel-choice)).  <!-- TODO: staff to confirm: the requirement levers by industry raise the blended price paid by every industry except steel, not only the industry with the requirement; the web app text describes the price as the one the industry pays -->

**Other sectors.**  Other sectors buy at last year's cost, to avoid a loop with this year's hydrogen use.  In the BAU case, the hydrogen price for sector S in a future year is the previous year's modeled BAU cost for the sector ('Last Year BAU Hydrogen Cost by Sector') plus the difference between the input price for sector S and the input industry price (both from 'BFPAT BAU Pretax Fuel Price by Sector').  We use the input prices only for these differences, which represent delivery costs that vary by sector.  In the policy case, the price is the BAU price plus 'Last Year Change in Hydrogen Cost by Sector', the policy cost less the BAU cost, which flows through 'Change in Baseline Energy Costs' on the [Fuels](fuels) sheet.  If the input price for a sector is zero (the sector does not use hydrogen), the price stays zero.

Because the cost of new hydrogen includes subsidies, the carbon tax on hydrogen-sector fuel, and the carbon tax rebate on captured CO<sub>2</sub>, these reach the price for all buyers.  The carbon tax on hydrogen-sector fuel is charged at the rate for the district heat and hydrogen sector ('Hydrogen Fuel Carbon Tax Amount per Unit Energy', which uses the taxable gases in 'BPTbCP' and 'PTbCP').  It is separate from any tax the buyers pay on the hydrogen they use, which is described on the [Fuels](fuels) sheet.

## Imports and Exports

**Imports.**  'Share of Domestic Hydrogen Use Met by Imports' is hydrogen imports divided by total hydrogen use, from the fuel trade ledger on the [Fuels](fuels) sheet (capped at 1).  We use last year's share ('Last Year Share of Domestic Hydrogen Use Met by Imports') because this year's imports depend on this year's hydrogen use.  The first year uses the BAU ledger.  Imported hydrogen is made abroad, so its energy use and emissions are not counted in the region.  We reduce the domestic hydrogen that the region's plants must produce by this share, for the total and for each grade.  'Output Hydrogen Supplied to Sector by Pathway' is domestic production only.  In the U.S. EPS, BAU hydrogen imports are zero, so the share is zero unless a policy changes the ledger.

**Exports.**  Only the clean grades are traded: 'Hydrogen Export Grade' has two elements, green hydrogen exports and low carbon hydrogen exports.  Ordinary hydrogen and its derivatives trade within the chemicals industry instead.  Exports of each grade add to the demand for that grade, so the hydrogen sector builds capacity for them, and they are booked in the fuel export ledger ('Change in Fuel Exports due to Hydrogen Export Demand', on the Fuels sheet).

- BAU exports by grade come from 'BHEbG BAU Hydrogen Exports by Grade'.  World demand for imports of each grade comes from 'WHIDbG World Hydrogen Import Demand by Grade'.  Their ratio is the region's market share in BAU.
- In a policy case, exports respond to the change in the grade's production cost relative to the world hydrogen price ('IMFPbFT International Market Fuel Price by Fuel Type').  'Hydrogen Export Attractiveness Ratio' is one plus the cost change divided by the world price, limited to at least 0.01 and raised to the power of minus 'HEPE Hydrogen Export Price Elasticity'.  'Target Percent Change in Hydrogen Exports' then applies the market share formula that the model uses for exports of other goods.  Exports move toward the target over 'HERT Hydrogen Export Response Time', which is four years in the U.S. input data.
- If the region has no exports of a grade in BAU, the formula can never produce exports of it, so a region that wants exports to respond to policy should include a small BAU market share.

In the U.S. EPS, the export inputs are built from the IEA *Global Hydrogen Review 2025* (project counts for 2030 world trade) and the Blue Point low carbon ammonia project, with a placeholder elasticity of 2.4 borrowed from the chemicals export elasticity.  The workbook lists its other sources and caveats, including that energy used to convert hydrogen to ammonia for shipping is not included.

## Fuel Use and Emissions

To calculate fuel use, we multiply the hydrogen produced by each pathway by its fuel intensity ('Hydrogen Sector Fuel Use by Pathway').  Adding the fuel used to power carbon capture (see below) and, for green hydrogen made with dedicated biomass or municipal solid waste plants, the fuel burned there ('Fuel Use for Green Hydrogen Production'), yields 'Hydrogen Sector Fuel Use'.

<!-- TODO: screenshot may need replacement — fuel use by pathway now multiplies production by a fuel intensity input (FIoHP), replacing the efficiency and fuel mapping inputs -->
![hydrogen sector fuel use](/img/hydrogen-supply-FuelUse.png)

<!-- TODO: screenshot may need replacement — total fuel use now includes the fuel used for carbon capture, and the rest of the structure was rearranged -->
![hydrogen sector fuel use](/img/hydrogen-supply-TotalFuelUse.png)

Next we multiply fuel use by pollutant emissions intensities to obtain the direct pollutant emissions from hydrogen production, and we convert them to units of CO<sub>2</sub>e using global warming potentials (GWP).  We use the pollutant emissions intensities (mass of pollutant per energy unit of a given type of fuel burned) from the industry sector, as hydrogen production uses industrial equipment ('Hydrogen Sector Pollutant Emissions' reads the cement industry's values as a stand-in; the intensities come from one input by pollutant and fuel and are the same for every industry category, so the choice of category does not change the result).  The CO<sub>2</sub> captured on blue hydrogen is subtracted from the natural gas CO<sub>2</sub>.  We also total the electricity use by the hydrogen supply sector.  The part of it that is not served by the dedicated off-grid plants is fed into the total electricity use on the [Cross-Sector Totals](cross-sector-totals) sheet.

<!-- TODO: screenshot may need replacement — the emissions structure now has an adjustment for pathways with measured plant emissions and subtracts captured CO2 -->
![total emissions and electricity use](/img/hydrogen-supply-TotEmissions.png)

### Measured Plant Emissions

Treating all fuel as combusted in an industrial boiler does not describe a hydrogen plant well for every pollutant.  The input 'HPPEI Hydrogen Production Pollutant Emissions Intensity' gives measured emissions, in grams of pollutant per kilogram of hydrogen, by pathway and pollutant.  A value of -1 means that the pathway has no measured value, and the model keeps the combustion factors for that pollutant.  Where a measured value is present (zero or above), 'Hydrogen Sector Pollutant Emissions Adjustment for Measured Pathways' removes the fuel use times the combustion factor and adds the production times the measured value.  CO<sub>2</sub> always stays on the model's carbon balance, so the capture logic acts on it.

In the U.S. EPS:

- Natural gas reforming uses the capacity-weighted averages of the existing stand-alone steam methane reforming fleet (32 plants, 2014 National Emissions Inventory) for VOC, CO, NOx, PM10, PM2.5, and SO<sub>2</sub>, from Sun et al. (2019), *Criteria Air Pollutants and Greenhouse Gas Emissions from Hydrogen Production in U.S. Steam Methane Reforming Facilities*, Environmental Science & Technology 53, supporting information table S6.
- Natural gas reforming with CCS and coal gasification use new-plant values from NETL (2022), *Comparison of Commercial, State-of-the-Art, Fossil-Based Hydrogen Production Technologies* (DOE/NETL-2022/3241).  For reforming with CCS, the whole-plant totals replace the combustion factors on the fuel burned for capture as well.
- Pathways without a source (both electrolysis pathways, biomass gasification, and partial oxidation) and the gases CH<sub>4</sub> and N<sub>2</sub>O keep the combustion factors.

<!-- SCREENSHOT NEEDED: View "Hydrogen Supply" in EPS.mdl 5.0.0, section "Measured Plant Emissions of Hydrogen Production" (policy and BAU), showing 'HPPEI Hydrogen Production Pollutant Emissions Intensity', 'Hydrogen Production Combustible Fuel Share by Pathway' and 'Hydrogen Sector Pollutant Emissions Adjustment for Measured Pathways'. Suggested filename: hydrogen-supply-MeasuredEmissions.png -->

### Water Use

'Water Consumed by Hydrogen Plants' is production by pathway times the water consumption intensity 'WCoHPbP Water Consumption of Hydrogen Production by Pathway'.  It is an output only, and it does not affect other calculations.  In the U.S. EPS, the intensities come from RMI, *Hydrogen Reality Check: Distilling Green Hydrogen's Water Consumption* (2023), exhibit 1.  <!-- TODO: P1 hydgn/WCoHPbP: the About tab notes are copied from the subsidy duration workbook and should be rewritten -->

## Carbon Capture on Blue Hydrogen

For natural gas reforming with CCS, the fuel burned makes CO<sub>2</sub>, and a share of it is captured.  'This Year Pollutants Sequestered by Hydrogen Sector' (on the [CCS](ccs) sheet) multiplies the fuel use of this pathway, plus the fuel used to power the capture, by the CO<sub>2</sub> emissions intensity of each fuel and by the capture potential 'CCP CO2 Capture Potential by Hydrogen Sector'.  The fuel for capture uses last year's sequestration, which breaks a loop.  'Amount of CO2 Sequestered by Hydrogen Sector' restates it in tons of CO<sub>2</sub>e.

In the cost of new blue hydrogen, we express the same quantities per unit of new hydrogen:

- 'CO2 Captured per Unit New Blue Hydrogen Production': the CO<sub>2</sub> from the pathway's fuel intensity, times the capture potential, times 'Capture Fuel CO2 Multiplier for Blue Hydrogen', which adds the CO<sub>2</sub> from the fuel used to run the capture.
- 'CCS Cost per Hydrogen Sector Ton Sequestered': the levelized capital cost of capture equipment (using the same discount factor as hydrogen plant capital), plus operating and maintenance cost, plus transportation and storage cost net of subsidies, plus the cost of the energy used to capture each ton.  It is never negative.
- 'CCS Cost per Unit New Blue Hydrogen Production': the cost per ton times the tons captured per unit of hydrogen.
- 'Carbon Tax Rebate per Unit New Blue Hydrogen Production': the captured CO<sub>2</sub> times the carbon tax rate for the district heat and hydrogen sector.  The carbon tax is charged on all of the fuel's CO<sub>2</sub>, and the rebate returns the tax on the captured part, so this lowers the cost.  The cash flows use the same rate on the tons actually sequestered ('Hydrogen Sector Carbon Tax Rebate due to CCS').

The cost of capture equipment falls with cumulative CO<sub>2</sub> sequestered, using the same learning curve as for other sectors.  The hydrogen sector counts toward the total that drives this learning (see [Endogenous Learning](endogenous-learning) and [CCS](ccs)), and the user-selected R&D settings for CCS capital cost and fuel use apply.

Transportation and storage costs for hydrogen sector CO<sub>2</sub> are the region's per-ton cost after the storage limit ('CCS Transportation and Storage Costs after Storage Limit', which rises as the CO<sub>2</sub> injected nears the region's yearly injection capacity; see [CCS](ccs#cost-rising-as-injection-nears-capacity)) less the base subsidy from input data, times one minus the policy lever 'Perc Subsidy for Hydrogen Sector CCS Transport and Storage Costs', and never below zero.  A higher storage cost therefore raises the cost of new blue hydrogen and shifts new capacity away from it.  No other per-ton CCS subsidy is paid to the hydrogen sector.  Support for capture itself is represented by the hydrogen production subsidy (see below).  In the U.S. EPS, the production subsidy row for blue hydrogen stands in for the 45Q tax credit, according to the notes in the 'BSfHPbP' workbook, which also notes that the 45V and 45Q credits cannot be combined.

<!-- SCREENSHOT NEEDED: View "Hydrogen Supply" in EPS.mdl 5.0.0, sections "CCS Costs" and "Calculating Change in Rebate for Sequestered CO2", showing 'CCS Cost per Hydrogen Sector Ton Sequestered', 'Hydrogen Sector CCS Transportation and Storage Costs per Ton Sequestered' and 'Hydrogen Sector Carbon Tax Rebate due to CCS'. Suggested filename: hydrogen-supply-CCSCosts.png -->

## Electricity for Electrolyzers

Electrolysis needs electricity, which is part of 'Hydrogen Sector Fuel Use'.  'Hydrogen Sector Electricity Demand' is the electricity in the fuel use of all pathways plus the electricity used to run the capture equipment.  The electricity that electrolysis with guaranteed clean electricity uses is 'Hydrogen Sector Off Grid Electricity Demand for Green Hydrogen': that pathway's fuel use of electricity (production times its fuel intensity) converted to MWh.  The rest is 'Hydrogen Sector Grid Electricity Demand', which is added to the region's electricity demand.  The electricity that grid electrolysis, the other pathways and the capture equipment use is therefore all grid electricity, and only the guaranteed clean pathway's own use is served off grid.

For green hydrogen production, which requires dedicated, new renewables to meet the energy needs of electrolyzers, we cannot simply feed greater grid electricity demand into the electricity sector.  Instead, we use the new off-grid demand to build wind and solar.  A logit function assigns the new demand among power plant types, with weights 'GHESS Green Hydrogen Electricity Supply Shareweights' and exponent 'GHESLE Green Hydrogen Electricity Supply Logit Exponent' (see the [Electricity Sector](electricity-sector-main) page).  In the U.S. EPS, only onshore wind and solar PV are eligible, and the exponent is chosen to give a roughly even split between them.

<!-- TODO: screenshot may need replacement — the off-grid demand is now the guaranteed clean electrolysis pathway's own electricity use, not a share of the hydrogen sector's total electricity use -->
![hydrogen sector fuel use](/img/hydrogen-supply-OffgridDemand.png)

Electrolyzers on the grid can also help balance the grid, as [has been proposed](https://www.energy.gov/sites/prod/files/2017/06/f34/fcto_may_2017_h2_scale_wkshp_hovsapian.pdf).  The EPS simulates this by taking the "excess" hydrogen production capacity of the 'electrolysis' pathway.  This is how much more equipment exists than would be needed to produce the year's hydrogen if the equipment ran at full design capacity all hours of the year ('HPPECbP').  On its own, core (non-excess) capacity cannot provide flexibility, because it must run to meet annual demand.  Excess capacity can run at times of low electricity demand and pause at times of high demand while keeping annual production the same.  We convert excess hydrogen production capacity to electricity capacity using 'EHPpUC Electrolyzer Hydrogen Production per Unit Capacity', and the resulting 'Demand Responsive Electricity Capacity for Electrolyzers' provides flexibility points to the [Electricity Sector](electricity-sector-main).  Electrolyzers in the guaranteed-clean pathway run on dedicated off-grid generation and do not provide grid demand response.

<!-- TODO: screenshot may need replacement — demand response capacity is now taken from the grid electrolysis pathway only -->
![demand-responsive capacity for electrolyzers](/img/hydrogen-supply-DemandResponsiveCapacity.png)

## Capital Expenditures

To determine spending on capital equipment for hydrogen production, we start from the new capacity built this year on each production pathway ('New Hydrogen Production Capacity', the new green, low carbon and other capacity described above, per year).  Because it counts every new plant, it includes plants that replace retired capacity, and it can be above zero in a year when a pathway's production falls.

<!-- TODO: screenshot may need replacement — spending is now driven by new capacity rather than the year-over-year change in annual hydrogen produced, so the structure shown here changed -->
![year-over-year change in annual hydrogen production by pathway](/img/hydrogen-supply-AnnualProdCng.png)

We multiply the new capacity by the cost per unit of equipment ('Hydrogen Production Equipment CapEx', in currency units per unit of annual production capacity at full load) and by one plus the pathway's excess capacity ('HPPECbP').  This is 'Amount Spent on Hydrogen Production Capital Eqpt': the amount spent that year to buy the new equipment.  It is never negative.

<!-- TODO: screenshot may need replacement — spending now includes the excess capacity factor and is paired with a financing structure -->
![amount spent on hydrogen supply capital equipment](/img/hydrogen-supply-CapExAmountSpent.png)

We assume the equipment is financed.  'Annual Financing Repayment for Newly Purchased Hydrogen Production Eqpt' is the amount spent times 'Capital Recovery Factor for Hydrogen Producers', paid each year for the repayment period.  We track the repayments in force as a stock ('Last Year Financing Repayments for Hydrogen Production Eqpt', 'This Year Financing Repayments for Hydrogen Production Eqpt'), adding the repayments on new purchases and dropping those that expire.

Finally, we take the difference between the BAU and Policy case versions of these variables to find the policy-driven change in capital equipment expenditures and in financing repayments.

<!-- TODO: screenshot may need replacement — the change in capital expenditures now has a companion for financing repayments and for capital grants -->
![change in hydrogen supply capital expenditures](/img/hydrogen-supply-ChgInCapEx.png)

Separately, we track the construction costs of green hydrogen electricity capacity.  We use the construction cost per unit capacity calculated in the [Electricity Sector](electricity-sector-main) page.  This is multiplied by the new off-grid capacity for green hydrogen demand.  Policy and BAU-scenario costs are then compared to find the change in costs.

We also track ongoing (sustaining) capital costs for the off-grid capacity serving green hydrogen demand.  The off-grid capacity is multiplied by the weighted average annual capital cost per unit capacity from the [Electricity Sector](electricity-sector-main), which reflects age-dependent sustaining capital expenditures averaged across the generating fleet's vintages.  The BAU case uses the BAU weighted average, so that the change in ongoing capital costs reflects only policy-driven differences.

![ongoing capital costs for green hydrogen electricity](/img/hydrogen-supply-OngoingCapitalCosts.png)

![change in green hydrogen supply capital expenditures](/img/hydrogen-supply-GreenChgInCapEx.png)

The capture equipment on blue hydrogen has its own capital cost, calculated on the [CCS](ccs) sheet and added to the hydrogen sector's capital spending (once, not once per pathway).

## Non-Fuel Operational Expenditures

Non-fuel expenditures to run hydrogen supply operations (for example labor, maintenance, and replacement parts) are calculated by multiplying production by the input 'HPEC Hydrogen Production Equipment OpEx'.  The fixed part (one minus the variable share, 'HPVOS') is scaled up by one plus the excess capacity, since this capacity also needs to be maintained, and the variable part is not.  For electrolysis, the OpEx input includes the periodic replacement of electrolyzer stacks, which the U.S. input workbook levelizes using each electrolysis pathway's assumed capacity factor (the timing is fixed in the input data, not recalculated from modeled operation).

<!-- TODO: screenshot may need replacement — the OpEx formula now separates the fixed and variable shares -->
![hydrogen supply operational expenditures](/img/hydrogen-supply-OpExAmountSpent.png)

The difference between the BAU and Policy case versions of this variable gives us the policy-driven change in operational expenditures.

![change in hydrogen supply operational expenditures](/img/hydrogen-supply-CngInOpEx.png)

We similarly find the changes in fixed and variable OM costs for off-grid capacity deployed to meet the demand of green hydrogen electrolyzers.  These are calculated using costs per unit capacity calculated in the Electricity Sector and multiplied by the total generation or capacity deployed for green hydrogen.

![hydrogen supply operational expenditures](/img/hydrogen-supply-GreenOpExAmountSpent.png)

The difference between the BAU and Policy case versions of these variables gives us the policy-driven change in operational expenditures for green hydrogen electricity.

![change in hydrogen supply operational expenditures](/img/hydrogen-supply-GreenCngInOpEx.png)

The sources for the U.S. EPS capital and operating cost inputs are listed in the 'HPEC' workbook and include the IEA *The Future of Hydrogen* (2019), the U.S. Department of Energy hydrogen program record on PEM electrolyzer costs (2024, record 24005), NETL (2022, DOE/NETL-2022/3241), Katebah et al. (2022) for reforming, and ICF (Robertson, Penshorn, and McCurdy, 2023) for partial oxidation.  Steam methane reforming capital cost is NETL's case 1 total overnight cost, coal gasification uses NETL's case 4, biomass gasification equals coal, partial oxidation is 85% of reforming, and reforming with CCS equals reforming, because the capture equipment is costed separately.  The cost of capital is from the DoE record (nominal, adjusted for 2.5% inflation).  There is no learning curve driven by cumulative deployment for hydrogen equipment.  Costs for electrolysis fall along an input path over time, and the R&D lever reduces capital cost further (see [Research and Development](research-and-development)).

## Fuel Expenditures

In order to calculate the change in fuel (including electricity) expenditures, we first multiply fuel use by the cost per unit fuel to find the total amount spent on fuels by the hydrogen supply sector ('Amount Spent on Hydrogen Sector Fuels', using 'Hydrogen Fuel Cost per Unit Energy').  <!-- TODO: model lead (V8, gaps G16, still stands on develop 9858f25e): 'Amount Spent on Hydrogen Sector Fuels' multiplies all of 'Hydrogen Sector Fuel Use', including the electricity of electrolysis with guaranteed clean electricity, by the district heat and hydrogen sector's grid electricity price, and books it as revenue to electricity suppliers.  The dedicated off-grid plants that make that electricity also have their construction, ongoing capital, fixed and variable O&M costs booked to other energy suppliers, so the green electricity is paid for twice in the cash flows.  Correcting the off-grid electricity quantity (see "Electricity for Electrolyzers") did not change this equation.  Measured on develop 9858f25e in the U.S. input data: the off-grid electricity billed at the grid price was $0.25B (2030), $0.33B (2040) and $0.66B (2050) in a default run, where the change versus BAU is zero and so deltas are unaffected, and $0.40B, $0.64B and $34.9B under Climate Ambition, where the 2050 amount is large because hydrogen electricity demand reaches about 588 TWh.  The cost used to choose pathways uses 'Off Grid Electricity Cost per Unit Energy' only, so choices and physical results are not affected.  Present in 4.0.7 too.  Prose changes if fixed -->

<!-- TODO: screenshot may need replacement — fuel cost per unit energy now has its own hydrogen sector variables on the Fuels sheet -->
![amount spent on fuels by hydrogen supply sector](/img/hydrogen-supply-AmtSpentOnFuels.png)

We multiply the quantity of fuel used by the fuel tax amount per unit fuel sold to find the total taxes paid on hydrogen sector fuels.  The fuel taxes include the carbon tax at the rate for the district heat and hydrogen sector.  The carbon tax revenue from the hydrogen sector is totalled on the [Cross-Sector Totals](cross-sector-totals) sheet ('Hydrogen Sector Carbon Tax Revenue').

![taxes paid on hydrogen sector fuels](/img/hydrogen-supply-TaxPaidOnFuels.png)

We take the difference between the BAU and Policy cases to find the change in amount spent on fuels, and the change in taxes resulting from the sale of hydrogen sector fuels.  Finally, we subtract the change in taxes from the change in amount spent to find the cash flow impacts for the fuel-supplying entities.

![change in hydrogen sector fuel costs and taxes](/img/hydrogen-supply-CngInFuelCosts.png)

## Subsidies and Cash Flows

Several subsidies and incentives act on hydrogen production.  Each can be set by pathway.

**Production subsidy.**  'Subsidy for Hydrogen Production before CfD' is the BAU subsidy input ('BSfHPbP BAU Subsidy for Hydrogen Production by Pathway', in dollars per BTU by pathway and in-service year) plus the policy lever 'Additional Subsidy for Hydrogen Production by Pathway' (output currency per kilogram, converted to dollars per BTU, and phased in by the policy implementation schedule).  We pay the subsidy on each new plant at the rate in force the year it is built, for the number of years in 'HPSD Hydrogen Production Subsidy Duration'.  'Hydrogen Production Subsidies for Newly Built Plants' is the new capacity times the rate.  We track the total in force as a stock, and drop each year's addition when its duration ends ('Hydrogen Production Subsidies Expiring This Year').  The payment ('Hydrogen Production Subsidy Payments') is the total in force times the pathway's capacity factor, so plants are paid for what they produce.  In the U.S. EPS, the BAU rows represent the 45V credit for green hydrogen and the 45Q credit for blue hydrogen (see the notes in the 'BSfHPbP' workbook), and the durations are 10 years for the 45V credit and 12 years for the 45Q credit.  See [Hydrogen Production Subsidy](hydrogen-production-subsidy).

**Contract for difference.**  'Hydrogen CfD Strike Price' (output currency per kilogram, by pathway) adds a payment, 'Hydrogen CfD Award per Unit New Hydrogen Production', that brings the plant's cost, net of its other subsidies, down to a reference price.  The reference is the cost of new unabated natural gas reforming, including the carbon tax.  The award is never negative, and never more than the strike price less the reference.  It enters 'Subsidy for Hydrogen Production by Pathway' and so is paid in the same way as the production subsidy.  See [Hydrogen Contracts for Difference](hydrogen-contracts-for-difference).  <!-- TODO: P2 Q15: the award ignores existing subsidies such as 45V when the strike binds; the lever is not shown in the web app for every pathway; prose changes if the fix merges -->

**Capital grant.**  'Perc Subsidy for Hydrogen Production Capital Costs' (a share from 0 to 1, by pathway) pays that share of the capital cost of new hydrogen production equipment when it is bought ('Change in Hydrogen Production Capital Subsidies Paid').  It lowers the cost used in the choice of new capacity, but it does not change the dispatch cost of plants that already exist.  The financed amount and its repayments are not reduced, so the grant reaches the producer once, as cash.  There is no capital grant in BAU.  See [Hydrogen Capital Grants](hydrogen-capital-grants).

**Transportation and storage subsidy.**  'Perc Subsidy for Hydrogen Sector CCS Transport and Storage Costs' covers a share of the cost of moving and storing captured CO<sub>2</sub> (see "Carbon Capture on Blue Hydrogen" and [CCS](ccs)).

The government pays these subsidies.  The production subsidies and capital grants are booked under the government cash flow type 'hydgn production subsidy', the carbon tax rebate under 'carbon tax rebates', and the transportation and storage subsidy under 'CCS subsidy'.  The setting 'GRA for Hydrogen Production Subsidy' determines how the government funds the production subsidies and grants (see the [Input-Output Model](io-model#government-revenue-allocation-settings)).  The change in hydrogen subsidies and the change in hydrogen capital expenditures appear on the [Cost Outputs](cost-outputs) sheet ('Hydrogen Subtotal Change in Subsidies' and 'Hydrogen Sector Subtotal Change in Capital Expenditures').

<!-- SCREENSHOT NEEDED: View "Hydrogen Supply" in EPS.mdl 5.0.0, sections "Hydrogen Cash Flows" and the subsidy stock tracking in "Cost-Driven Allocation of New Hydrogen Production Capacity and Stock Tracking", showing 'Hydrogen Production Subsidies for Newly Built Plants', 'Hydrogen Production Subsidy Payments', 'Hydrogen CfD Award per Unit New Hydrogen Production' and 'Change in Hydrogen Production Capital Subsidies Paid'. Suggested filename: hydrogen-supply-Subsidies.png -->

## Allocating Changes in Expenditures

Hydrogen suppliers are part of "other energy suppliers," one of the nine "cash flow entities" tracked in the EPS (separately from the ISIC codes used in the [input-output model](io-model) and for revenue allocation in each sector).  The expenditure allocation follows these rules ('Hydrogen Sector Change in Nonenergy Expenditures by Entity').

- **Other energy suppliers** pay the operating expenses, the carbon capture and storage costs, the cost of the CCS equipment, the construction and operating costs of green hydrogen electricity, and the financing repayments on hydrogen production equipment.
- **Nonenergy industries** are charged the upfront amount spent on hydrogen production equipment.  The matching expenditure by ISIC code is assigned to the finance and insurance industry (ISIC 64T66), which also receives the financing repayments that other energy suppliers pay, so that financed capital spending shows up as lending and repayment.
- **The government** pays the carbon tax rebate on captured CO<sub>2</sub>, the transportation and storage subsidy, the production subsidies, the capital grants, and the subsidies for green hydrogen electricity generation and capacity construction.

Expenditures to buy hydrogen are included in the sectors that demand hydrogen, such as industry or transportation, not in the hydrogen supply sector.

<!-- TODO: screenshot may need replacement — the allocation now has separate rows for financing repayments, capital grants, and the carbon tax rebate -->
![allocating hydrogen supply expenditures](/img/hydrogen-supply-AllocateExpenditures.png)

The price of hydrogen does not depend on the hydrogen sector's expenditures per unit of hydrogen produced.  The [Fuels sheet](fuels) takes the modeled cost of new hydrogen described under "The Price of Hydrogen".

<!-- TODO: screenshot may need replacement — the change in hydrogen supplier expenditures per unit hydrogen produced no longer exists; the price is now built from the cost of new hydrogen -->
![change in hydrogen expenditures per unit hydrogen](/img/hydrogen-supply-ExpenditureCngPerUnitH2.png)

## Allocating Changes in Revenues

Revenues going to non-energy industries are allocated to some of the ISIC codes tracked in the model.  (For more detail on ISIC codes, see the documentation page on the [input-output model](io-model).)  The shares for labor and for government (taxes) are separated out later, on the [Cross-Sector Totals sheet](cross-sector-totals).

- Changes in capital expenditures on hydrogen production equipment, and on the capture equipment of blue hydrogen, are allocated using the input data in `hydgn/SoHPCCbRIC` Share of Hydrogen Production Capital Costs by Recipient ISIC Code.  The capture equipment is allocated once, using the shares of natural gas reforming with CCS.  In the U.S. EPS, the shares come from NREL (electrolysis) and IEA studies (reforming and gasification); the input workbook lists them.
- Construction and operating expenditures for green hydrogen electricity are allocated using the electricity sector's shares.
- Changes in non-fuel operational expenditures, and the CCS operating and maintenance cost, are allocated to ISIC 31T33 (Other manufacturing; repair and installation of machinery and equipment).
- CCS transportation and storage payments (the part paid by the producer plus the part paid by the government) go to ISIC 352T353 (energy pipelines and gas processing).
- Production subsidies, capital grants, the subsidies for green hydrogen electricity generation and capacity construction, and the carbon tax rebate on captured CO<sub>2</sub> are allocated to ISIC 20 (chemicals), the industry that includes hydrogen producers.  <!-- TODO: verify: ISIC 20 as the producer revenue recipient follows from the equation; confirm this is the intended mapping for regions where hydrogen producers sit in another ISIC code -->
- Financing repayments are allocated to ISIC 64T66 (financial and insurance activities).

![change in non-energy industries' revenue due to hydrogen supply sector](/img/hydrogen-supply-NonEnIndstRevenue.png)

Remaining changes in revenues are allocated to the correct cash flow entities.  Taxes on fuels go to the government.  Changes in after-tax revenue for each fuel-supplying industry are assigned to the correct energy supplier cash flow entity.  The change in non-energy industry revenue by ISIC code is assigned to the "non-energy industries" cash flow entity, as this entity is always kept in sync with the corresponding values broken out by ISIC code.

<!-- TODO: screenshot may need replacement — revenue by ISIC code now includes financing, subsidies, and grants -->
![hydrogen supply sector changes in revenues](/img/hydrogen-supply-AllocCngRevenue.png)

The changes in expenditures and revenues are then summed with those from other sectors on the [Cross-Sector Totals](cross-sector-totals) sheet.

## Policy Levers That Act on This Sheet

| Lever | What it changes | Page |
| --- | --- | --- |
| 'Additional Subsidy for Hydrogen Production by Pathway' | Per-kilogram payment to new plants, for the subsidy duration | [Hydrogen Production Subsidy](hydrogen-production-subsidy) |
| 'Hydrogen CfD Strike Price' | Payment that closes the gap between a plant's cost and a reference price, up to a strike | [Hydrogen Contracts for Difference](hydrogen-contracts-for-difference) |
| 'Perc Subsidy for Hydrogen Production Capital Costs' | Share of equipment cost paid when equipment is bought | [Hydrogen Capital Grants](hydrogen-capital-grants) |
| 'Required Green Share of Hydrogen Demand by Sector' and 'by Industry' | Minimum green share of hydrogen use | [Required Clean Hydrogen Shares](required-clean-hydrogen-shares) |
| 'Required Low Carbon Share of Hydrogen Demand by Sector' and 'by Industry' | Minimum low carbon share of hydrogen use | [Required Clean Hydrogen Shares](required-clean-hydrogen-shares) |
| 'RnD Hydrogen Capital Cost Perc Reduction' | Cuts hydrogen production equipment capital cost | [Research and Development](research-and-development) |
| 'Perc Subsidy for Hydrogen Sector CCS Transport and Storage Costs' | Pays a share of CO<sub>2</sub> transport and storage for blue hydrogen | [CCS](ccs) |
| 'Additional CO2 Storage Injection Capacity' | Adds yearly CO<sub>2</sub> injection capacity, which keeps the transport and storage cost of blue hydrogen down | [Carbon Capture and Sequestration](carbon-capture-and-sequestration) |
| 'GRA for Hydrogen Production Subsidy' | How the government funds the production subsidies and grants | [Input-Output Model](io-model#government-revenue-allocation-settings) |

Other levers change hydrogen demand and so change what this sheet produces, including the industrial fuel shifting levers ([Industrial Electrification and Hydrogen](industry-elec-and-hydrogen)), the chemicals hydrogen injection lever ([Industry - Chemicals](industry-chemicals)), and the carbon tax ([Carbon Tax](carbon-tax)).  Credits for clean industrial heat can also be claimed by hydrogen buyers ([Clean Industrial Heat Subsidies](clean-industrial-heat-subsidies)).

---
*This page was last updated in version 5.0.0.*
