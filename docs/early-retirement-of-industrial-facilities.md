---
title: Early Retirement of Industrial Facilities
---
Early retirement policies aim at reducing unneeded capacity and modernizing the existing fleet of industrial plants.  If overcapacity is an issue, the least efficient, most polluting plants should be shut down.  Early retirement policies should have a clearly defined metric for plant selection ahead of time, rather than selecting plants on an ad hoc basis. Efficiency standards, such as BTU/unit output or pollution standards, such as CO<sub>2</sub> per unit output can be used to set closure criteria.  Closure criteria should be selected for each individual industrial sector (e.g., separately for cement and for steel manufacturing) to account for differences across industries.

## How the EPS Models Early Retirement

The EPS models early retirement of industrial *equipment*, by industry and by industrial process (for example, process heat between 200 and 500 degrees C, or machine drive).  It does not model the closure of whole plants, and it does not reduce output.  The lever is 'Minimum Share of Start Year Industrial Equipment Retired': a share between zero and one of the equipment that was in place when the model run began.

Equipment retires on its own as it ages, following a retirement curve for each process.  The lever sets a minimum: by the end of the policy implementation schedule, at least the chosen share of the start-year equipment must have retired.  The policy has no effect where natural retirement has already retired more than the chosen share.  The share retired to date never falls, and the policy implementation schedule phases the minimum in over time.

Only equipment that runs on qualifying fuels is subject to the minimum.  Each region chooses which fuels qualify.  In the U.S. input data, equipment that burns any fuel except electricity, purchased heat or hydrogen qualifies.  Equipment that runs on other fuels retires on its normal curve, so the fuel mix of the remaining old equipment shifts toward the non-qualifying fuels.

Retired capacity is replaced with new equipment that makes the same output, bought with the current fuel mix and the current energy efficiency.  Early retirement therefore pulls forward the purchase of new, usually more efficient and often electric, equipment.  The replacement equipment's capital cost enters the industry's cash flows.  The EPS does not include a separate payment for the remaining life of the retired equipment.

For the full description, see [Industry - Efficiency Measures and Equipment](industry-efficiency-measures#early-retirement-of-preexisting-equipment).

<!-- TODO: staff to confirm: the U.S. web-app guidance text for this lever cites about 12% of preexisting heating equipment retired by 2025 and about 71% by 2050; the input curve shows about 2.5% retired in 2025 and about 63% in 2050 (71% is reached in 2054) -->

---
*This page was last updated in version 5.0.0.*
