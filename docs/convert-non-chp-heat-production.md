---
title: Convert Non-CHP Heat Production
---
Combined Heat and Power (CHP) plants produce electricity and utilize the waste heat instead of discarding it, thereby making them more efficient than traditional power plants. Many cities use CHP or just heat plants to produce steam that is used to heat nearby buildings.

Policies promoting the use of CHP plants for heating buildings aim to increase the share of heating plants that are CHP plants. Policies promoting CHP generally fall into three categories: financial incentives, guaranteed grid access, or techinical assistance. *Financial incentives* are relatively straightforward and might include tax credits or production incentives for CHP facilities.

*Guaranteed grid access* requires utilities to purchase power from CHP plants and helps create investment certainty for businesses. In the U.S., the Public Utilities Regulatory Policy Act of 1978 established CHP plants as "qualified facilities" and required utilities to purchase power from these facilities. The result was signifncant growth in the number of CHP plants. *Interconnection standards*, which are pre-approved criteria that generators must meet to connect to the grid, can help expedite this process and minimize costs.

Third, *technical assistance* can help businesses that could benefit from building CHP plants by demonstrating the financial and environmental benefits of opting for these more efficient facilities.

A final option is to mandate that all new heat plants be CHP plants.

## How the EPS Models It

The EPS has one lever for district heat CHP, 'Fraction of Non CHP Heat Production Converted to CHP' (a share between 0 and 1, phased in by the policy implementation schedule).  It is the share of the district heat that dedicated, non-CHP plants provide in the BAU case that CHP plants provide instead.  The model moves that heat out of the district heating calculation, because CHP plants are counted in the Electricity Supply sector, and it charges heat suppliers ('other energy suppliers' in the cash flows) the cost of the CHP equipment for the heat newly shifted each year.  It does not add fuel use at power plants for that heat.  Separately, a region can mark the power plant types that supply its BAU district heat CHP, and their heat output then falls if they generate less than in BAU.  No plant type is marked in the U.S. data.  See [District Heating](district-heating#chp) for the full description.

This lever is for district heat.  Industrial CHP at manufacturing plants is a separate structure with its own levers; see [Industrial Combined Heat and Power Policies](industrial-chp-policies).


---
*This page was last updated in version 5.0.0.*
