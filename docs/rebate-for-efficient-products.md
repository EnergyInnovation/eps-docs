---
title: Rebate for Efficient Products
---
Rebates are a financial incentive used to encourage the purchase of efficient equipment, materials, or appliances by reducing upfront capital costs, which are generally higher for more efficient products.  Rebates are also offered to encourage building efficiency, for example through retrofitting existing buildings.  Criteria for determining which products or projects are eligible for rebates should be regularly updated to drive continuous improvement.  Similarly, rebates should reward performance, not investment, to ensure that products actually achieve the savings they are designed for.

Rebate programs work best as a complement to [building codes and appliance standards](building-energy-efficiency-standards).  Standards set the minimum efficiency level, and then rebates can help stimulate innovation from manufacturers and sales of more efficient products for energy-conscious consumers by reducing the high upfront costs of more efficient appliances.

For new buildings, rebates can be offered to developers that meet energy efficiency criteria, such as a certain level of insulation or installation of high-efficiency equipment.  For existing buildings, rebates are typically offered to help offset the costs of a retrofit or renovation.  The rebate value is often based on the anticipated amount of energy savings, and may have a tiered, fixed, or continuous structure.  In some cases, rebates can also be a fixed amount per unit of updated equipment (e.g. dollars per lightbulb).

The best rebate programs provide a continuous incentive for increased savings and pair an upfront installation-based rebate with a post-installation performance-based rebate.

For appliances, rebate programs offer either a point-of-purchase or a redeemable incentive for purchasing qualified energy-efficient products.  Qualification is based on exceeding labeling or minimum efficiency criteria.

## How the EPS Models It

The rebate program is an on-or-off policy for each building component. When it is on, it does two things for the three non-data-center building types (urban residential, rural residential, and commercial). It multiplies the BAU market share of each quality level by one plus an input change ('MSCdtRPbQL Market Share Changes due to Rebate Program by Quality Level'; in the U.S. input data, -0.074 for standard-compliant and +0.074 for rebate-qualifying products), and it pays a rebate on the spending on rebate-qualifying components. Data centers keep their BAU quality-level shares and receive no rebates.

The rebate is a percentage of the amount spent on new building components that qualify, by component ('RPbBCT Rebate Percentage by Building Component Type'). Every qualifying purchase gets the rebate, including purchases that would have been made without it. The rebate applies to new components only, not to retrofit spending. In the U.S. input data, the rebate is 7% for heating and for cooling and ventilation, 13.8% for appliances, and zero for the other components, based on the Department of Energy's review of state appliance rebate programs (*State Energy-Efficient Appliance Rebate Program: Volume 1*, 2015, https://www.energy.gov/sites/prod/files/2015/06/f23/SEEARP_volume_1_report_UPDATED%206-18-15.pdf).

The model treats the rebate as paid by energy suppliers, as a utility-funded program would be. The payment is divided among the energy supplier entities in proportion to the fuel mix of the component's energy use, and it is received by the building owners. See [Buildings Sector (main)](buildings-sector-main#rebate) for the quality-level calculation and [Buildings Sector (cash flow)](buildings-sector-cash) for the payments.

<!-- TODO: G53 (settled: confirmed, unchanged since 4.0.7; change-map item): the MSCdtRPbQL About tab says the values are percentage points of all sales that sum to zero across quality levels, but 'Fraction New Components by Quality Level' applies them as relative changes (BAU share x (1 + change)). For heating in the U.S. data the rebate-qualifying share goes from 0.598 to 0.642 (+4.4 points, not +7.4), and the two shares sum to 1.014. Prose follows the equation; it changes if the equation or the input is corrected -->

<!-- TODO: verify: source citation is from the About tab of bldgs/RPbBCT (read from file); the report was not opened -->

---
*This page was last updated in version 5.0.0.*

