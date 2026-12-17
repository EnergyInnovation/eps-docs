---
title: Building Component Electrification
---
Building electrification policies require that certain new building equipment—such as water heaters, furnaces, other heating equipment, stoves, and dryers—use electricity as a fuel rather than other fuels like natural gas or fuel oil.  These kinds of building electrification policies are usually best achieved via [building codes](building-energy-efficiency-standards) for new buildings as it is easier to mandate component electrification when a building is first being constructed.

Whether or not building electrification policies reduce GHG emissions depends heavily on the composition of the electricity grid.  In areas where the electric grid is made up primarily of fossil fuel sources, increased building electrification can actually increase GHG emissions relative to the status quo.  Therefore, careful analysis is needed—and complementary policies likely required—before implementing building component electrification policies.  However, building electrification will be important for meeting long-term goals for emissions reductions.

## How the EPS Models It

The lever 'Fraction of New Bldg Components Shifted to Other Fuels' sets the share of newly sold components that switch fuel. It has a setting for each building component (heating, cooling and ventilation, envelope, lighting, appliances, other) and each building type (urban residential, rural residential, commercial, and data centers), and it is phased in over time by the policy implementation schedule. The default is zero everywhere. Which fuel each source fuel switches to is set by the input 'RBFF Recipient Buildings Fuel Fractions'. In the U.S. input data, every fuel except biomass shifts to electricity, so the lever is an electrification lever, but the input can be changed to shift components to a different fuel.

Electric equipment uses less energy than fuel-burning equipment to provide the same service, so the model adjusts the energy use of shifted components by an efficiency difference ('PCFURfE Percentage Components Fuel Use Reduction for Electricity', by component). The fuel used to generate the electricity is handled in the [Electricity Supply](electricity-sector-main) sector.

Shifted equipment can cost more or less than the equipment it replaces. The model adds the difference to spending on new building components: the fuel use shifted to electricity, measured as the fuel the replaced equipment would have burned, times an input incremental cost per unit of that fuel use, by source fuel ('ICpUEfEBE'). The input exists for the heating, appliances, and other components of the residential and commercial building types. Every other combination, including all data center components, has an incremental cost of zero. In the U.S. input data, all policy-driven electrification is assumed to use heat pumps rather than electric resistance heating, with costs from EIA's 2018 study of building equipment costs and, for commercial heat pumps, NREL's Electrification Futures Study. Owners pay the extra cost in the year of purchase. See [Buildings Sector (main)](buildings-sector-main#component-elec) and [Buildings Sector (cash flow)](buildings-sector-cash).

<!-- TODO: verify: the cost sources are from the About tab of bldgs/ICpUEfEBE (read from file); the documents were not opened -->

---
*This page was last updated in version 5.0.0.*
