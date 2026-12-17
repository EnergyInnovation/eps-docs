---
title: Cogeneration and Waste Heat Recovery
---
Cogeneration and waste heat recovery policies aim to increase the share of on-site generation at industrial facilities that comes from combined heat and power (CHP) plants.  CHP plants are much more efficient than conventional power plants because they capture and use the excess heat that is produced to generate steam.  In many cases, this process heat can be recovered on-site and used in other manufacturing processes, replacing the need for purchased heat.

Policies promoting CHP generally fall into three categories: financial incentives, guaranteed grid access and interconnection standards, or technical assistance.  *Financial incentives* are relatively straightforward and might include tax credits or production incentives for CHP facilities.

*Guaranteed grid access* requires utilities to purchase power from CHP plants and helps create investment certainty for businesses.  In the U.S., the Public Utilities Regulatory Policy Act of 1978 established CHP plants as "qualified facilities" and required utilities to purchase power from these facilities.  This resulted in significant growth in the number of CHP plants.  *Interconnection standards*, which are pre-approved criteria that generators must meet to connect to the grid, can help expedite grid access and minimize costs.

*Technical assistance* can help educate businesses that could benefit from building CHP plants by demonstrating the financial and environmental benefits of opting for these more efficient facilities.

<!-- TODO: confirm with staff: page retitle/split? The levers on this page are for waste heat recovery measures, and the levers for converting boilers to combined heat and power are on [Industrial Combined Heat and Power Policies](industrial-chp-policies).  The title still names cogeneration, so the page may need a new title (for example, "Waste Heat Recovery") or a merge with the CHP page -->

## How the EPS Models Cogeneration and Waste Heat Recovery

The EPS models industrial CHP and waste heat recovery separately.  Industrial CHP is modeled as the conversion of steam boilers to CHP, with its own levers (a conversion standard, a capital subsidy, a production subsidy and standby charge reform); see [Industrial Combined Heat and Power Policies](industrial-chp-policies) and [Industrial Combined Heat and Power](industry-chp).  The levers on this page are for waste heat recovery.

The EPS models waste heat recovery as a set of measures for each industry, such as heat recovery from furnace exhaust, kiln coolers, boilers and process cooling streams.  Each measure saves a share of the industry's heating energy, with a capital cost, an operating cost and an equipment lifetime that come from input data.  The measures reduce fuel and electricity use in the five industrial heat temperature bands.

Firms adopt a measure when its payback is short enough.  Policies that raise the value of the energy saved (such as a carbon tax) or lower the cost of the measure (such as a subsidy) shorten the payback and bring more measures forward.  The EPS offers three levers, each set by industry:

* **Waste Heat Recovery Standard** ('Min Fraction of Waste Heat Measure Potential Deployed'): requires each industry to deploy at least the chosen share of its potential waste heat recovery, whether or not each measure pays back.  Measures that are cost-effective are deployed anyway, so the standard acts as a floor on top of them.  A setting of 1 requires the full technical potential.
* **Waste Heat Recovery Capital Subsidy** ('Perc Subsidy for Waste Heat Measure Capital Cost'): the government pays the chosen share of the measures' capital cost, which shortens their payback.
* **Waste Heat Recovery Performance Subsidy** ('Waste Heat Measure Performance Subsidy'): the government pays a set amount for each unit of energy saved, which adds to the value of the savings and shortens the payback.

The performance subsidy is entered per medium primary energy unit, which is a million BTU in the U.S. EPS, and the model converts it to a rate per BTU where it uses it.

The amount of waste heat available falls if an industry replaces its fuel-fired heating with electric heating, because there is less exhaust heat to recover.  The EPS reduces the waste heat potential accordingly.

Waste heat recovery that is built into a burner (for example, recuperative or regenerative burners) is part of the efficiency of the equipment itself and is not counted as a measure.  CHP is not a waste heat recovery measure.  A few measures in the U.S. input data do turn recovered heat into power, such as organic Rankine cycle heat recovery at cement kilns and top gas recovery turbines at blast furnaces; the model counts their output as electricity savings in the heat bands.

For the full description, including how paybacks are calculated, how fast measures are deployed, and the cost and cash flow accounting, see [Industry - Efficiency Measures and Equipment](industry-efficiency-measures#waste-heat-recovery-and-process-efficiency-measures).

---
*This page was last updated in version 5.0.0.*
