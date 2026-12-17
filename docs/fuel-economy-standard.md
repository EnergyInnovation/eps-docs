---
title: Fuel Economy Standard
---
Fuel-economy standards are minimum fuel efficiency standards for new vehicles. These standards curb GHG emissions by improving the fuel efficiency of the new vehicle fleet.  Fuel-economy standards should be administered upstream to capture 100 percent of the market for new vehicles, requiring each vehicle manufacturer to meet a fleet average fuel-economy standard for all new vehicles sold during a year.  Fuel-economy standards can also be designed to provide flexibility and reward performance by allowing credit trading between manufacturers (rewarding manufacturers that offer more fuel-efficient product mixes by allowing them to sell credits to underperforming manufacturers).  More stringent standards should phase in gradually with a clear ramp to meeting a final target.  This approach allows manufacturers time to meet the final target while promoting continuous improvement by improving fuel economy on an ongoing basis.

In most cases, fuel-economy standards save customers money over the lifetime of the vehicle due to reduced spending on fuel.  However, many purchasers of new vehicles often do not account for lifetime fuel use in their purchasing decisions, and increases in vehicle cost may be perceived as increasing costs to consumers.

Fuel-economy standards improve new vehicle efficiency, but in the absence of complementary [fuel-price](fuel-taxes) or [emissions tax](carbon-tax) policies, some of this gain may be offset by increased vehicle use due to the cheaper cost per mile of traveling.  This “rebound effect” phenomenon is exacerbated if fuel is subsidized rather than taxed.  Fuel taxes are thus a useful complement to fuel economy standards.

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/vehicle-performance-standards/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models It

The user sets a percentage improvement in the fuel economy of new vehicles, above the level they would otherwise have in that year (the BAU level plus any fuel price and feebate effects), separately for each cargo type and vehicle type. The improvement phases in on the policy's implementation schedule. It is applied to the fuel economy of newly sold vehicles ('New Vehicle Fuel Economy after Standards'), after the effects of fuel prices and the feebate and before any R&D improvement. An input ('VTStFES Vehicle Technologies Subject to Fuel Economy Standard') says which vehicle technologies are covered. In the U.S. input data, the standard applies to gasoline, diesel and LPG on-road vehicles and to diesel off-road vehicles, and not to battery electric, natural gas, plug-in hybrid or hydrogen vehicles.

Fuel economy is measured in vehicle-miles per BTU. Each year's improved new vehicles join that year's vintage of the fleet, and the fleet average fuel economy improves only as vehicles of earlier vintages retire. The standard therefore reaches fleet fuel use gradually, at the pace of fleet turnover. See the [fuel economy standards section](transportation-sector-main#fuel-econ-std) and [Tracking Fleet Average Fuel Economy](transportation-sector-main#tracking-fleet-average-fuel-economy) of the transportation page.

Cheaper driving per mile can raise how far each vehicle is driven (the rebound effect described in the opening text above). The model applies an elasticity of vehicle use with respect to fuel cost per vehicle-mile, by vehicle type, to the change in fuel cost per vehicle-mile between the policy and BAU cases. The fuel cost per vehicle-mile uses last year's fleet average fuel economy, so the rebound follows the fleet, not just new vehicles, with a one-year lag.

In the U.S. input data, the elasticity ('EoDfVUwFC') is -0.1 for light-duty vehicles and motorbikes, -0.15 for heavy-duty vehicles, rail and ships, and about -0.29 for aircraft. The light- and heavy-duty values come from the EPA and NHTSA greenhouse gas and fuel economy rules (2012 and 2011), the aircraft value from International Air Transport Association briefings (2008 and 2010), and the rail and ship values from Sinha and Labi's *Transportation Decision Making* (2007); motorbikes are assumed to match light-duty vehicles.

<!-- TODO: verify: sources are from the About tab of trans/EoDfVUwFC (read from file); the documents were not opened -->

---
*This page was last updated in version 5.0.0.*
