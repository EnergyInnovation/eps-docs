---
title: Introduction
---

Each of the pages in the "Model Components" section explains the overall architecture and approach used by a given portion of the model.  For the four largest sectors (Transportation, Electricity, Buildings, and Industry), the "Main" and "Cash Flow" sheets are described on separate pages.  Some sectors have further pages for parts of the model that are large enough to need their own explanation, listed below.  The "BAU" sheets are not described here, because they are copies of the "Main" sheets with all policies removed.  (BAU sheets reference as many variables as possible from the "Main" sheets, to avoid redundant calculation and reduce visual clutter.)  Generally, the online documentation describes calculations within part of the model in the order they occur, which is often roughly left-to-right, then top-to-bottom, on each sheet in Vensim.

The Industry sector has these additional pages:

* [Industry - Steel](industry-steel): the production-pathway module for iron and steel (steel demand, capacity by pathway, pathway choice, energy and feedstock use, emissions, carbon capture, and cash flows).
* [Industry - Cement](industry-cement): the production-pathway module for cement (clinker demand, the kiln fleet by pathway, fuel use, CO<sub>2</sub> from fuel and limestone, carbon capture, carbonation, and cash flows).
* [Industry - Chemicals](industry-chemicals): the chemicals module, which adds abatement options for chemicals process CO<sub>2</sub> and feedstock.
* [Industrial Combined Heat and Power](industry-chp): industrial CHP: existing CHP that follows the heat fuel it serves, electricity that plants buy from the grid when CHP output changes, grid sales, conversion of steam boilers to CHP, standby charges, and the cash flows.
* [Industry - Efficiency Measures and Equipment](industry-efficiency-measures): the stock of industrial equipment by process and year of purchase, its retirement, the efficiency of new equipment, and waste heat recovery and process efficiency measures (industrial CHP conversion follows the same adoption pattern).
* [Industry - Fuel Choice and Equipment Costs](industry-fuel-choice): how new industrial equipment chooses a fuel, the costs that enter that choice, and how carbon prices, taxes, subsidies, and mandates act through it.
* [Industry - Financing and Cost of Capital](industry-financing): the financing of industrial equipment purchases, loan repayments, the cost of capital, and government support for clean equipment.
* [Industry - Thermal Batteries](industry-thermal-batteries): industrial thermal batteries as an option for process heat, including how they charge and what they cost.
* [Industry - Trade and Border Measures](industry-trade-and-border-measures): how imports and exports of nonenergy products respond to policy, the carbon border charge, tariffs, free allocation of carbon permits, and emissions that move abroad.

The Electricity sector has one more page, [Electricity Sector (rates)](electricity-sector-rates), which turns supplier costs into the retail electricity price paid by each group of customers.

Many screenshots of model structure are used in these sections.  A key to the meaning of the variables' background colors exists in the model, on the "Structural Overview" tab.  It is useful to know the meanings of the colors when reading the model component descriptions in the documentation.  Here is a screenshot of the key:

![key to variable colors](/img/model-component-descriptions-ColorKey.png)

---
*This page was last updated in version 5.0.0.*
