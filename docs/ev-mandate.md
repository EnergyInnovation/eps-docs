---
title: Zero-Emission Vehicle Sales Standard
---
Zero-emission vehicle (ZEV) targets set criteria for the minimum number or percentage of ZEVs that must be sold in a given year.  ZEV policies should include interim targets, with a steady increase leading to the desired final year value.  Because ZEVs are still an emerging technology, ZEV policies are often coupled with rebates or other incentives to encourage consumers to invest in the often more expensive upfront ZEV costs, though [many electric vehicles are cheaper off the lot than gas cars from day one](https://energyinnovation.org/publication/most-electric-vehicles-are-cheaper-off-the-lot-than-gas-cars-from-day-one/).  Additionally, support for vehicle charging infrastructure is in important supporting policy.

The effectiveness of ZEV policies in reducing GHG emissions depends heavily on the composition of the electricity grid.  In areas where the electric grid is made up primarily of fossil fuel sources, increased vehicle electrification can actually increase GHG emissions relative to the status quo.  However, vehicle electrification will be important for meeting long-term goals for emissions reductions.

For passenger heavy duty vehicles (HDVs), these policies can either require a minimum proportion of the fleet be electrified, or can require that cities invest in infrastructure to electrify the bus fleet.  For example, trolleybuses, which are common in many cities, draw power from electric lines place over streets.  Because individual heavy duty vehicles are harder to electrify given their power and weight requirements, it may be necessary to have this infrastructure in place prior to achieving high levels of vehicle electrification.

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/electric-vehicle-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models It

The Zero-Emission Vehicle Sales Standard sets a minimum share of new vehicle sales that must be zero-emission vehicles (ZEVs) in each subregion. Two levers set the requirement, one for each subregion and one region-wide. Which technologies count as ZEVs is an input that can be changed with a policy lever. The model first allocates new vehicles among technologies by cost. If the ZEV share is below the requirement, it scales ZEV sales up and non-ZEV sales down. See the [ZEV standard section](transportation-sector-main#ev-mandate) of the transportation page.

The standard changes which technologies are bought. It does not change how many new vehicles are bought, because that number is set by the fleet needed and the vehicles that survive from earlier years (see [Calculating Number of New Vehicles](transportation-sector-main#calculating-number-of-new-vehicles)). ZEVs bought in a year join that year's vintage and stay in the fleet until they retire by age. The ZEV share of the fleet, and the resulting changes in fuel and electricity use, therefore trail the ZEV share of sales. The fleet changes faster for vehicle types with short lifetimes.

---
*This page was last updated in version 5.0.0.*
