---
title: Industry - Thermal Batteries
---
## General Notes

An industrial thermal battery stores heat, usually in a solid material such as firebrick or other ceramics, using electricity to charge it. The stored heat is then released as steam or hot air for an industrial process, at any time of day. In the Energy Policy Simulator (EPS), a thermal battery is an additional technology for supplying industrial process heat. It competes with the fuels (and with direct electric heating) when industries buy new heating equipment. Its distinguishing feature is where its electricity comes from. A battery can charge from the grid, in the cheapest hours of the day, or from dedicated clean generation built just for it. The model tracks both routes.

The structure is the same in every region. Equations treat thermal batteries identically everywhere, and all of the numbers (costs, efficiencies, which heat bands are eligible, how many batteries are installed today) are input data. In the U.S. EPS, those inputs are drawn from the sources listed in the Input Data section.

In the model, thermal batteries have these properties:

* They serve only the five heat processes of the 'industrial heating process' subscript: heat below 100 C, 100 to 200 C, 200 to 500 C, 500 to 1000 C and above 1000 C. Cooling, machine drive, other processes and the facility end uses are excluded by structure, because the thermal battery variables do not have those subscripts.
* They are an extra option in the new-equipment choice: the ten industrial fuels plus the battery, eleven options in all.
* They are not part of the iron and steel industry's generic fuel choice. 'Thermal Battery Choice Weight' and 'Thermal Battery New Energy Service' are set to zero for iron and steel, whose process heat is handled by the steel pathway module ([Industry - Steel](industry-steel)).
* They exist in the BAU case as well as the policy case. Every thermal battery variable has a BAU twin ('BAU Thermal Battery ...'), so that the policy-minus-BAU difference reflects only policies.
* Their charging electricity is not counted in 'Industrial Fuel Use' or in the sector's total energy use. It is tracked separately and paid for through the charging supply chains described below. The output 'Output Thermal Battery Heat Service by Industry' reports the heat they deliver.

The calculations are in the 'Industry - Main' view (adoption, charging, off-grid supply), the 'Industry - BAU' view (the BAU twins), the 'Industry - Cash Flow' view (payments), and the 'Electricity Supply - Main' view (the hourly grid load). Other pages for background: [Industry - Fuel Choice](industry-fuel-choice) (the choice among fuels), [Industry - Financing and Cost of Capital](industry-financing) (financing of the equipment), and [Electricity Sector (main)](electricity-sector-main) (how hourly load is met).

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, overview of the thermal battery block, showing the choice weight, share of new equipment, energy service, charging electricity and off-grid supply variables. Suggested filename: industry-thermal-batteries-Overview.png -->

## Adoption

### Cost of a Thermal Battery in the Equipment Choice

When an industry buys new heating equipment, the model gives each option a choice weight based on its cost relative to the cheapest eligible fuel option, as described on [Industry - Fuel Choice](industry-fuel-choice). The thermal battery's weight is built from the same ingredients:

'Thermal Battery Choice Weight' = 10000 x 'TBS Thermal Battery Shareweight' x (the battery's cost / the cheapest eligible fuel's cost) raised to 'IELC Industrial Equipment Logit Coefficient for Fuel Choice'.

The cost of the cheapest eligible fuel is 'Minimum Eligible Fuel Cost per Unit Energy in Electricity Equivalent'. The battery's cost, 'Thermal Battery Annual Costs and Annual Financing Repayment per Unit Energy in Electricity Equivalent', has three parts, all per unit of energy service:

* **Capital.** 'TBCC Thermal Battery Capital Cost per Unit Annual Energy Served' for the heat band, reduced by the investment credit (the lever 'Perc Subsidy for Thermal Battery Equipment This Year', multiplied by 'Industry Eligibility for Clean Heat Credits'). We turn it into a yearly cost with 'Capital Recovery Factor by Industry Fuel and Process' for electricity equipment, then into a present value with 'Industrial Equipment Capital Annuity Factor'. This is the same treatment given to every other equipment purchase (see [Industry - Financing and Cost of Capital](industry-financing)), so a cost-of-capital policy for clean equipment lowers the battery's cost when electricity is an eligible fuel. The result is 'Thermal Battery Annual Financing Repayment per Unit Energy in Electricity Equivalent'.
* **Charging electricity.** 'Thermal Battery Blended Charging Electricity Cost per Unit Energy' times the amount of electricity needed per unit of service ('Start Year Electric Heating Equipment Effective COP' divided by 'TBRTE Thermal Battery Round Trip Efficiency'), discounted over the equipment's lifetime with 'Industrial Equipment Lifetime Annuity Factor'. Battery charging costs are described below.
* **Production credit.** Minus the present value of the production credit ('Subsidy for Thermal Battery Heat Production This Year' divided by 'BpTPEU BTU per Medium Primary Energy Unit', times 'Thermal Battery Production Subsidy Annuity Factor' and the eligibility setting). The annuity factor counts only the years of the credit's duration.

There is no operation and maintenance term, which matches the rest of the industrial equipment choice (equipment O&M is not part of that choice). We also do not apply the electric equipment efficiency improvement trend to batteries, because that trend belongs to process-specific electric equipment.

### Eligibility

'TBEM Thermal Battery Eligibility Mask' gives, for each heat band, the share of buyers for whom a thermal battery is technically an option (1 means all). The model treats this as a segmented market. For the eligible share of buyers, fuels compete against the battery in an eleven-way choice. For the remaining share, the plain ten-fuel choice applies. So:

'Thermal Battery Share of New Industrial Equipment' = TBEM x the battery's choice weight / (the sum of the ten fuel choice weights + the battery choice weight).

The battery's share can never exceed the eligibility mask. In the U.S. EPS, the mask is 1 for the four lower bands and 0.76 for the band above 1000 C, which excludes heat uses that a battery cannot serve because of the chemistry of the process (for example primary steelmaking).

<!-- TODO: P1 N19: the 0.76 factor assumes that the 25 percent of industrial energy above 1000 C and the 6 percent chemistry-limited share in the Rissman and Gimon report share a common base; the base is inferred, not stated in the source. Confirm with the report's authors -->

### Who Adopts and How Much

The 'Thermal Battery New Energy Service' is the output of new equipment in the heat band ('Output from New Industrial Equipment'), times the battery share, times 'Start Year Energy Intensity of Industrial Production in Electricity Equivalent'. We express it in electricity-equivalent BTU, the unit the model uses in the equipment choice. Batteries installed in earlier years keep the share they had when installed ('Last Year Thermal Battery Shares by Vintage'). 'Thermal Battery Energy Service before Demand Cap' is the service from all battery vintages built during the model run, plus this year's new batteries.

The thermal battery service is limited by 'Thermal Battery Demand Cap in Electricity Equivalent', which is the total heat service demanded in that industry and band (equipment built during the run, new equipment, and equipment that existed at the start). 'Thermal Battery Energy Service' is the smaller of the two. The model assumes there were no thermal batteries in the start year, so there is no term for preexisting batteries.

### Calibration

Thermal batteries are a young technology, and a purely cost-based choice would not reproduce today's slow uptake. The shareweight 'TBS Thermal Battery Shareweight' is a single number, calibrated so that the model's thermal battery heat service in 2025 matches the batteries installed in the U.S. today. It is zero before 2025 and held constant afterwards (1.9168E-04 in the U.S. input data), so later growth comes only from changing relative costs and policy. Because it is calibrated against deployment, it also absorbs every barrier the data reflect that the model does not represent separately (supply chain, bankability, first-of-a-kind risk, engineering). The calibration is described on the About tab of the input workbook, which compiled the U.S. deployment from vendor releases and trade media. Their note on the anchor is that it is not primary-source verified, and that one large unit dominates it. The workbook records the run that confirms the value: it gives 1,701.5 GWh of thermal battery heat service in 2025, against the 1,700 GWh anchor.  The workbook states that the value should be recalculated if the capital cost, the grid charging cost adders, the fuel choice logit coefficient or the equipment shareweights change.


## Heat Delivered and Fuel Displaced

The heat the batteries deliver is 'Thermal Battery Energy Service' (reported by industry in 'Output Thermal Battery Heat Service by Industry').

The fuel they displace is displaced through the shares. In each eligible heat band, the fuel shares for new equipment sum to one minus the battery share (see the eligibility equation above and 'Share of New Industrial Equipment Allocated by Fuel Type in Electricity Equivalent'). Each fuel's share is its choice weight divided by the eleven-way total (for the eligible share of buyers), so adding the battery option lowers every fuel's share. The combustion fuel equipment (and the electric equipment) that new purchases would otherwise have used is not bought. The downstream fuel use, emissions and cash flow calculations then follow the lower fuel shares as they do for any change in equipment mix. Thermal batteries do not displace the fuel use of equipment that existed before they were built, until that equipment retires and is replaced.

## Charging Electricity

### How Much Electricity

'Thermal Battery Charging Electricity Demand' (by industry category) = the battery's energy service times 'Start Year Electric Heating Equipment Effective COP', divided by 'TBRTE Thermal Battery Round Trip Efficiency' (electricity in to heat out, by heat band), summed over heat bands. We keep it separate from 'Industrial Fuel Use', so that the flat industrial electricity price does not apply to it. The model prices battery charging through the charging supply chains below.

<!-- TODO: P2 E4: charging electricity per unit of service uses the electric heating COP from one dataset while the TBRTE and TBCC inputs come from another; the P2 review found that at 200 C and above charging electricity is understated by 23/36/48 percent, and at 100-200 C overstated about 1.26 times. The charging electricity equation is unchanged since the November review. Prose changes if this is fixed -->

### Two Ways to Charge

A battery's charging mode is either **grid charging** or **off-grid charging**. Grid charging uses the grid, in the cheapest hours (the "price-hunting" pattern). Off-grid charging uses dedicated clean generation built for the batteries and follows that generation. The model sets the mix of modes endogenously:

* 'Thermal Battery Electricity Cost by Mode' holds the cost per unit energy of each mode, which we calculate below.
* 'Thermal Battery Charging Mode Choice Weight' = 'TBMS Thermal Battery Charging Mode Shareweights' x (the mode's cost / the cheaper mode's cost) raised to 'TBMLE Thermal Battery Charging Mode Logit Exponent'. With both shareweights at 1, the mode share depends only on cost, and the cheaper mode wins most of the share. With the U.S. exponent of -6, a cost ratio of 1.2 to 1.5 gives the cheaper mode roughly 75 to 92 percent. Setting a shareweight to 0 turns that mode off.
* 'Thermal Battery Charging Mode Share' is each mode's weight divided by the total. It applies only to new batteries: it is stored for each installation year ('Thermal Battery Charging Mode Share by Vintage') and stays with that group of batteries for life. The model routes the existing fleet's charging by those saved shares ('Thermal Battery Grid Charging Share by Industry' blends the vintages by their charging electricity).
* 'Thermal Battery Blended Charging Electricity Cost per Unit Energy' is the share-weighted cost of the two modes. It is what the equipment choice uses, so cheaper charging raises the battery's adoption.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Thermal Battery Electricity Cost by Mode', 'Thermal Battery Charging Mode Choice Weight', 'Thermal Battery Charging Mode Share', the vintage latch, 'Thermal Battery Blended Charging Electricity Cost per Unit Energy' and 'Thermal Battery Grid Charging Share by Industry'. Suggested filename: industry-thermal-batteries-ChargingMode.png -->

### Grid Charging

**Cost.** 'Grid Connected Thermal Battery Electricity Cost per Unit Energy' is the average, over the hours of the charging window (weighted by the number of days each representative day stands for), of last year's five-year-average marginal dispatch cost of electricity, converted to cost per BTU, plus 'Last Year Thermal Battery Grid Delivery Cost per Unit Electricity'. The delivery cost is transmission operation and maintenance, start-year transmission capital cost, and ongoing clean electricity standard costs, divided by total electricity demand plus exports. Distribution and capacity costs are left out on purpose: the charging window is the cheapest, off-peak hours, so this load does not trigger them. If the charging hours ever become the system peak, those costs are booked system-wide by the standard rate calculation.

**Window.** 'Thermal Battery Charging Window' marks, within each representative day (electricity timeslice), the 'TBCH Thermal Battery Daily Charging Hours' hours with the lowest last-year five-year-average marginal dispatch cost (ties go to the earlier hour). The input only sets how many hours; which hours they are is recalculated every year from the dispatch results, so batteries follow the market as it changes. TBCH is a design parameter, tied to the capital cost derivation: the charging equipment is sized at 24 / TBCH times the discharge rate (see the input data note below).

**Hourly load.** 'Thermal Battery Grid Charging Electricity Demand' (annual, in MWh) is the sum over industries of charging electricity times the grid share, converted from BTU to MWh. 'Thermal Battery Grid Charging Electricity Demand by Hour' spreads that annual total evenly over the window hours (weighted by days per timeslice), so the load appears only in the window. It reaches the electricity sector in two places ([Electricity Sector (main)](electricity-sector-main)):

* The annual total is a term in 'Total Electricity Demand', so it counts in annual demand, in the loss and own-use scaling, and in the spare capacity calculation.
* The hourly profile is added in 'Total Electricity Demand by Hour before Net Imports', after the output of distributed generation has been subtracted from the other sectors' hourly demand. Like the other sectors' hourly demand, it is scaled from end use to supply: it is multiplied by the ratio of 'Total Electricity Demand after Tnd Losses and Own Use' to 'Total Electricity Demand', so it carries the transmission and distribution loss and plant own use that the annual total carries. It is then subject to net imports, the load modifying technologies and dispatch like any other load. Because the window is recalculated each year from last year's dispatch cost, and the battery load itself affects dispatch cost, the window can move from year to year.

The batteries pay their own price, so the electricity supplier cost recovery calculation removes the battery load from the retail customer pool ('Share of Electricity Supplier Costs Recovered from Retail Customers').

<!-- SCREENSHOT NEEDED: View "Electricity Supply - Main" in EPS.mdl 5.0.0, showing 'Thermal Battery Grid Charging Electricity Demand by Hour' and 'Total Electricity Demand by Hour before Net Imports'. Suggested filename: industry-thermal-batteries-HourlyLoad.png -->

### Off-Grid Charging

Off-grid charging is supplied by dedicated clean generation. 'Thermal Battery Off Grid Electricity Demand' is the charging electricity of the off-grid share of each industry's batteries, in MWh. It is deliberately not added to 'Total Electricity Demand' or to any hourly grid demand, because the generation is dedicated to the batteries. The same treatment applies to electricity for off-grid green hydrogen, and the two uses share their choice of plant type: 'Share of Off Grid Electricity Demand That is New This Year Met by Power Plant Type' is a logit across the sources allowed in the input data 'GHESS Green Hydrogen Electricity Supply Shareweights' (onshore wind and solar PV in the U.S. input data).

The model builds and retires this capacity as follows.

* **New capacity.** New demand is only the demand beyond the highest level that existing dedicated capacity can already serve ('Thermal Battery Off Grid Electricity Demand That is New This Year'). 'New Off Grid Electricity Capacity Serving Thermal Batteries' divides that new demand by the plant type's expected capacity factor times hours per year, rounded to the minimum plant size. If demand dips and recovers, existing idle capacity serves the recovery instead of triggering new builds.
* **Retirement.** Capacity retires only when equipment retires. 'Thermal Battery Off Grid Capability Requirement' is the charging demand the surviving battery groups would need at full use, times each group's off-grid mode share. It falls only when batteries retire, not when their use dips. 'Retired Thermal Battery Off Grid Electricity Demand by Power Plant Type' is the excess of last year's cumulative demand over this requirement, split in proportion to the plant types. The capacity stock ('Off Grid Electricity Capacity Serving Thermal Batteries') is last year's stock plus new capacity minus retired capacity.
* **Cost per unit.** 'Off Grid Electricity Cost per Unit Energy' is the cost per unit of new electricity output for each plant type (at expected capacity factors, weighted by the plant mix) plus a transmission adder (transmission construction cost per unit of new capacity, annualized with the capital recovery factor for other electricity sector investments, per unit of electricity). It is the off-grid mode's cost in the choice above.

The electricity from dedicated clean sources is reported in 'Output Electricity from Dedicated Clean Sources for Thermal Batteries'.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing the off-grid supply block: 'Thermal Battery Off Grid Electricity Demand', its split by power plant type, new and retired capacity, and 'Off Grid Electricity Cost per Unit Energy'. Suggested filename: industry-thermal-batteries-OffGrid.png -->

## Costs, Subsidies, and Cash Flows

The payments are in the 'Industry - Cash Flow' view and follow the general structure of [Industry and Agriculture - Cash Flow](industry-ag-cash).

**Equipment.** 'New Industrial Equipment Capital Cost' includes thermal battery equipment (the new energy service times 'TBCC'). The financed share ('SoICETAF') is repaid over the repayment period, as for other equipment (see [Industry - Financing and Cost of Capital](industry-financing)), and the unfinanced share is paid up front. Spending is measured before any investment credit. The model charges no equipment operation and maintenance for thermal batteries.

**Grid charging.** 'Amount Spent on Thermal Battery Grid Charging Electricity' = charging electricity times the grid share times the grid cost per unit energy. It is the only payment for those volumes. It counts as the industry's energy expenditure and as revenue for the electricity suppliers entity, and 'Normalized Change in Amount Spent on Industry Fuels' includes it, so battery electricity costs enter the unit cost signal that drives production and trade responses. The model compares policy and BAU amounts ('Change in Amount Spent on Thermal Battery Grid Charging Electricity').

**Off-grid charging.** The industry pays for the dedicated capacity: construction cost ('Thermal Battery Electricity Capacity Construction Cost', paid when capacity is built), ongoing capital costs for the capacity stock, fixed operation and maintenance costs on the stock, and variable operation and maintenance costs on the electricity served. Those costs use the electricity sector's cost values for each plant type. The industry's costs are net of any electricity construction and generation subsidies that apply to those plant types. 'Change in Thermal Battery Dedicated Electricity Costs by Industry' is that net amount, shared among industries in proportion to their charging electricity. It is added to 'Change in Miscellaneous Expenditures by Industry' (and so to the costs passed through to buyers). The government's share is booked as government expenditure in 'Industry Sector Change in Nonenergy Expenditures by Entity' ('Change in Thermal Battery Electricity Capacity Construction Subsidies Paid' and 'Change in Thermal Battery Electricity Generation Subsidies Paid'), so total expenditure equals the full cost of generation.  These two subsidies have no cash flow type of their own.  They reach the government revenue accounting through the 'remainder' cash flow type, so only the label differs from the other industry subsidies. Electricity generation subsidies are paid on energy actually served, and construction subsidies on capacity built that year. 'Change in Thermal Battery Dedicated Electricity Costs by Recipient ISIC Code' assigns the revenue to the industries that build and operate power plants, using the electricity sector's shares of costs by ISIC code, and the same amount appears as revenue for the nonenergy industries entity.

**Subsidies for batteries.** Two levers act on thermal batteries.

* *Investment credit.* 'Thermal Battery Investment Subsidy Amount Paid' = the lever 'Perc Subsidy for Thermal Battery Equipment This Year' times 'TBCC' times new battery energy service, summed over heat bands, times 'Industry Eligibility for Clean Heat Credits'. The government pays it in the year of purchase.
* *Production credit.* The lever 'Subsidy for Thermal Battery Heat Production' is entered in output currency per medium primary energy unit of heat service ('BpTPEU BTU per Medium Primary Energy Unit'; one million BTU in the U.S. EPS). As with the generic clean heat credit, the rate is locked in the year a battery is installed ('Thermal Battery Production Subsidy Rate by Vintage') and ends after 'TBPD Thermal Battery PTC Duration' years. 'Thermal Battery Production Subsidy Amount Paid' pays each vintage's rate on its energy service (the vintage's output times its battery share times the start-year intensity), plus this year's new batteries at the current rate. The eligibility setting multiplies it.

There are no baseline (BAU) thermal battery credits, so each payment is its own change from BAU ('Change in Thermal Battery Investment Subsidies Paid' and 'Change in Thermal Battery Production Subsidies Paid'). The government pays them as 'indst clean heat subsidy', the same cash flow type as the generic clean heat credits, and the 'GRA for Industry Clean Heat Subsidies' setting governs how the government finances them. The production credit goes to the receiving industry's ISIC code and the investment credit to ISIC 64T66, as in [Industry - Financing and Cost of Capital](industry-financing). Both are government transfers, so the input-output model excludes them from the demand it sees.

<!-- SCREENSHOT NEEDED: View "Industry - Cash Flow" in EPS.mdl 5.0.0, showing the thermal battery payments: 'Amount Spent on Thermal Battery Grid Charging Electricity', the dedicated electricity cost variables, and 'Change in Thermal Battery Investment Subsidies Paid' and 'Change in Thermal Battery Production Subsidies Paid'. Suggested filename: industry-thermal-batteries-CashFlow.png -->

## Policy Levers

| Lever (Policy Control Center) | What it does |
| --- | --- |
| 'Perc Subsidy for Thermal Battery Equipment' (by heat band, 0 to 100 percent) | Investment credit: share of the battery's capital cost paid by the government |
| 'Subsidy for Thermal Battery Heat Production' (by heat band) | Production credit: currency per million BTU of heat service, for the credit duration (10 years in the U.S. EPS) |

The control setting 'Industry Eligibility for Clean Heat Credits' decides which industries can claim these credits. Other policies also reach thermal batteries: a lower cost of capital for clean equipment, electricity price policies, subsidies for new electricity capacity or generation (for the off-grid plants), and the carbon tax (through the cost of the cheapest fuel the battery competes against). See the Policy Design Guide page [Thermal Battery Subsidies](thermal-battery-subsidies).

## Input Data

| Input | What it holds | U.S. EPS source |
| --- | --- | --- |
| TBCC | Capital cost per unit annual energy served, by heat band (2012 USD per BTU a year, electricity equivalent): 1.82e-5, 1.78e-5, 1.37e-5, 1.26e-5 and 1.26e-5 from the lowest band to the highest | Rissman and Gimon (2023), *Thermal Batteries: Decarbonizing U.S. Industry While Supporting a High-Renewables Grid*, Energy Innovation (component costs: charging equipment, steam-side heat delivery, storage medium); Stack, Curtis and Forsberg (2019), *Applied Energy* (blower discharge cost for bands without steam); EIA Manufacturing Energy Consumption Survey 2022, Table 5.2 (steam share by industry) |
| TBEM | Share of each band's buyers who can use a battery | Rissman and Gimon (2023); DOE Advanced Manufacturing Office, *Iron and Steel Bandwidth Study* (2015), as cross-check |
| TBRTE | Round trip efficiency by heat band (0.98 up to 200 C, 0.95 above) | Dominguez, Paliwal and Phadke, UC Berkeley Goldman School of Public Policy working paper (draft, December 2025); Rissman and Gimon (2023) corroborates the 95 percent figure |
| TBS | Entry shareweight (calibrated) | Compilation of U.S. thermal battery deployments from vendor releases and trade media, plus EPS calibration runs |
| TBMS, TBMLE | Charging mode shareweights and logit exponent | EPS design choices (exponent follows the form and size of the fuel choice coefficient, with a note that it is a judgment value) |
| TBPD | Duration of the production credit | Convention of recent U.S. federal production tax credits (10 years) |
| TBCH | Hours per day of grid charging | Rissman, comment on issue #387 of the EPS repository; consistent with Rissman and Gimon (2023) |

<!-- TODO: P1 N20: Rissman and Gimon do not say whether their component costs are equipment-only or installed; the competing equipment was moved to an installed-cost basis in the model, TBCC was left as is (decision: keep) -->
<!-- TODO: P1 A2: the TBMLE About tab says -6 matches the fuel choice coefficient (-3); the sentence is to be corrected, the value stays -->
<!-- TODO: verify (narrowed): the Rissman and Gimon (2023) web page (Energy Innovation, published July 2023) was read for title and publisher only, not for the cost components or efficiency. Stack et al., the Berkeley Goldman School working paper and the DOE bandwidth study were not checked -->

---
*This page was last updated in version 5.0.0.*
