---
title: Distributed Solar Carve-Out
---

A carve-out is a requirement that a specific amount of electricity generation come from a particular technology. Generally, carve-outs are found in [Clean Electricity Standard](renewable-portfolio-standard) (CES) to mandate that a minimum proportion of the CES/RPS requirement is met by a particular technology. A [distributed solar carve-out](http://spotforcleanenergy.org/wp-content/uploads/2016/03/4c03691956c365e18d25da6bc16af7c2.pdf) requires a specific share of electricity generation is met by distributed solar photovoltaics. [Colorado](http://programs.dsireusa.org/system/program/detail/133), for example, has a distributed solar carve-out within its Renewable Portfolio Standard which required 3% of retail sales to come from distributed generation by 2020.

## How the EPS Models It

The lever `Min Fraction of Total Elec Demand to be Met by Distributed Solar PV` sets the minimum share of electricity demand that distributed solar must supply. The model multiplies last year's total electricity demand by that share to get the required output, converts the output to capacity using rooftop solar capacity factors for each electricity timeslice, and builds any capacity that BAU deployment and other distributed solar levers do not already provide. New capacity is assigned to the building types other than data centers in proportion to the remaining potential for distributed solar in each, and the required capacity is capped at the total maximum capacity in input data. The carve-out does not apply in a building type where `Boolean Use Non BAU Distributed Solar Capacity` is turned on (that lever reads a non-BAU distributed capacity projection instead). The [Buildings sector page](buildings-sector-main#solar-carve-out) gives the full calculation.

The carve-out is measured against annual demand, but the electricity sector counts distributed solar output hour by hour and limits it, for each building type, to that building type's own demand in the same hour. Output cannot exceed the on-site demand in any hour, so a very high carve-out can build capacity whose midday output is partly not counted. See [Hourly Demand after Distributed Generation](electricity-sector-main#hourly-demand-after-distributed-generation).

---
*This page was last updated in version 5.0.0.*
