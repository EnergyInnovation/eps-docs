---
title: Chemicals Abatement Options
---
Much of the greenhouse gas pollution from the chemicals industry does not come from burning fuel for heat. It comes from the chemistry itself and from the fossil carbon built into the products. Chemical plants vent CO<sub>2</sub> from the syngas (a mixture of hydrogen and carbon monoxide) they make from fossil feedstocks, burn the off-gas of their steam crackers, and sell products whose carbon is released later when the products are used and disposed of. Because these sources are classed as process emissions, general policies to electrify or switch the fuels of industrial equipment do not reach them.

Four options can reduce these emissions, and each acts on a different source:

* **Hydrogen injection.** Clean hydrogen is added to the syngas, so the plant vents less CO<sub>2</sub> and buys less fossil feedstock. Hydrogen injection into coal syngas is reported to be operating commercially: a press report describes an Inner Mongolia coal-to-olefins plant using green hydrogen since late 2025.
* **Electrified heat.** Steam cracker furnaces are heated with electricity instead of burning the cracker's own off-gas. As of 2024, the largest published demonstration was a pair of electrically heated furnaces at Ludwigshafen, Germany, of about 6 MW combined, from BASF, SABIC and Linde. Because the freed off-gas needs another use, the climate benefit depends on what happens to it.
* **Bio feedstock.** Part of the fossil feedstock is replaced with a biomass-based route, such as ethylene made from ethanol. Braskem has produced ethylene from sugarcane ethanol at commercial scale in Brazil since 2010.
* **Recycled feedstock.** Oil from the pyrolysis of plastic waste replaces part of the fossil feedstock. The climate benefit depends on how a region's greenhouse gas inventory treats the recycled oil and on what would otherwise happen to the plastic waste.

These options can cost more than the fossil route they replace, by an amount that depends on the feedstock a region uses. In the U.S. EPS input data, bio feedstock is the clearest case, because cheap U.S. ethane keeps the fossil feedstock inexpensive. An option that costs more is adopted at scale only if policy closes the gap or requires the change. Policymakers can support these options in several ways: by requiring a share of recycled content or a share of low-carbon production, by paying for each ton of CO<sub>2</sub> avoided, by pricing carbon, or by creating guaranteed demand for low-carbon chemicals. The general designs are covered on their own pages: [Low-Carbon Production Tax Credit](low-carbon-production-tax-credit) (paying for each ton avoided), [Clean Materials Contracts for Difference](clean-materials-contracts-for-difference), [Clean Materials Purchase Commitments](clean-materials-purchase-commitments), and [CO2 Intensity Standards for Materials](co2-intensity-standards-for-materials).

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-process-emissions-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models This Policy

The EPS tracks chemicals as a single industry category, so it does not model individual products. It splits the industry's BAU process CO<sub>2</sub> into three pools (syngas vent, other stack, and diffuse feedstock oxidation) and lets hydrogen injection and electrified heat each convert a share of the pool they can reach. Bio feedstock and recycled feedstock instead replace a share of the fossil feedstock outside the syngas routes, and the model cuts the pools that the region's inventory credits for that replacement. The mechanics are explained on the [Industry - Chemicals](industry-chemicals) page. These levers apply to the chemicals industry in any region. The input data that sizes each pool and prices each option is region-specific.

The levers that set the share of each option directly are:

* **Fraction of Chemicals Syngas Vent CO2 Avoided by Hydrogen Injection**: the share of the syngas vent pool converted to hydrogen injection.
* **Fraction of Chemicals Stack Process CO2 Abated by Electrified Heat**: the share of the other stack pool converted to electrified furnace heat.
* **Bio Content Share of Chemicals Fossil Feedstock**: the share of the chemicals industry's fossil feedstock, outside the syngas routes, that must come from biomass. The bio and recycled shares together are capped at the whole feedstock.
* **Recycled Content Share of Chemicals Fossil Feedstock**: the share of the chemicals industry's fossil feedstock, outside the syngas routes, that must come from recycled plastic. The EPS caps it at the share of feedstock that the available plastic waste can supply (an input).

Each lever sets a minimum, so the converted share can be higher if costs also lead plants to convert. Plants can also convert on cost with these four levers at zero, when another policy, such as a carbon price or an abatement payment, makes converting cheaper relative to not converting than it is in the BAU case. The share of plants that choose to convert follows a logit function of the cost ratio, and the pace of conversion is limited by an adoption period and a first year of availability for each option. The effects of the options are measured against the BAU projection of process emissions. The control setting 'BBPEICA Boolean BAU Process Emissions Include Chemicals Abatement' tells the model whether that projection already includes the conversions caused by BAU prices.

Each option has its own energy effects, which flow into the rest of the model:

* Hydrogen injection adds hydrogen demand and lowers fossil feedstock use, and it requires the injected hydrogen to be clean.
* Electrified heat adds electricity demand. The freed off-gas can displace purchased natural gas, and the methane in off-gas beyond the industry's own gas use can be sold into the national gas supply.
* Bio feedstock adds biomass demand and lowers fossil feedstock. How much reported CO<sub>2</sub> falls depends on where the region's inventory counts the carbon in feedstock, which each region sets with three credit inputs (see [Industry - Chemicals](industry-chemicals#setting-the-credit-settings-for-another-region)).
* Recycled feedstock lowers fossil feedstock and adds oil purchases from the water and waste industry, along with that industry's pyrolysis CO<sub>2</sub>.

The EPS also lets the user pay for conversion, require it through a purchase commitment, or set an intensity standard for the chemicals industry. These levers use the same chemicals module to find the response of each option. They are described on the [Industry - Chemicals](industry-chemicals) page:

* **Chemicals Abatement Payment per Ton CO2** pays a set amount per ton avoided, by option. With **Chemicals Abatement Payment Is Contract for Difference** on, the payment becomes the strike price of a fixed-term carbon contract for difference. Each year's newly converting plants sign at that year's strike if it is above the carbon price they face, keep it for the term set by **Chemicals CCfD Contract Length**, and are paid the strike less the carbon price they would otherwise pay. An input says whether the contracts are two-sided, so that plants pay back the excess when the carbon price passes the strike.
* **Share of Chemicals Process CO2 Covered by Purchase Commitments** and **Share of Chemicals Commitment Premium Paid by Government** set a purchase commitment and who pays its premium.
* **Chemicals CO2e Intensity Standard** and **Chemicals Intensity Standard Price Ceiling** set an intensity standard and the highest compliance price it can reach.

The EPS does not model sales of individual chemical products, so commitments are set in tons of process CO<sub>2</sub> avoided rather than tons of product.

---
*This page was last updated in version 5.0.0.*
