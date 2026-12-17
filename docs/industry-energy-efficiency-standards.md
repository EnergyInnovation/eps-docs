---
title: Industry Energy Efficiency Standards
---
Industrial energy efficiency standards set minimum allowable energy efficiency criteria for existing and newly constructed plants, taking into account different types of raw materials, fuels, and capacities.  Standards might include minimum efficiency criteria for specific pieces of equipment (e.g., motors or belts).  Standards can also be based on production (e.g., energy use per ton of cement production).  Energy performance standards should target the enterprises that produce energy-intensive materials.

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-energy-efficiency/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models Efficiency Standards

The EPS represents industrial efficiency standards as standards for newly bought equipment.  There are two levers, each set by industry and by industrial process (for example, process heat between 100 and 200 degrees C, or machine drive):

* **Energy Efficiency Standards for Electrical Eqpt** ('Perc Improvement in Eqpt Efficiency Stds Above BAU for Electricity'): applies to equipment that runs on electricity.
* **Energy Efficiency Standards for Other Eqpt** ('Perc Improvement in Eqpt Efficiency Stds Above BAU for Combustible Fuels'): applies to equipment that runs on any other fuel.

Each lever is the improvement in efficiency, relative to the business-as-usual (BAU) path, of the equipment bought in that year.  A setting of 0.25 means that new equipment delivers 25 percent more service per unit of energy, which cuts the energy needed per unit of output by 20 percent.  The policy implementation schedule phases the standard in over time.

A standard applies only to equipment bought while it is in effect.  It does not change the equipment that is already installed, which keeps its energy use until it retires, so the savings grow as the stock turns over.  Long-lived equipment, such as process heating equipment with an average life of about 40 years in the U.S. data, turns over slowly.  Users who want standards to reach existing equipment sooner can combine them with the early retirement policy.

More efficient equipment costs more, and the EPS adds this cost to the price of the new equipment.  The price rises with the size of the improvement, according to an elasticity that varies by process and fuel.  In the U.S. input data, the elasticities come from technical support documents that the U.S. Department of Energy published when it set efficiency standards for equipment.

The standard works alongside the response of buyers to fuel prices.  Where a standard is set (any setting above zero), new equipment is as efficient as the standard requires, or as efficient as the price response would make it if that is higher.  The two effects do not add together.

Standards for equipment do not include the energy savings of waste heat recovery or process efficiency measures, which have their own levers; see [Cogeneration and Waste Heat Recovery](cogeneration-and-waste-heat-recovery) and [Improved System Design](improved-system-design).  The EPS does not model standards that are based on production, such as energy use per ton of cement.

For the full description, see [Industry - Efficiency Measures and Equipment](industry-efficiency-measures#efficiency-of-new-equipment).

<!-- TODO: staff to confirm: web-app text for the two levers says "% reduction in energy use", but the equations treat the setting as an efficiency improvement with multiplier 1/(1+setting) on energy per unit of output -->

---
*This page was last updated in version 5.0.0.*
