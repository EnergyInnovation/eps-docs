---
title: Endogenous Learning
---

## Defining Endogenous and Exogenous Learning

In the context of the Endogenous Learning sheet, the word "Learning" refers to research and development (R&D) progress that drives down the costs of certain types of technology.

Computer models can simulate learning in one of two ways: exogenous or endogenous.

- **Exogenous learning** takes data from outside of the simulation to determine the rate at which R&D progress occurs.  For example, the computer may take in (as input data) a schedule of prices of a particular type of technology, with lower and lower costs specified in each subsequent year.  Therefore, the price of this technology in the last year of the model run is known even without running the model.

- **Endogenous learning** calculates cost declines based on cumulative deployment of that technology up through each year of the model run.  The more widely that technology has been deployed, the lower the price gets.  This is typically specified as a percentage cost decline per doubling of cumulative deployment, to represent diminishing returns for each fixed quantity of technology deployed.  The theory behind endogenous learning is that cost declines do not come about simply because time has passed: cost declines are a consequence of scientists, engineers, and designers learning how to do things more cheaply as they deploy and optimize the technology, again and again, at larger scales.

## When to Use Each Type of Learning

Which type of learning is best to model a particular technology often comes down to the maturity level of that technology.

Exogenous learning is often the best choice for relatively mature technologies: those that have been in widespread commercial deployment for decades.  Examples include coal-fired power plants, natural gas furnaces in buildings, and gasoline-using internal combustion engine cars.  Such a large quantity of these technologies has been deployed to date that the increase in deployment over the course of the model run, as a percentage of the historical cumulative total deployment, is likely to be very small.  This may under-estimate the R&D advancement that is still possible for many mature technologies.  (For example, consider the substantial increases in gasoline-engine automobile fuel economy that have occurred in recent years in many countries.)  R&D advancement for mature technologies is not strongly linked to their deployment quantity, as people have already deployed so much of this technology that they've learned what they can from deploying it repeatedly and at scale.  A more important driver of advancement of mature technologies is the effort spent on optimizing them, sometimes using concepts or ideas from related fields of technology and engineering.  This effort can be spurred by policy, such as tightening fuel economy standards on vehicles, or a carbon tax.

Most technologies simulated in the EPS are mature technologies that utilize exogenous learning.

Endogenous learning is often the best choice for relatively newer technologies: those that have already achieved commercialization and are being sold in the market, but which have not been widely deployed for more than a decade or so.  Companies have not deployed these technologies frequently enough, at large enough scale, to have figured out all of the main cost-cutting and optimization techniques.  Deploying more of these technologies leads to discoveries and cost reductions.

The EPS uses endogenous learning for the following technologies:

- carbon capture and sequestration (CCS) equipment
- solar PV capacity (both utility-scale and distributed)
- onshore wind capacity
- offshore wind capacity
- batteries (including the batteries inside electric vehicles and grid batteries)
- industrial heat pumps (the electric equipment that supplies industrial heat below 200 degrees C)

<a id="red-soft-costs"></a>

### Hard and Soft Costs

For solar and wind capacity, the endogenous learning is only applied to a portion of the costs, called the _hard costs_.  The remainder, _soft costs_, include the cost of things such as installation, supporting components such as frames/racks on which to mount solar panels, etc.  The soft costs of these technologies are handled via exogenous learning.

### Very New Technologies

Endogenous learning is not suitable for technologies that are too new (for instance, ones that haven't been commercialized yet).  These technologies may have a very small base of installed equipment (possibly even zero) from which to calculate doublings of the quantity of installed equipment.  This can lead to a large number of doublings of capacity in a very short time, as a technology moves from the laboratory bench to an early demonstration project or first commercial project, leading to unrealistically high predicted rates of cost declines.  Technologies in a laboratory are too new to follow predictable learning curves and should be modeled using exogenous learning (based on known costs from laboratory work and early demonstration deployments) until it has achieved enough of a foothold in the market to use as a meaningful base quantity from which doublings may be calculated.

There are ways around this issue, such as assuming a new technology will follow the same curve as an older, conceptually similar technology.  However, this approach can be inaccurate.

Some technologies the EPS models using exogenous learning because they are too new or too small-scale to use endogenous learning include:

- Direct air capture / geoengineering equipment
- Hydrogen electrolyzers
- Hydrogen vehicles

## Relationship to EPS R&D Levers

The EPS includes a set of R&D levers that allow the user to increase the rate of technological advancement in his/her scenario relative to the BAU case.  The effect of these levers is additive to BAU learning, irrespective of whether the BAU learning was calculated exogenously or endogenously.

## Technology Deployment Outside the Modeled Region Affects Learning

In a world where technical knowledge is instantly shared and known globally, the total cumulative deployment of a technology worldwide would be the only driver of learning rate.  In a country where all knowledge is generated internally, and nothing is learned from the outside world, the deployment of the technology within the modeled region would be the only driver of learning rate.  The real world is situated between these two extremes.  Deployment of a technology outside the modeled region does influence the cost of the technology inside the modeled region, but not to the same extent as technology deployment within the modeled region.  We account for this using an input variable, `FoTOMRAEL Fraction of Technology Outside Modeled Region Affecting Endogenous Learning`, which is used to discount the effect of deployment outside the modeled region.

When modeling a country where little if any R&D work is done, and where industries tend to simply follow best practices developed abroad, `FoTOMRAEL` should be close to 1, indicating that global deployment, not local deployment, is the sole driver of learning in that region.  In contrast, when modeling a country that conducts a great deal of R&D and is on the cutting edge in developing novel best practices for manufacturing or product design, `FoTOMRAEL` should be smaller.

## Model Structural Components

In the EPS, actual costs paid for technology are calculated in the various sectors where that technology is purchased (e.g. industry, electricity, buildings, and transportation).  The role of the Endogenous Learning sheet is to calculate a ratio for each technology that uses endogenous learning specifying the cost of the technology in the current model year relative to the previously simulated year.  These values are then used in other sectors.

The endogenous learning feature only applies when there is no input data specified for a technology in a given model year. This means that a user could supply exogenous cost data for wind and solar through the entire model run and bypass the endogenous learning feature for electricity capacity below. The US model uses historical wind, solar, and battery cost data for the first few years of the model run, then transitions to endogenous learning for years where we do not have observed cost data.

### CCS

CCS deployment is measured in quantity of CO<sub>2</sub> captured and stored annually, which correlates to the amount of operating CCS equipment.  We assume CCS equipment does not retire in meaningful quantities during the model run, so we can compare the amount of CO<sub>2</sub> sequestered in each year with the amount sequested in the previous time step, without needing to do stock-and-flow tracking.

The CCS component begins with time-series input data specifying the quantity of CO<sub>2</sub> sequestered globally, including within and outside of the modeled region.  The amount sequestered within the modeled region (from the EPS's [CCS sheet](ccs)) is subtracted to obtain the total outside the modeled region, and this is discounted by the `FoTOMRAEL Fraction of Technology Outside Modeled Region Affecting Endogenous Learning` (as described above).  This is time-series data, so we store and remember the total amount of capacity affecting learning that existed in the previous year, to serve as our base from which doublings of deployed technology are calculated.

![amount of CCS deployment affecting learning](/img/endogenous-learning-CCSAmtAffectingLearning.png)

We compare the amount of CO<sub>2</sub> sequested this year to the amount in the last year, calculating the fraction of doublings that have occurred. The cost in the current year declines by the percentage decline per doubling of capacity specified in input data.  If the amount sequestered falls relative to the prior year, costs are held flat rather than increasing.

![ccs cost as fraction of first year cost](/img/endogenous-learning-CCSCostFraction.png)

### Solar PV, Onshore Wind, and Offshore Wind

The calculations for electricity capacity types governed by endogenous learning (solar PV, onshore wind, and offshore wind) start out similarly to those for CCS, except that the input data already exclude the modeled region.  We take in time-series input data on projected deployment outside the modeled region (in-region capacity is removed in the input data workbook, not in the model), and use `FoTOMRAEL` to limit the contribution of deployment outside the modeled region to learning calculations.  We store the last year values to use as a baseline for doublings, using input data on the start year amount (defined as the year before the first simulated year) of global capacity for use in the first time step.

![amount of electricity capacity deployment affecting learning](/img/endogenous-learning-ElecCapAmtAffectingLearning.png)

We sum new utility-scale capacity additions and new distributed electricity capacity additions of each type each year.  (Distributed solar PV tends to be the only significant distributed capacity type here, given the rarity of small-scale wind / rooftop turbines.)  We then accumulate these annual additions into a running total of cumulative capacity built, which is the quantity that drives learning. We delay the accumulation by an additional time step to avoid circularity (because the cost of renewables factors into how much is built in the current year), using start year values for the first simulated year.

![calculating last year electricity capacity](/img/endogenous-learning-ElecCapLastYearCap.png)

We compare the cumulative capacity built as of last year (plus this year's capacity outside the modeled region affecting learning) to the same total one year earlier.  We calculate the number of doublings and apply the percentage decline in costs per doubling to find the ratio of current year costs to last year costs for each capacity type.  Because retirements of wind and solar are not significant during the model run, the cumulative-built total is a close approximation of the global installed base of these technologies; we track cumulative additions explicitly rather than relying on the current fleet so that learning is driven by deployment history rather than by the timing of any retirements.  As with the other technologies, a decline in the deployment base never increases costs.

![electricity capacity cost as fraction of first year cost](/img/endogenous-learning-ElecCapCostFraction.png)

In the Electricity and Buildings sectors, this fraction is applied only to the hard costs associated with new capacity, while soft costs can decline according to an exogenous schedule, as noted above.

### Batteries

Endogenous learning for batteries is based on the sum of deployment of grid batteries (standalone and hybrid, including policy-mandated grid batteries) and batteries inside electric vehicles (EVs), which make up the vast majority of deployed battery capacity (at least in the first modeled year).  We assume no meaningful retirement of grid batteries during the model run, so we calculate total deployment based on last-year capacity as calculated in the Electricity sector (we introduce a one year time delay to prevent circularity).

We cannot assume that no EVs retire during the model run, so we need to track cumulative deployed EV battery capacity using a stock-and-flow approach.  Since the technology selection of newly-purchased vehicles in the current model year depends on EV's prices, we need to introduce a one-timestep delay.  All stocks are only updated after non-stock variables, so we add the new vehicles from last year to the stock as well as to a total containing the cumulative vehicles deployed through last year, which includes the stock (all vehicled deployed up through two years ago) and last year's deployment.

![cumulative vehicles deployed](/img/endogenous-learning-Vehicles.png)

We convert the cumulative total deployed vehicles to cumulative deployed battery capacity, with different capacities assigned to different vehicle types (e.g. electric cars vs. electric buses, etc.) and to fully battery-electric vehicles vs. plug-in hybrid vehicles (which tend to have smaller batteries).

![EV battery capacity](/img/endogenous-learning-EVBatteryCap.png)

We sum EV and grid battery capacities to find the total cumulative battery capacity deployed to date.

![total battery capacity](/img/endogenous-learning-TotBatteryCap.png)

The next section is similar to the analogous sections in the CCS and electricity capacity calculations, discussed above.  We take in global battery deployment data, separate out a portion of out-of-region deployment that influences in-region learning, and save the last-year battery capacity as a baseline from which to calculate doublings.

![amount of battery capacity deployment affecting learning](/img/endogenous-learning-BatteriesAmtAffectingLearning.png)

We compare the amount of battery capacity that exists in the current year to the amount that existed in the last year.  We calculate the number of doublings and apply the precentage decline in costs per doubling to find the ratio of current year costs to last year costs.  If battery capacity falls relative to the prior year, costs are held flat rather than increasing.

![battery capacity cost as fraction of first year cost](/img/endogenous-learning-BatteriesCostFraction.png)

The resulting fraction is used to reduce the cost of EV batteries (but not other EV components) in the Transportation sector, and to reduce the cost of grid batteries in the Electricity sector.

### Industrial Heat Pumps

Industrial heat pumps are a newer technology whose cost is expected to fall as more are built.  The industry sector uses endogenous learning for the capital cost of electric equipment that supplies heat below 200 degrees C, where heat pumps are the main electric technology.  Below 100 C, all of this equipment is a heat pump.  Between 100 and 200 C, it is a mix of heat pumps and electric boilers, and the mix differs by industry.  Learning applies only to the heat pump part of the cost.  Electric equipment for higher temperatures (resistance heaters, induction, and others) does not learn endogenously.

The structure differs from the other technologies in two ways.  First, it compares cumulative deployment with the start-year total, rather than comparing each year with the one before.  Second, the learned cost is applied on the [Industry - Main](industry-ag-main) sheet, and there is no input cost series that can override it.  The Endogenous Learning sheet calculates the fraction by which the heat pump cost has fallen.

<!-- SCREENSHOT NEEDED: View "Endogenous Learning" in EPS.mdl 5.0.0, section "Heat Pump Learning", showing 'New Industrial Heat Pump Heat Output Capacity', 'Cumulative Industrial Heat Pump Heat Output Deployed', 'Start Year Industrial Heat Pump Heat Output', 'BGHPC BAU Global Heat Pump Capacity', 'Heat Pump Capacity Outside Modeled Region Affecting Learning', 'Heat Pump Capacity Affecting Learning', 'Heat Pump Cost Reduction from Learning'. Suggested filename: endogenous-learning-HeatPumps.png -->

**Experience.**  Industrial heat pumps share compressors, heat exchangers, and controls with heat pumps in buildings, so the experience base is all heat pumps worldwide, in buildings and in industry.  The input 'BGHPC BAU Global Heat Pump Capacity' gives the cumulative worldwide deployment in the BAU case, in BTU of heat output per year.  We split the experience into two parts, as for the other technologies.

* Outside the modeled region: we subtract the region's own BAU deployment of industrial heat pumps from the global total, and discount the rest by 'FoTOMRAEL Fraction of Technology Outside Modeled Region Affecting Endogenous Learning' (see above), floored at zero ('Heat Pump Capacity Outside Modeled Region Affecting Learning').  Subtracting the region's own deployment lets the same global file serve every region.
* Inside the modeled region: the start-year installed base of industrial heat pumps, plus the heat output of all heat pump equipment bought since ('Cumulative Industrial Heat Pump Heat Output Deployed').  We find each year's purchases from the energy use of newly bought electric equipment below 200 C, times 'IECCpUAEU Heat Pump Heat Output per Unit Electric Equipment Energy Use' (the heat that heat pumps deliver per unit of electricity used by the electric equipment, by industry and band) ('New Industrial Heat Pump Heat Output Capacity').  The count includes replacements, in the same way the other technologies count purchases.  The cumulative total is a stock, so this year's purchases lower the cost from next year, which avoids a loop between cost and purchases.

The sum is 'Heat Pump Capacity Affecting Learning'.  The BAU case has its own copy of every step, built from BAU deployment, so the policy case can learn faster or slower than BAU if a policy changes how many heat pumps the region buys.

**Cost reduction.**  We count the doublings of experience since the start year: the base-2 logarithm of 'Heat Pump Capacity Affecting Learning' divided by its start-year value ('Start Year Heat Pump Capacity Affecting Learning').  The ratio is floored at one, so costs never rise if the experience counted falls.  The cost reduction is:

'Heat Pump Cost Reduction from Learning' = 'FoHPCSL Fraction of Heat Pump Cost Subject to Learning' x (1 - (1 - 'PDiHPCpDoC Perc Decline in Heat Pump Cost per Doubling of Capacity') ^ doublings)

On the Industry - Main sheet, the capital cost of electric equipment below 200 C is multiplied by one minus the heat pump share of that cost ('IECCpUAEU Heat Pump Share of Electric Equipment Capital Cost') times the cost reduction ('Industrial Equipment Capital Cost per Unit Annual Energy Use after Heat Pump Learning').  The share is 1 below 100 C and lower between 100 and 200 C, where electric boilers make up the rest.  The learned cost then flows into the fuel choice and the cash flows; see [Industry - Fuel Choice and Equipment Costs](industry-fuel-choice).

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Industrial Equipment Base Capital Cost per Unit Annual Energy Use', 'IECCpUAEU Heat Pump Share of Electric Equipment Capital Cost', 'Industrial Equipment Capital Cost per Unit Annual Energy Use after Heat Pump Learning'. Suggested filename: endogenous-learning-HeatPumpCost.png -->

**Turning learning off.**  Setting 'PDiHPCpDoC' or 'FoHPCSL' to zero makes the cost reduction zero in every year and leaves the model's results unchanged from a model without heat pump learning.

**Input data.**  In the U.S. EPS:

* 'BGHPC' is built from the International Energy Agency's Global Heat Pump Monitor 2026 (annual global heat pump sales, 2019 to 2025, and sales in 2035 under three scenarios), and from the IEA's *The Future of Heat Pumps* (2022) for the installed capacity in 2021 and equipment lifetimes.  Sales are run in a straight line to the scenario's 2035 value and then to 2050, using the ratio of 2050 to 2035 sales in the IEA's Energy Technology Perspectives 2024 (taken from a secondary summary).  The installed stock is rolled forward from 2021, and the series is converted to BTU of heat per year at 5,240 operating hours, the figure used for industrial heat pumps in the equipment cost workbook.  The default scenario is the IEA's Stated Policies Scenario.  The workbook includes alternatives, and the installed base includes some units used mainly for cooling, which makes the base higher and the learning slower.
* 'PDiHPCpDoC' is 0.0586, or about 5.9 percent per doubling.  We set it so that the worldwide experience path in 'BGHPC' reproduces the cost decline that the Danish Energy Agency projects for industrial high-temperature heat pumps from 2025 to 2050 (the average of its up-to-125 C and up-to-150 C classes).  We do not use fitted learning rates from building heat pumps (for example, about 17 percent per doubling for Swiss heat pumps in 1980 to 2004), because they describe a different product.
* 'FoHPCSL' is 1: the whole heat pump cost learns, since the rate is fitted to the whole cost.
* 'FoTOMRAEL' is 0.25 in the U.S. data.
* In the U.S. data, worldwide experience grows by about 2.7 doublings between 2025 and 2050.  At the rate above, this lowers the BAU heat pump cost by about 15 percent by 2050.  The U.S. is a small part of the experience base, so policies that raise U.S. heat pump purchases change the result only slightly.

<!-- TODO: staff to confirm: the 'FoHPCSL' workbook describes the learning cost as the price of the heat pump unit alone, but the capital cost that learning reduces is on an installed basis (equipment plus installation); decide whether installation costs should learn -->

<!-- TODO: verify against the primary document: the 2050 sales ratio in 'BGHPC' comes from a secondary summary of Energy Technology Perspectives 2024, as the workbook About tab states -->

---
*This page was last updated in version 5.0.0.*
