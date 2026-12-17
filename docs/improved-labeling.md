---
title: Improved Labeling
---
Building and appliance labeling programs encourage manufacturers and designers to exceed performance standards by making energy information more transparent to tenants and consumers, who are more likely to invest in buildings and appliances that are energy efficient.  As more buildings and appliances demonstrate the feasibility of meeting energy performance criteria, policymakers can update requirements and establish a new baseline for future energy standards, ensuring continuous improvement.

Appliance labeling works best as a complement to [appliance standards](building-energy-efficiency-standards).  Standards set the minimum efficiency level, and then labels can help encourage innovation from manufacturers and sales of more efficient products for energy-conscious consumers.  [Rebates](rebate-for-efficient-products) can be used in combination with standards and labels to stimulate a market for even more efficient products.

*Endorsement labels* denote that a building or appliance meets a certain energy performance level.  Endorsement labels are often used for small appliances, such as electronics, lighting, and office equipment, which are often difficult to include in comparative labeling programs due to their shorter lifetimes and design cycles, as well as the relatively narrow ranges of energy consumption across models.

*Comparative labels* show the energy performance of a building or appliance relative to others on the market.  *Categorical* comparative labels use a discrete ranking system to classify buildings or appliances based on their energy performance.  These labels are typically used for buildings or major appliances that are energy-consumptive, relatively expensive, and have long lifetimes and design cycles.  *Continuous* comparative labels display the performance of a building or appliance along a spectrum of comparative performance.  Comparative labels are often considered more effective and easier for consumers to understand than continuous labels.

Endorsement labels are cheaper due to their simplicity (e.g. either an appliance qualifies or it does not).  This provides manufacturers greater flexibility during their production processes, but allows appliances to remain qualified even as markets gradually shift toward higher levels of efficiency.  Comparative labels are more effective at motivating manufacturers to increase appliance efficiency, since they must compare their model’s performance directly to that of their competitors.

## How the EPS Models It

Improved labeling is an on-or-off policy. When it is on, newly sold components of the three non-data-center building types (urban residential, rural residential, and commercial) are more efficient by a percentage set for each building component and building type in the input 'PPEIdtIL Potential Percentage Eff Improvement due to Improved Labeling'. For data centers the improvement is zero. The improvement applies to components of all quality levels. In the U.S. input data, it is 2% for heating, cooling and ventilation, and appliances, and zero for the other components, taken from an ACEEE report on overcoming market barriers to energy efficiency (2013, http://www.aceee.org/sites/default/files/publications/researchreports/e136.pdf). The report studied appliance labeling, and the same percentage is used for heating, cooling and ventilation equipment and for commercial buildings. See [Buildings Sector (main)](buildings-sector-main#device-labeling).

The policy has no program cost of its own in the model. Its efficiency gain raises spending on new building components through the elasticity of component price with respect to energy use, in the same way as an efficiency standard (see [Buildings Sector (cash flow)](buildings-sector-cash)).

<!-- TODO: verify: no separate program cost found for this Boolean; the source citation is from the About tab of bldgs/PPEIdtIL (read from file) and the report was not opened -->

---
*This page was last updated in version 5.0.0.*

