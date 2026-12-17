---
title: Industrial Combined Heat and Power Policies
---
Combined heat and power (CHP) systems make electricity and use the exhaust heat for steam or hot water, so one fuel supply serves both needs.  Many industrial plants burn fuel in boilers only to make steam.  Converting such a boiler to CHP lets the plant make some of its own electricity and buy less from the grid.

Whether a plant converts depends on what CHP costs compared with the electricity and fuel it saves or uses.  Policies that make conversion more attractive fall into a few groups:

* **Standards or mandates** that require plants to convert, or to meet an efficiency level that CHP can meet.
* **Financial incentives**, such as grants, tax credits, or payments for each unit of electricity that CHP generates.
* **Tariff and interconnection rules.**  Utilities often charge customers that generate their own electricity a *standby charge* for keeping grid capacity ready for the days the onsite generator is down.  Reforming these charges, for example by basing them on a unit's actual outage rate or billing backup power only as it is used, makes CHP more valuable.  Guaranteed grid access and interconnection standards, which are pre-approved criteria that generators must meet to connect, can lower costs and speed up connections.  In the U.S., the Public Utilities Regulatory Policy Act of 1978 established CHP plants as "qualified facilities" and required utilities to purchase power from them.
* **Technical assistance**, which shows businesses that could benefit from CHP what it would save.

*For a more detailed discussion of industrial efficiency policy, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-energy-efficiency/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models Industrial CHP Policies

The EPS has four levers for industrial CHP.  Each one acts on the conversion of steam boilers to CHP, which is described on [Industrial Combined Heat and Power](industry-chp).  The first three levers are set separately for each industry category.  The fourth has a single value for the whole region.

* **Industrial CHP Conversion Standard** ('Min Fraction of Industrial CHP Conversion Potential Deployed'): the share of each industry's conversion potential that must be converted, between 0 and 100 percent.  The potential is the heat fuel that serves conventional steam boilers, not CHP.  The standard is a requirement, so it applies whether or not CHP pays back.  The model converts the larger of the cost-effective share and the standard, so the standard is a floor and the two do not add up.  A setting of 1 requires the whole potential to be converted.
* **Industrial CHP Capital Subsidy** ('Perc Subsidy for Industrial CHP Capital Cost'): the share of the capital cost of new CHP systems that the government pays, between 0 and 100 percent in the model (the web app limits it to 95 percent).  It shortens the payback that firms use to decide whether to convert.
* **Industrial CHP Production Subsidy** ('Subsidy for Industrial CHP Electricity Production'): a payment for each megawatt-hour of electricity that a CHP system generates, in dollars per megawatt-hour, from 0 to 60.  It is paid only on electricity from boilers that converted to CHP.  CHP that exists in the business-as-usual (BAU) case is not paid.  It adds to the yearly value of a conversion and so shortens the payback.
* **CHP Standby Charge Reform** ('Perc Reduction in Industrial CHP Standby Charges'): the share of the standby charge on industrial CHP that is removed, between 0 and 100 percent.  It applies to all industries.  The model charges a standby charge on all CHP generation, and the reform cuts the charge on existing CHP as well as on converted systems.

The policy implementation schedule phases each lever in over time.

### What Each Lever Changes

The capital subsidy, the production subsidy and the standby charge reform change the payback of conversion.  The model compares the payback with the share of firms that accept each payback, and measures the newly worthwhile share of the potential against the payback at BAU prices.  Firms therefore convert only as much as the policy adds to what the BAU case already has.  A lever at zero changes nothing.

The standard does not depend on the payback.  It sets a minimum share to convert.

A converted boiler keeps supplying the same heat.  It burns extra fuel to make electricity, and the plant buys that much less electricity from the grid.  The extra fuel counts in the industry's fuel use and emissions.  The electricity the plant no longer buys counts in the electricity sector.  Whether conversion lowers total emissions therefore depends on the emissions of the grid electricity it displaces.

The standby charge reform has an additional effect.  It lowers the standby payments of CHP that already exists, which reduces the electricity spending of those plants.

### Who Pays

The government pays the capital subsidy and the production subsidy.  They are counted with the other industrial efficiency measure subsidies in the government's cash flow.  The cost of the CHP equipment, its operating and maintenance cost and its financing are counted in the industry's capital spending and costs, as for waste heat recovery measures.  The change in standby charges is a change in the plant's electricity spending.  Electricity suppliers receive less when the charge is cut.

### Limits of the Representation

* Only the conversion of steam boilers is modeled.  District heat CHP has its own lever ([Convert Non-CHP Heat Production](convert-non-chp-heat-production)).
* The potential depends on input data.  In the U.S. data, the potential is zero for agriculture and forestry, coal mining, oil and gas extraction, other mining and quarrying, other manufacturing, energy pipelines and gas processing, water and waste, and construction, so no conversion happens there.  The standby charge reform still lowers the payments of any CHP that those industries already have.  Elsewhere, the share of non-CHP heat fuel that can convert runs from under 1 percent (glass and cement) to 44 percent (computers and electronics).  It is between 33 and 41 percent in food, textiles, paper, chemicals, and rubber and plastics.
* The potential shrinks if the industry electrifies its heat, because there is less boiler fuel to convert.
* The model uses a single reference system for new CHP in every industry.  In the U.S. data, it is a 40 megawatt gas turbine.

<!-- TODO: The web app text does not give guidance for setting values; staff may want to add typical subsidy levels and standby reform examples with sources -->

For the full description of how the EPS tracks existing CHP, conversion, standby charges and the cash flows, see [Industrial Combined Heat and Power](industry-chp).

---
*This page was last updated in version 5.0.0.*
