---
title: Distributed Solar Subsidy
---

A distributed solar subsidy is an incentive for residents, commercial businesses, or industrial businesses to install and operate solar panels on-site. Subsidies are best tied to the amount of capacity installed and should have a sunset provision with decreasing subsidy amounts over time. California previously had a distributed solar subsidy program, the [California Solar Initiative](http://www.gosolarcalifornia.ca.gov/csi/rebates.php), which provided home and business owners with a rebate for installing and operating distributed solar based on the total amount installed in a utility service territory and the performance of the equipment.

## How the EPS Models It

The lever `Additional Perc Subsidy for Distributed Solar PV Capacity` (a share of the cost of a solar PV system, set by building type) is added on top of any subsidy in the BAU case. The model turns the extra subsidy into extra solar capacity by scaling the BAU yearly increase in distributed solar capacity: the added capacity is the BAU increase, times the share of cost not subsidized in the BAU, times the lever, times an input elasticity of deployment with respect to the subsidy percentage ('EoDSDwSP Elasticity of Distributed Solar Deployment wrt Subsidy Perc'). The government pays the BAU share plus the lever (at most 100%) of the cost of all distributed solar added in the year ('Subsidy Paid on Distributed Solar Capacity'). The capacity added by the subsidy is not limited by the maximum distributed solar capacity in input data ('MDSC Maximum Distributed Solar Capacity'); that maximum limits BAU capacity and the capacity requirement and carve-out calculations.

<!-- TODO: P3 G20 (confirmed, V6): the deployment response treats the lever as a share of the cost left unsubsidized in the BAU ('Distributed Solar Capacity Caused by Subsidy and Policy Mandated Change in Capacity This Year' multiplies it by 1 - 'BPSfDSPC BAU Perc Subsidy for Distributed Solar PV Capacity'), but the payment adds it to the BAU share as a share of total cost ('Subsidy Paid on Distributed Solar Capacity'). The two readings differ whenever the BAU share is above zero (U.S. data: 30% for homes in 2023-2025, 0 from 2026, so the difference is mostly inert in the U.S. after 2025). Prose changes if Dan picks one reading. -->

The [Buildings sector page](buildings-sector-main#distributed-solar-subsidy) describes how the subsidy combines with the other distributed solar levers (the subsidy does not add to a capacity requirement or carve-out; the model uses the larger of the two).

The electricity sector counts the electricity from distributed solar capacity hour by hour, using hourly solar capacity factors for each timeslice. In each hour, the output counted for a building type (residential, commercial, or data centers) is limited to that building type's own electricity demand in that hour, because distributed solar only offsets that building type's own load. See [Hourly Demand after Distributed Generation](electricity-sector-main#hourly-demand-after-distributed-generation).

---
*This page was last updated in version 5.0.0.*
