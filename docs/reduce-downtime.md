---
title: Reduce Plant Downtime
---

Plant downtime refers to the amount of time a power plant is unavailable to produce power, whether because it is offline for maintenance or, as in the case of renewable power plants, the energy source for power plants is unavailable (for example, when the sun goes down solar pv power plants cannot provide power).

For renewable power plants, the main way to improve downtime is by siting power plants in areas with better resource quality. One method is to increase the ease with which power plants can be built in regions with higher resource potentials, for example through the use of [designated energy zones](http://blmsolar.anl.gov/sez/) with expedited permitting processes. Another option is to [co-optimize transmission planning](https://www.hhh.umn.edu/sites/hhh.umn.edu/files/capx2020_final_report.pdf) with renewable energy development, which reduces losses from transporting power from the power plant to the transmission line.

For thermal power plants, improving plant downtime is best achieved through [minimizing forced outages](http://www3.emersonprocess.com/CSI/MHM/Power/assets/MHM_COL_BR_DeliverOnGridDemands_2015_web.pdf) by improving maintenance at power plants. For example, plant operators can install technologies that can sense problems before they arise, allowing operators to undertake preventative maintenance and avoid costly and lengthy repairs down the road.

## How the EPS Models It

The lever `Percentage Reduction in Plant Downtime` is set by power plant type and phased in by the implementation schedule. It changes the expected capacity factor of new plants of the selected type: in each hour, the model closes the gap between the plant's expected capacity factor and 100% by the chosen percentage. A setting of 50% on a plant with an expected capacity factor of 60% in an hour gives 80% in that hour. The lever's range in the model is 0% to 60%.

The lever acts only on the model's expectations for plants built this year ('Expected Capacity Factors by Hour for Plants Built This Year' and its twin without the hypothetical calculations). The reduction applies to the expected capacity factor that comes from the three-year average of the hypothetical capacity factors, and in the start year to the start-year capacity factors with the technology improvement (see [Capacity Factors](electricity-sector-main#capacity-factors)). These expectations feed the decisions to build and retrofit plants, the expected output of new plants under clean electricity and renewable portfolio standards, the expected output on which new-plant production subsidies are paid, and the sizing of off-grid capacity built for green hydrogen and thermal batteries.

The lever does not change the hourly availability used to dispatch plants. The fleet's dispatch capacity factors ('Hourly Bid Electricity Capacity Factors by Plant Type') come from the start-year capacity factors and the technology improvement input only, for new and existing plants alike. A plant type with less downtime therefore gets built more, but each plant built does not produce more in dispatch.

<!-- TODO: P3 G49 (confirmed by a second opus check; identical in 4.0.7; not in P2): the downtime lever changes new-plant expectations (build economics, subsidy payments, off-grid sizing) but not the dispatch availability of the plants built, so expected and dispatched output diverge. Staff decision: whether 'Weighted Average Expected Capacity Factors by Hour Without Hypothetical Adjustments' should carry the lever by vintage. Prose changes if it does. -->

---
*This page was last updated in version 5.0.0.*
