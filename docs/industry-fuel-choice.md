---
title: Industry - Fuel Choice and Equipment Costs
---
## General Notes

This page describes how the Industry sector decides which fuel new industrial equipment will use, what that equipment costs, and how policies change the decision.  It covers six topics:

* the choice among fuels for new equipment (a relative-cost logit), including shareweights, floors, and logit exponents
* the costs that enter the choice, and the installed equipment costs behind them
* how carbon prices, fuel taxes and subsidies, equipment subsidies, shifting mandates, and hydrogen policies act through the choice
* byproduct and secondary fuels, which industries produce and burn themselves
* the biomass supply curve and the corn feedstock for ethanol
* how the result becomes industrial fuel use

The page continues from the [Industry and Agriculture - Main](industry-ag-main) sheet and the [Industry - Efficiency Measures and Equipment](industry-efficiency-measures) page.  The equations described here are the same in every EPS region.  Only the input data differ by region, and we note U.S. input data where they matter.

Throughout this page, "BAU" means the business-as-usual case.  Almost every variable here has a BAU twin that uses BAU costs and no policy levers, so the model can report changes relative to BAU.  We describe the policy-case variable and leave out the twin.

The choice described here sets the fuel mix of new equipment in every industry, with two exceptions.  The process end uses of iron and steel (241), meaning heat, cooling, machine drive, and other processes, get their energy from the [steel production module](industry-steel); steel's facility HVAC, lighting, and other nonprocess equipment still use the choice.  For cement and other nonmetallic minerals (239), the choice covers the energy outside the kilns, and the [cement module](industry-cement) adds its own kiln energy.  For chemicals (20), the choice sets the generic equipment mix, and the chemicals levers described on the [chemicals page](industry-chemicals) add electricity for electrified heat and change feedstock use on top.

### Fuels and Processes

The model tracks ten industrial fuels: electricity, hard coal, natural gas, biomass, petroleum diesel, purchased heat, crude oil, heavy or residual fuel oil, LPG (propane or butane), and hydrogen.  Hydrogen is one fuel here; the mix of green, low carbon, and other hydrogen behind it is handled on the [Hydrogen Supply](hydrogen-supply) sheet.

The choice is made separately for each industry and each industrial process.  The processes are the five heat temperature bands (below 100 C, 100 to 200 C, 200 to 500 C, 500 to 1000 C, and above 1000 C), cooling, machine drive, other processes, facility HVAC, facility lighting, and other nonprocess equipment.  The [Efficiency Measures and Equipment](industry-efficiency-measures) page describes the processes and the stock of equipment.  That page also explains "electricity equivalent" terms: the model compares fuels by the electricity a machine would need to give the same service, and converts to a fuel's own energy using 'PIFURfE Percentage Industry Fuel Use Reduction for Electricity'.

## How New Equipment Chooses a Fuel

Only equipment bought this year makes a choice.  Equipment bought in earlier years keeps the fuel mix it was bought with until it retires.  Because of this, a change in prices or policy shifts fuel use gradually, as the stock of equipment turns over.

### The Logit

For each industry and process, every fuel gets a weight, and a fuel's share of new equipment is its weight divided by the sum of the weights ('Share of New Industrial Equipment Allocated by Fuel Type in Electricity Equivalent').  The weight is:

'Industrial Equipment Fuel Choice Weight' = 10,000 x 'Effective Industrial Equipment Shareweights' x (cost of the fuel / cost of the cheapest eligible fuel) ^ 'IELC Industrial Equipment Logit Coefficient for Fuel Choice'

The cost is 'Industrial Equipment Annual Costs and Annual Financing Repayment per Unit Energy in Electricity Equivalent', described below.  The cheapest eligible fuel ('Minimum Eligible Fuel Cost per Unit Energy in Electricity Equivalent') is the lowest cost among fuels with an effective shareweight above zero (see below).  Fuels with a zero shareweight are kept out of the minimum, because they often have a cost of zero in the data, which would otherwise look cheapest.  Costs are floored at a tiny positive number to avoid dividing by zero.

The exponent is negative, so a fuel that costs more than the cheapest fuel gets a smaller weight.  With the U.S. exponent of -3, a fuel that costs twice as much as the cheapest one gets one eighth of the weight, before shareweights are considered.  A more negative exponent makes the choice more sensitive to cost.

We use a ratio to the cheapest fuel, rather than the cost itself, so that the choice depends only on how fuel costs compare with each other.  The weights do not change if all costs are expressed in a different currency or output basis, and the weight of the cheapest eligible fuel always equals its shareweight times 10,000, so a very large exponent or cost level cannot push every weight in an industry and process to zero.  This form is the same one used for stationary-sector fuel choices in the Joint Global Change Research Institute's GCAM model.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Industrial Equipment Fuel Choice Weight', 'Minimum Eligible Fuel Cost per Unit Energy in Electricity Equivalent', 'IELC Industrial Equipment Logit Coefficient for Fuel Choice', 'Effective Industrial Equipment Shareweights', 'Share of New Industrial Equipment Allocated by Fuel Type in Electricity Equivalent'. Suggested filename: industry-fuel-choice-Logit.png -->

For heat processes, thermal batteries also compete in the same logit in the industries where they are allowed; see [Industry - Thermal Batteries](industry-thermal-batteries).

### Logit Exponents: Fuel Choice and Process Choice

The model has two logit exponents, because the two kinds of choice differ.

* 'IELC Industrial Equipment Logit Coefficient for Fuel Choice' governs the choice of fuel for new equipment (this page) and of a thermal battery against fuels.
* 'IELC Industrial Equipment Logit Coefficient for Process Choice' governs choices among whole technology options, such as cement production pathways and chemicals abatement options.  These are bigger, less reversible choices between different kinds of plant.

Steel uses its own exponent, 'PMLE Production Pathway Logit Exponent', for the choice among steel production routes.

In the U.S. input data, the fuel choice exponent is -3 and the process choice exponent is -6.  The fuel choice value follows GCAM's value for industrial fuel choice; studies of how industry substitutes between fuels when prices change (a meta-analysis by Stern and plant- and country-level studies listed in the input workbook) imply exponents of roughly -2 to -4.5 once the share of fuel and carbon in total cost is accounted for.  For process choice, we found no empirical estimates.  The workbook explains that at -3, the model sent about a fifth of new cement kilns in 2050 to options costing more than twice the conventional kiln.  Both exponents are input data and each region can set its own.

<!-- TODO: P1 row 33 / the IELC workbook About: the fuel-choice exponent applies to total cost (fuel, carbon, and capital), while GCAM applies its -3 to fuel cost alone; the workbook states that the EPS responds to fuel and carbon prices somewhat less than GCAM at the same value -->

### Shareweights

The shareweight 'IES Industrial Equipment Shareweights' (by industry, fuel, and process) captures everything about a fuel that cost does not: the technical fit with the process, the supply infrastructure, and the habits and constraints of each industry.  It is a constant in the U.S. input data.  The model reads it as a time series, and the U.S. files hold the same value in every year.

Shareweights are calibrated, not measured.  For each industry and process, the U.S. shareweight of a fuel is solved so that, at start-year costs, the model's choice reproduces the start-year fuel mix for that industry and process.  The solution has a closed form: the target share times (the fuel's cost / the cheapest eligible fuel's cost) raised to the negative of the exponent, scaled to sum to one.  The calibration workbook takes the costs from a zero-policy model run and the targets from the start-year fuel use data.  This has three consequences that users should know about.

* The shareweights are tied to the exponent and to the costs in the model.  If either changes, the shareweights must be solved again.
* The target is the mix of the existing stock of equipment, not a record of what industry has recently bought.  The main adjustment is for heat in manufacturing: the workbook removes coal and oil from the target for new equipment (and makes similar changes for coal in other processes in the same industries and for soda ash), because Manufacturing Energy Consumption Survey data for 2010 to 2022 and EPA facility reports show that heat equipment added since 2010 has used essentially no coal or oil.  The survey cannot separate electricity from gas choices, so the electricity-to-gas split in the target stays at the stock ratio.
* A fuel with no observed use in an industry gets a shareweight of zero.  The floor described next addresses this for clean fuels.

All shareweights for hydrogen are zero in the U.S. data, because no industry uses hydrogen in the start year.  Hydrogen enters the choice only through the floor, or through the alternate fuel shifting lever described below.

<!-- TODO: P1 F5 / row 19 / N13: the IES values must be re-solved if the refinery crude oil end-use split (P1 row 19) or the two descriptions of electric-versus-fuel savings (PIFURfE vs SYIEUEFbIPaF, P1 N13) change; the U.S. shareweights currently reflect neither change -->

### Floors for Feasible Clean Fuels

A fuel with a shareweight of zero can never be chosen, however cheap, so a calibrated model could not respond to policies that make clean fuels attractive.  We therefore put a small floor under the shareweight of fuels that are technically able to serve a process:

'Effective Industrial Equipment Shareweights' = the larger of 'IES Industrial Equipment Shareweights' and 'MSfFIEF Minimum Shareweight for Feasible Industrial Equipment Fuels' x 'FIEF Feasible Industrial Equipment Fuels'

'FIEF Feasible Industrial Equipment Fuels' is a 0-or-1 mask by fuel and process.  In the U.S. input data, the mask marks only electricity (in every process), purchased heat (in facility HVAC), and hydrogen (in the three heat bands above 200 C).  Conventional fuels are left at zero on purpose: with a floor on cheap conventional fuels such as biomass and coal, those fuels broke through at business-as-usual prices in industries where their zero calibrated share reflects barriers that cost does not capture.  The U.S. floor 'MSfFIEF' is 0.001.  Setting it to zero removes the floor and leaves the calibrated model unchanged.

At a floor of 0.001 and an exponent of -3, a floored fuel needs a large cost advantage over the incumbent fuels before it wins meaningful share.  The floor is therefore a way to let clean fuels respond to strong policy, not a quiet deployment in the baseline.

In cement and other nonmetallic minerals (239), the shareweights and the floor are both scaled to the energy left outside the kilns, because the cement module handles the kilns.

<!-- TODO: P1 row 33: the U.S. mask marks fewer cells than the workbook's About says (70 versus 78) and the Checks tab fails; the P1 recommendation widens the mask for purchased heat below 200 C and may raise the floor; prose changes if adopted -->

## Costs in the Choice

The cost of each fuel in the choice is the cost of buying and running the equipment for its lifetime, expressed as a present value per unit of annual energy use.  It has five parts.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Industrial Equipment Annual Costs and Annual Financing Repayment per Unit Energy in Electricity Equivalent', 'Present Value of Industrial Equipment Costs per Unit Energy', 'Present Value of Industrial Equipment Annualized Capital Costs', 'Present Value of Industrial Equipment Costs per Unit Energy including Clean Heat Subsidy'. Suggested filename: industry-fuel-choice-CostStack.png -->

1. **Capital cost.**  The capital cost per unit of annual energy use ('Industrial Equipment Capital Cost per Unit Annual Energy Use') is converted to a yearly payment using the industry's cost of capital and the repayment period ('Capital Recovery Factor by Industry Fuel and Process', 'RPfFISCC Repayment Period for Financed Industry Sector Capital Costs'), and then summed over the repayment years with the industry's weighted average cost of capital ('Industrial Equipment Capital Annuity Factor').  The two steps nearly cancel, so the capital cost enters the choice at close to its price tag.  Policies that cut the cost of capital for clean equipment change the first step.  See [Industry - Financing and Cost of Capital](industry-financing).
2. **Fuel price.**  The present value of the pretax price of the fuel over the equipment's lifetime ('Present Value of Pretax Industrial Fuel Price in Future Years').  See "Looking Ahead" below.
3. **Fuel taxes and subsidies.**  The present value of taxes or subsidies on the fuel over the lifetime ('Present Value of Industrial Fuel Tax or Subsidy Rate by Fuel in Future Years').
4. **Carbon price.**  The present value of the carbon price on the fuel's emissions over the lifetime ('Present Value of Industrial Fuel Carbon Tax per Unit Energy in Future Years').
5. **Clean heat subsidy.**  For heat processes only, the present value of any per-unit clean heat subsidy is subtracted ('Present Value of Clean Industrial Heat Subsidy').  Capital subsidies for heat equipment reduce the capital cost in part 1.

Parts 2 to 5 are modified for fuels that industries produce themselves as byproducts, as described in the byproduct section below.

We then convert the total to a cost per unit of energy in electricity equivalent terms.  For every fuel except electricity, we divide the cost by one minus 'PIFURfE' (a unit of fuel gives less service than a unit of electricity, so each unit of service costs more).  We then multiply by the ratio of the new equipment's energy intensity to its start-year unit energy factor ('New Industrial Equipment Energy Intensity', 'SYIEUEFbIPaF Start Year Industrial Equipment Unit Energy Factor by Industrial Process and Fuel').  The ratio is measured against the start-year unit energy factor, so it starts near one (the first year already includes one year of baseline improvement, 'BIEEI BAU Industrial Equipment Efficiency Improvement').  It falls as new equipment becomes more efficient, whether from the baseline efficiency path, efficiency standards, or buyers' response to fuel costs.  An electric heat pump with a high efficiency is therefore compared fairly with a boiler: the comparison is per unit of heat, not per unit of fuel burned.  See the [Efficiency Measures and Equipment](industry-efficiency-measures#efficiency-of-new-equipment) page for the efficiency terms.

The fuel part of the cost also drives how efficient buyers make their equipment.  We add the present values of the fuel price, taxes, and carbon price ('Expected Industrial Fuel Cost per Unit Energy for Equipment Decisions'), and compare the policy case with BAU ('Expected Percent Change in Industrial Fuel Cost per Unit Energy').  The input 'EoIEECwEC Elasticity of Industrial Equipment Energy Consumption wrt Energy Cost' converts that change into a change in the energy intensity of new equipment, as described on the efficiency page.

### Looking Ahead: Lifetime and Discounting

Buyers weigh the fuel costs for the period given by 'IESD Average Age at Which Equipment Retires' (by process).  The U.S. input data set it to 10 years for every process.  The costs for each future year are discounted back to the present.  The discount rate is the industry's weighted average cost of capital ('BCoISC Weighted Average Cost of Capital by Industry') plus a behavioral premium, 'HRPfIEP Hurdle Rate Premium for Industrial Equipment Purchases' ('Present Value Discount and Lifetime Window Denominator').  Two twins serve other parts of the cost: 'Present Value Unmasked Discount Factor' uses the cost of capital alone and drives the capital annuity, because financing payments are real cash flows; 'Present Value Unmasked Decision Discount Factor' uses the decision rate and drives the clean heat subsidy.

The premium represents the common finding that firms discount future energy savings much more heavily than their financing cost would suggest, so that an efficient or clean machine that costs more up front but saves on fuel is undervalued.  It is applied to future fuel, tax, carbon price, and subsidy flows, but not to the capital cost, so that the choice reflects the gap between an upfront cost that is fully felt and savings that are heavily discounted.  The premium does not change the financing payments in the cash flows, which use the cost of capital alone.  In the U.S. input data, the premium is set so that the total decision rate is about 20 percent a year, on average across industries.  The workbook lists the evidence behind the value: inputs to EIA's National Energy Modeling System, studies of the implicit discount rates in industrial energy-efficiency decisions, and the discount rates other energy-system models use.

<!-- TODO: staff to confirm: the IESD average-age input is also used as the cost window here, while the retirement curves in the stock average about 40 years for heat (see the TODO on the Efficiency Measures page); the team has not resolved whether 10 years is a deliberate decision horizon -->

The fuel prices for future years come from the business-as-usual price path, adjusted for the changes the policy case makes to energy costs: the removal of subsidies ('Added Thermal Fuel Cost per Unit Energy from Ending Subsidies'), price deregulation, changes in what fuel suppliers charge ('Change in Baseline Energy Costs'), and the biomass supply curve.  See the [Fuels](fuels) page.  A few fuel-specific features:

* Electricity is priced at the average of the pretax electricity price over the five previous years, plus the amount by which the industry's price differs from the sector price, and the price is held flat over the lifetime.
* Natural gas is priced at the industrial price, except for the share of an industry's gas that is priced at the power-sector price ('SoNGPaPSPbIC Share of Natural Gas Priced at Power Sector Price by Industry Category').  This reflects industries that burn their own gas, for which the delivered industrial price overstates the cost.  In the U.S. input data, only oil and gas extraction and energy pipelines and gas processing have a share of 1.
* Hydrogen is priced at 'Smoothed Industry Hydrogen Cost', a blend of the green, low carbon, and other hydrogen costs weighted by their shares of industry hydrogen demand, held flat over the lifetime.  The hydrogen costs come from the [Hydrogen Supply](hydrogen-supply) sheet.
* The carbon price for each future year is the BAU carbon tax schedule plus the additional carbon price the user has set, so buyers know the whole future schedule of the policy they face.  The price is applied to the fraction of the industry subject to the carbon tax ('Fraction of Industry Category Subject to Carbon Tax') and to the taxable emissions intensity of the fuel.  The same term also carries any chemicals CO2 intensity standard price.
* Before the first year in which future policies take effect ('FYIbFP First Year Impacted by Future Policies'), the policy case sees the same prices as BAU.

### Current-Year Fuel Costs

The cash flows and several other modules use the fuel cost of the current year rather than the present value above.  'Industrial Fuel Cost per Unit Energy' (by industry and fuel) is the pretax fuel cost plus 'Industrial Fuel Total Tax or Subsidy Amount per Unit Energy', which is the carbon tax amount ('Industrial Fuel Carbon Tax Amount per Unit Energy'), plus other fuel taxes or subsidies, minus any government-funded cut in the industry's electricity price ('Industrial Electricity Price Reduction Amount per Unit Energy').  The carbon tax amount is the carbon tax rate times the taxable emissions intensity of the fuel ('Industrial Fuel Taxable CO2e Emissions Intensity') times the fraction of the industry subject to the tax, plus any chemicals CO2 intensity standard price.  Electricity adds the industry's price difference from the sector price.  Natural gas applies the power-sector price share described above.  Hydrogen uses the hydrogen cost the industry pays ('Hydrogen Cost Paid by Industry Category').  Biomass includes the biomass supply curve price increase described below.  The cement, steel, and chemicals modules use this cost for their operating costs, and 'Amount Spent on Industry Fuels' uses it for the cash flows.

## Installed Equipment Costs

The input 'IECCpUAEU Industrial Equipment Capital Cost per Unit Annual Energy Use' gives the capital cost of equipment per unit of energy it uses each year, by fuel and process.  The workbook builds each value from exemplar equipment: heat pumps, electric boilers, resistance and induction heaters, fossil-fuel boilers, and fired heaters, with technology blends for the heat bands and exemplars for other processes.

### Installed Basis

All values are installed costs: equipment plus engineering, civil works, connection inside the site, installation, and commissioning.  Where a source prices only equipment, the workbook divides by one minus an installation share.  In the U.S. data, the installation shares come from the Danish Energy Agency's industrial process heat technology catalogue: 60 percent for heat pumps, 25 percent for electric boilers, 34 percent for gas and oil boilers, 40 percent for coal and biomass boilers, and 33 percent for direct-fired burners and electric heating elements.  The agency treats these as retrofits at existing plants, which suits the EPS because most new industrial equipment replaces retiring equipment.  Owner's costs, financing during construction, lost production, and utility grid upgrades are not included.

A separate input, 'IECCpUAEU Installation Share of Industrial Equipment Capital Cost', gives the installation share for every fuel and process.  The model uses it only to route spending, as described under cash flows below.

### Electric Equipment Below 200 C

Below 200 C, electric equipment is a mix of heat pumps and electric boilers, and the mix differs by industry.  The input is therefore read by industry for these two bands ('IECCpUAEU Electric Equipment Capital Cost per Unit Annual Energy Use for Low Temperature Heat').  The cost is stated per unit of electricity used, not per unit of heat delivered: heat pump prices are usually quoted per kW of heat, so the workbook multiplies by each technology's heat-to-electricity ratio, which raises the cost per unit of electricity.  Below 100 C all electric equipment is a heat pump.  Between 100 and 200 C, it is a mix of heat pumps and electric boilers, using each industry's heat mix.  Each technology uses the same efficiency as the 'PIFURfE' input, so cost and efficiency describe the same equipment.

The heat pump cost falls over time as deployment grows; see [Endogenous Learning](endogenous-learning#industrial-heat-pumps).  In the model, the learned cost is in 'Industrial Equipment Capital Cost per Unit Annual Energy Use after Heat Pump Learning'.

### Other Adjustments

Three further steps turn the input into the cost of new equipment each year ('Industrial Equipment Capital Cost per Unit Energy Before Clean Heat Subsidy'):

* The R&D lever 'RnD Industry Capital Cost Perc Reduction' (by process and fuel, from 0 to 0.4) reduces the capital cost by the user's percentage, phased in by the policy implementation schedule.  It applies to every process, including other nonprocess equipment, where it applies after the blend with mobile equipment described next.
* For other nonprocess equipment, a share of the energy is used by mobile equipment ('PoONEUTiMEbIC Perc of Other Nonprocess Eqpt E Use That is Mobile Eqpt by Indst Category'), which has its own cost ('IECCpUAEU Industrial Eqpt Capital Cost per Unit Annual E Use for Mobile Eqpt').  The two are blended by that share.
* More efficient equipment costs more.  The price rises with the improvement in energy intensity relative to BAU ('Price Increase for New Indst Eqpt Due to Energy Intensity Improvement'), as the [Efficiency Measures and Equipment](industry-efficiency-measures#efficiency-of-new-equipment) page describes.

Clean heat investment subsidies are then taken off the capital cost of heating equipment ('Clean Industrial Heat Investment Subsidy Rate'); see the financing page.

### Spending on New Equipment

The cost of new equipment also drives the cash flows.  We multiply the energy use of the new equipment by the capital cost per unit of energy and split the result into purchase spending and installation spending using the installation share ('New Industrial Fuel Equipment Purchase Cost', 'New Industrial Fuel Equipment Installation Cost').  We subtract the BAU values to find the changes ('Change in Industrial Fuel Equipment Purchase Spending', 'Change in Industrial Fuel Equipment Installation Spending').  Each is sent to the industries that receive it using the inputs 'SoCaOMSbRIC Share of Industrial Fuel Equipment Purchase Spending by Recipient ISIC Code' and 'SoCaOMSbRIC Share of Industrial Fuel Equipment Installation Spending by Recipient ISIC Code' (rows of the SoCaOMSbRIC input file).  In the U.S. data, purchases go to other machinery manufacturing (ISIC 28), and installation goes to construction (41T43, 40 percent) and professional, scientific, and technical services (69T75, 60 percent).  See the [Industry - Cash Flow](industry-ag-cash) sheet for how these changes become cash flows and jobs.

<!-- SCREENSHOT NEEDED: View "Industry - Cash Flow" in EPS.mdl 5.0.0, showing 'New Industrial Fuel Equipment Purchase Cost', 'New Industrial Fuel Equipment Installation Cost', 'Change in Industrial Fuel Equipment Purchase Spending', 'Change in Industrial Fuel Equipment Installation Spending', 'SoCaOMSbRIC Share of Industrial Fuel Equipment Purchase Spending by Recipient ISIC Code', 'SoCaOMSbRIC Share of Industrial Fuel Equipment Installation Spending by Recipient ISIC Code'. Suggested filename: industry-fuel-choice-EquipmentSpending.png -->

## How Policies Act Through the Choice

Every policy that changes a cost in the list above changes the shares of new equipment.  The table shows where each acts.  Policies can only change what is bought each year, so the effect on total fuel use grows as equipment turns over.

| Policy | Where it enters |
| --- | --- |
| Carbon tax or carbon price on industry | Carbon price part of the cost, for each future year the user has set a price.  Fuels with higher emissions per unit of energy rise in cost.  Free allocation of carbon permits is not in this term. |
| Fuel taxes and subsidies | Fuel tax or subsidy part of the cost, set as a percentage change to the pretax price. |
| Ending existing fuel subsidies, fuel price deregulation | Fuel price part of the cost. |
| Clean heat subsidies and cheaper financing for clean equipment | Capital cost, the cost of capital, and the clean heat subsidy part (see the financing page). |
| R&D capital cost reduction | Capital cost. |
| Efficiency standards | The energy intensity ratio, which lowers the cost per unit of service of equipment that the standard covers. |
| Fraction of eligible energy use shifted to electricity | Shares after the logit (below). |
| Fraction of eligible energy use shifted to alternate fuel | Shares after the logit (below). |
| Clean hydrogen requirements, hydrogen subsidies, hydrogen supply costs | The hydrogen price in the fuel price part of the cost. |
| Biomass demand from any sector | The biomass price (see the biomass supply curve below). |

<!-- TODO: staff to confirm: 'Percent Reduction in Industrial Electricity Price by Industry' reduces the industry's electricity cost in the cash flows and in the fuel cost per unit of energy that other modules use, but the equipment fuel choice reads future taxes and subsidies from 'Fuel Tax or Subsidy Rate by Fuel in Future Years', which does not include it; the web app text says the lever "lowers the cost of electrified equipment and processes" -->

### Mandates: Shifting New Equipment to Electricity or an Alternate Fuel

Two levers move shares after the logit has run, so they act whatever the costs say.  Both are set by industry and by process, as a fraction between 0 and 1, and the policy implementation schedule phases each in.

1. **Shift to electricity** ('Fraction of Eligible Industrial Energy Use Shifted to Electricity').  A fraction of the new equipment that would have used an eligible fuel uses electricity instead.  The input 'IFStE Industrial Fuels Subject to Electrification' marks the eligible fuels (1) and the others (0), and must leave electricity and hydrogen at 0.  In the U.S. data, coal, natural gas, petroleum diesel, crude oil, heavy or residual fuel oil, and LPG are eligible, and biomass and purchased heat are not.  Electric equipment needs less energy than fuel-burning equipment for the same service, so total energy use falls when the shift is made ('PIFURfE').
2. **Shift to an alternate fuel** ('Fraction of Eligible Industrial Energy Use Shifted to Alternate Fuel').  After the electricity shift, a fraction of the new equipment's share of each fuel moves to another fuel.  The matrix 'NIEAFSM New Industrial Equipment Alternative Fuel Shifting Matrix' says which fuel each fuel shifts to.  The rows of the matrix are the fuel shifted from and the columns are the fuel shifted to, according to the workbook.  In the U.S. input data, every fossil fuel and biomass shifts to hydrogen, electricity stays electricity, and purchased heat stays purchased heat, so the lever works as a shift to hydrogen combustion.  A region can edit the matrix to shift to other fuels, for example from coal to natural gas.  The lever is best used for the high temperature bands, where electrification is hard; see [Industrial Electrification and Hydrogen](industry-elec-and-hydrogen).

Both levers apply to new equipment only.  Equipment installed earlier keeps its fuel until it retires, and the early retirement policy can speed that up (see the [Efficiency Measures and Equipment](industry-efficiency-measures) page).  Neither lever changes fuel used as a feedstock.

<!-- TODO: P2 lever-sign (undiagnosed): in a P2 test run, setting the alternate fuel lever raised 2050 emissions by about 11 Mt; the cause is not diagnosed -->

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'IFStE Industrial Fuels Subject to Electrification', 'Fraction of Eligible Industrial Energy Use Shifted to Electricity This Year', 'Share of New Industrial Equipment by Fuel Type and Process in Electricity Equivalent after Electrification Policy', 'NIEAFSM New Industrial Equipment Alternative Fuel Shifting Matrix', 'Fraction of Eligible Industrial Energy Use Shifted to Alternate Fuel This Year', 'Share of New Industrial Equipment by Fuel Type and Process in Electricity Equivalent'. Suggested filename: industry-fuel-choice-Shifting.png -->

<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing the industry fuel shifting levers 'Fraction of Eligible Industrial Energy Use Shifted to Electricity', 'Fraction of Eligible Industrial Energy Use Shifted to Alternate Fuel', and 'Percent Reduction in Industrial Electricity Price by Industry'. Suggested filename: industry-fuel-choice-Levers.png -->

## Byproduct and Secondary Fuels

Some industries make part of their own fuel as a byproduct: refinery still gas and petroleum coke, pulping liquor and wood residues in the pulp and paper and wood industries, and waste gases at chemical plants.  Byproduct fuel costs the industry nothing to buy, but there is only as much as its production yields.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'SoFCTiBoSFbI Share of Fuel Consumption That is Byproduct or Secondary Fuels by Industry', 'Byproduct Fuel Available to Industry', 'Byproduct Fuel Used by Industry', 'Byproduct Unused Fraction', 'Byproduct Share of Marginal Fuel Use', 'Flared Byproduct Fuel', 'BBDiC Boolean Byproduct Disposal is Combustion', 'Purchased Industrial Fuel Use for Energy Purposes'. Suggested filename: industry-fuel-choice-Byproducts.png -->

### How Much Byproduct Fuel Is Available

The input 'SoFCTiBoSFbI Share of Fuel Consumption That is Byproduct or Secondary Fuels by Industry' (by industry and fuel) gives the share of each fuel an industry burns that comes from its own production.  We multiply the share by the industry's BAU fuel use for energy, scaled by the percent change in production due to policies, to find the byproduct available ('Byproduct Fuel Available to Industry').  Availability follows production, not the industry's choice of fuel: it does not grow if the industry chooses to burn more of that fuel.

The industry uses byproduct fuel up to the smaller of its total use of that fuel and the amount available ('Byproduct Fuel Used by Industry').  Only the rest is bought, and only the purchased fuel is charged the market price and fuel taxes ('Purchased Industrial Fuel Use for Energy Purposes', 'Amount Spent on Industry Fuels').  Byproduct fuel that is burned still pays the carbon tax.

In the U.S. input data, the shares for industries other than refining come from the 2022 Manufacturing Energy Consumption Survey (Tables 3.2 and 3.5), which reports byproducts such as pulping liquor and still gas.  For refining, the U.S. EPS applies a share of 1 to the 'crude oil' row, which holds the refineries' own still gas and petroleum coke according to AEO 2026 Table 24, so all of it counts as byproduct.

### What Happens to Unused Byproduct

If an industry uses less byproduct fuel than it produces, for example after its equipment switches to electricity, the rest has to go somewhere.  The input 'BBDiC Boolean Byproduct Disposal is Combustion' (by fuel) says whether unused byproduct is burned anyway (1) or not (0).  When it is burned, we count it as flared fuel ('Flared Byproduct Fuel'): its emissions are added to the industry's energy-related emissions and it pays the carbon tax.  In the U.S. data, unused coal, natural gas, diesel, crude oil (still gas and coke), heavy oil, and LPG are flared, and unused biomass, electricity, purchased heat, and hydrogen are not.  This is an assumption by Energy Innovation staff, based on common practice such as flaring of unused refinery and chemical plant gases.  Byproduct natural gas is counted as flared only if the industry does not sell it.  In the U.S. data all of it is sold, so none is flared (see Selling Surplus Gas below).

### Byproduct Fuel in the Fuel Choice

Free byproduct fuel affects the choice only while the industry is not using all of it.  We track the share of last year's byproduct that went unused ('Byproduct Unused Fraction') and compute the 'Byproduct Share of Marginal Fuel Use': the unused fraction divided by a transition width of 0.1 ('Byproduct Availability Transition Width'), with a maximum of 1.  A share of 1 means that burning one more unit of the fuel just uses up a unit that would otherwise have gone to waste, so the unit is free.  Unused byproduct that the industry sells is not free: burning it would give up the sale, so the share is multiplied by one minus the share of unused byproduct that is sold ('Share of Unused Byproduct Fuel Sold', which is zero for every fuel except natural gas).  We then multiply the fuel price and tax terms in the cost by one minus this share.  We also reduce the carbon price term, by one minus the share times 'BBDiC': if unused byproduct would be flared anyway, burning it adds no new emissions.  When the industry already uses all its byproduct, the share is zero and the fuel has its market cost.  Using last year's value ('Last Year Byproduct Unused Fraction') avoids a circular loop between this year's use and this year's choice.

### Selling Surplus Gas

Three kinds of gas can end up surplus, beyond what an industry burns itself:

* **Unused byproduct natural gas**: byproduct gas that the industry no longer burns, for example after its equipment switches to electricity ('Unused Byproduct Fuel', natural gas row).
* **Cracker off-gas**: when chemicals furnaces are electrified, the cracker off-gas they used to burn is freed.  The chemicals industry burns it in place of purchased natural gas, up to the natural gas it would otherwise use.  Anything beyond that is 'Surplus Off Gas by Industry'.  The model treats the off-gas as methane plus hydrogen: only the methane can be sold as pipeline gas ('Off Gas Methane Energy Share'), and the hydrogen is still flared.
* **Captured methane**: methane captured by the Methane Capture policy (for example at coal mines, oil and gas sites, landfills and wastewater plants) beyond the industry's own gas use ('Surplus Captured Methane by Industry').

The input 'SoSBGS Share of Surplus Byproduct Gas Sold' gives, by industry, the share of this surplus that is sold into the region's gas supply.  It is 1 for every industry in the U.S. input data.  Byproduct gas that is not sold is flared as described above.  Off-gas that is not sold is also flared, and its carbon dioxide stays in the chemicals industry's process emissions.  Captured methane that is not sold is destroyed.  The total sold ('Total Surplus Byproduct Gas Sold') is the sold methane of surplus off-gas, the sold share of captured methane and the sold byproduct gas.  With a share of zero, no surplus gas is sold.

Sold off-gas methane and sold byproduct gas earn the industry's pretax gas price (the industry's gas cost less taxes and subsidies), which is booked as a reduction in its fuel spending ('Revenue from Surplus Byproduct Gas Sold' in 'Amount Spent on Industry Fuels').  Captured methane earns nothing extra here, because the methane capture cost curves already count the value of the recovered gas.  In the chemicals industry, the carbon dioxide that sold off-gas carries is taken out of the plant's stack CO2 count ('Chemicals Stack CO2 Leaving with Sold Off Gas'); see [Industry - Chemicals](industry-chemicals).

The sold gas enters the fuel balance on the [Fuels](fuels) sheet as a fall in the demand that production, imports and exports must meet ('Change in Surplus Byproduct Gas Sold Mapped to All Fuels').  The BAU case has its own copy of the calculation for off-gas and byproduct gas, so only the change caused by policy reaches the balance.  Captured methane has no BAU copy, because the model nets captured methane against gas use only in the policy case.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'SoSBGS Share of Surplus Byproduct Gas Sold', 'Surplus Off Gas by Industry', 'Off Gas Methane Energy Share', 'Surplus Off Gas Methane Sold by Industry', 'Surplus Captured Methane by Industry', 'Byproduct Fuel Sold', 'Surplus Byproduct Gas Sold by Industry', 'Total Surplus Byproduct Gas Sold'. Suggested filename: industry-fuel-choice-SurplusGas.png -->

### Byproducts in the Fuel Balance

The change in byproduct fuel use from BAU is mapped onto the fuel list and removed from the change in total fuel use that the [Fuels](fuels) sheet uses to balance supply and demand ('Change in Secondary and Byproduct Fuel Consumption', 'Change in Secondary and Byproduct Fuel Consumption Mapped to All Fuels', 'Change in Total Fuel Use Less Secondary and Byproduct Fuels'), since byproduct fuel is made and burned on site.

<!-- TODO: P2 Part B/C: the policy-side fuel balancing omits the byproduct term, so in policy runs supply exceeds use for crude oil and biomass (measured on 360b19d6: 0.185 quad for crude oil in 2050, and up to 0.012 quad for biomass); prose changes if the balance is corrected.  The balance equations were not changed by the later commits, but the numbers have not been re-measured -->

## Biomass Supply Curve and Ethanol Feedstock

### Biomass Price Rises With National Demand

Biomass is a limited resource.  If policies raise the demand for biomass in some sectors, its price rises for all of them.  The model adds this effect to the business-as-usual biomass price.

We first find the national market demand for biomass ('National Market Biomass Demand'): biomass used by every sector except residential buildings and transportation ('Sectors Buying Biomass on the National Market'), less biomass feedstock bought outside the national market (the corn for ethanol, described next), and less byproduct biomass that industries burn from their own production.  The change from BAU is 'Change in National Market Biomass Demand'.  We round the change to an energy quantization size so that numerical noise between the BAU and policy runs does not move the price when there are no policies.

We then read a price increase from a supply curve at that change in demand ('Biomass Supply Curve Price Increase').  The model has two curves: a near-term curve and a mature-market curve, which includes energy crops that take time to establish.  The two are blended linearly from the near-term curve in the start year to the mature-market curve in the year given by the input 'BSC Year Biomass Supply Reaches Mature Market'.  The price increase is added to the biomass price of every sector that buys on the national market.  Prices at the BAU level of demand are unchanged.  Last year's change in demand drives the price ('Last Year Change in National Market Biomass Demand'), to avoid a loop between the price and this year's fuel choice.  For the fuel choice, buyers look ahead: we extend the recent growth in the change in demand (the change last year minus the change two years ago, 'Two Years Ago Change in National Market Biomass Demand') for each future year ('Projected Change in National Market Biomass Demand in Future Years') and add the price increase it implies ('Expected Further Biomass Supply Curve Price Increase in Future Years').  Beyond the last point of the curve, the last price increase is held.

In the U.S. input data, the curves come from the U.S. Department of Energy's 2023 Billion-Ton Report (agricultural residues, energy crops, and forest resources, using the medium mature-market scenario), converted to price increases above a base price of $30 per dry ton, with energy conversion factors from Argonne National Laboratory's GREET model.  The mature-market year is 2040.  Municipal solid waste, landfill gas, and other wastes are separate fuels and are not part of this curve.

<!-- SCREENSHOT NEEDED: View "Fuels" in EPS.mdl 5.0.0, showing 'National Market Biomass Demand', 'Change in National Market Biomass Demand', 'BSC Biomass Supply Curve Near Term', 'BSC Biomass Supply Curve Mature Market', 'Biomass Supply Mature Market Weight This Year', 'Biomass Supply Curve Price Increase', 'Expected Further Biomass Supply Curve Price Increase in Future Years'. Suggested filename: industry-fuel-choice-BiomassSupplyCurve.png -->

### Corn for Ethanol

In the AEO data used for the U.S. EPS, corn ethanol plants are part of the refining industry, so the EPS counts them there.  The corn the plants use is entered as a biomass feedstock of refining ('Industrial Fuel Use for Non Energy Purposes' for refined petroleum and coke 19, biomass), not as fuel for energy.  BAU corn use equals ethanol production times the input 'BIFU Corn Feedstock per Unit Ethanol Produced'.  In the policy case, it moves with last year's percent change in domestic ethanol production ('Last Year Percent Change in Domestic Fuel Production by Fuel'), so it is tied to ethanol output rather than to refinery output.  Corn feedstock sits outside the national biomass market: it neither adds to biomass demand nor pays the supply curve price increase ('Industrial Feedstock Outside the National Biomass Market').

Refining energy use also follows ethanol: the production index for refining ('Percent Change in Domestic Fuel Industry Production') is an average of the percent change in petroleum product output and the percent change in ethanol output, weighted by the share of refining fuel use that is at ethanol plants ('SoRFUaEP Share of Refining Fuel Use at Ethanol Plants').  See [Industry and Agriculture - Main](industry-ag-main).

## From the Choice to Industrial Fuel Use

The shares from the choice, after any shifting mandates ('Share of New Industrial Equipment by Fuel Type and Process in Electricity Equivalent'), are stored by purchase year ('Last Year Industrial Equipment Fuel Type Shares in Electricity Equivalent by Vintage').  Each year, the energy use of equipment by fuel and process is the sum of three parts ('Industrial Equipment Energy Use by Fuel Type and Process before Waste Heat Recovery'):

* the output of equipment installed during the model run, times the fuel shares and energy intensity set in its year of purchase
* the output of new equipment, times this year's shares and the energy intensity of new equipment
* the output of preexisting equipment, times its start-year fuel shares (adjusted for any early retirement policy) and the start-year energy intensity

Each is converted from electricity equivalent to the fuel's own energy as explained above.  Waste heat recovery and process efficiency measures then reduce the energy use (see [Efficiency Measures and Equipment](industry-efficiency-measures)).  Summing over processes, and adding the change due to industrial combined heat and power (see [Industrial Combined Heat and Power](industry-chp)), gives industrial fuel use for energy by fuel before carbon capture and methane capture ('Industrial Fuel Use for Energy before CCS and Methane Capture'; natural gas is net of the freed cracker off-gas that the chemicals industry burns instead), and adding the fuel used by carbon capture equipment, and subtracting methane captured, gives 'Industrial Fuel Use for Energy Purposes'.  Fuel used for non-energy purposes (feedstocks) is tracked separately ('Industrial Fuel Use for Non Energy Purposes'); the feedstock levers, the cement and steel modules, and the corn feedstock described above determine it.  The sum of the two is 'Industrial Fuel Use', which feeds electricity demand and the demand for hydrogen on the [Hydrogen Supply](hydrogen-supply) sheet.  Fuel spending and emissions are calculated from the energy and feedstock parts separately.  The [Industry and Agriculture - Main](industry-ag-main) sheet describes these steps.

## Input Data

| Variable | Folder in `InputData/indst` (or `fuels`) | What it holds |
| --- | --- | --- |
| 'IES Industrial Equipment Shareweights' | `IES` | Shareweights by industry, fuel, and process; solved from start-year fuel mix and costs.  Source: calibration workbook; targets from EIA AEO 2026 fuel use data, EIA Manufacturing Energy Consumption Survey (2010, 2014, 2018, 2022), and EPA Greenhouse Gas Reporting Program facility data. |
| 'IELC Industrial Equipment Logit Coefficient for Fuel Choice' and '... for Process Choice' | `IELC` | The two exponents (-3 and -6 in the U.S. data).  Sources: GCAM v9.1 input data (JGCRI); Stern (2012); Steinbuks (2012); Hyland and Haller (2015); Papageorgiou, Saam, and Schulte (2017); Jo and Karydas (2024); Murray-Leclair (2026); Rivers (2003). |
| 'FIEF Feasible Industrial Equipment Fuels' and 'MSfFIEF' | `FIEF` | Mask of fuels that may receive the floor, and the floor value (0.001).  Source: Energy Innovation analysis of observed fuel and process pairs; U.S. DOE Industrial Decarbonization Roadmap and IEA district heating pages for judgment cells (flagged for verification in the workbook). |
| 'HRPfIEP Hurdle Rate Premium for Industrial Equipment Purchases' | `HRPfIEP` | Premium added to the cost of capital (0.1475 in the U.S. data).  Sources: EIA NEMS Commercial Demand Module (KPREM) and Industrial Demand Module inputs; Anderson and Newell (2004); Qiu and Wang (2015); Warfel (1998); JRC-EU-TIMES discount rates (flagged unverified in the workbook). |
| 'IECCpUAEU Industrial Equipment Capital Cost per Unit Annual Energy Use' and companion files (electric heat by industry, installation share, mobile equipment) | `IECCpUAEU` | Installed capital cost by fuel and process.  Sources: IEA Heat Pumping Technologies TCP Project 68; Danish Energy Agency Technology Data for Industrial Process Heat (v0006, 2026); IRENA REmap; Agora Energiewende; Turton et al.; EPRI; U.S. DOE; others listed in the workbook. |
| 'NIEAFSM New Industrial Equipment Alternative Fuel Shifting Matrix' | `NIEAFSM` | Which fuel each fuel shifts to under the alternate fuel lever.  No data source; it is a policy design input. |
| 'IFStE Industrial Fuels Subject to Electrification' | `IFStE` | Fuels eligible for the shift to electricity.  No data source; policy design input. |
| 'BIFU BAU Industrial Fuel Use for Energy' | `BIFU` | BAU fuel use by industry and fuel.  Source: EIA AEO 2026 (Alternative Electricity and Transportation case), with coal by industry re-based to EPA GHGRP subpart C data and scaled to the EPA GHG inventory total.  AEO's "Miscellaneous Finished Goods" group (beverages and tobacco, textiles, printing, asphalt and lubricants, and furniture and other manufacturing) is split among the EPS industries fuel by fuel, using each member industry's fuel use in EIA MECS 2018 Table 3.2. |
| 'SoFCTiBoSFbI Share of Fuel Consumption That is Byproduct or Secondary Fuels by Industry' | `SoFCTiBoSFbI` | Byproduct share by industry and fuel.  Sources: EIA AEO 2026 Table 24 (refining); EIA Manufacturing Energy Consumption Survey 2022, Tables 3.2 and 3.5. |
| 'BBDiC Boolean Byproduct Disposal is Combustion' | `BBDiC` | Whether unused byproduct is burned.  Assumption by Energy Innovation staff. |
| 'SoNGPaPSPbIC Share of Natural Gas Priced at Power Sector Price by Industry Category' | `SoNGPaPSPbIC` | Share of gas priced at the power-sector price.  Sources: EIA Natural Gas Annual and Monthly; EIA NEMS AEO2026 documentation. |
| 'SoRFUaEP Share of Refining Fuel Use at Ethanol Plants' | `SoRFUaEP` | Share of refining energy at ethanol plants.  Source: EIA AEO 2026 Table 24. |
| 'BIFU Corn Feedstock per Unit Ethanol Produced' | `BIFU` | BTU of corn per BTU of ethanol.  Source: EIA AEO 2025 Tables 11 and 24, per the workbook. |
| 'BSC' biomass supply curve (near-term, mature market, mature year) | `fuels/BSC` | Price increase by additional national biomass demand.  Sources: U.S. DOE 2023 Billion-Ton Report; Argonne GREET1; BLS CPI-U. |
| 'SoCaOMSbRIC Share of Industrial Fuel Equipment Purchase Spending by Recipient ISIC Code' and '... Installation Spending ...' | `SoCaOMSbRIC` | Industries that receive equipment purchase and installation spending. |
| 'SoSBGS Share of Surplus Byproduct Gas Sold' | `SoSBGS` | Share of surplus byproduct gas that each industry sells.  1 for every industry in the U.S. data, because industrial sites generally have access to the gas network.  The workbook cites project data from the EPA Landfill Methane Outreach Program and Coalbed Methane Outreach Program, which show gas sales into pipelines. |

Each input workbook has an About tab with the full source list.  Staff should check each source against the primary document before citing it.

<!-- TODO: verify the source of 'BIFU Corn Feedstock per Unit Ethanol Produced': the BIFU About tab says the ratio comes from AEO 2026 Table 24 and Table 11, but the note on the BIFU-corn-per-ethanol tab and CSV says AEO 2025 -->

---
*This page was last updated in version 5.0.0.*
