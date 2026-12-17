---
title: Thermal Battery Subsidies
---
Thermal batteries use electricity to heat a storage material such as firebrick, and release the stored heat as steam or hot air for industrial processes. Because they can charge when electricity is cheap and plentiful, they can serve industrial heat from the grid at low cost and can help the grid use more wind and solar. Thermal batteries are a young technology, and governments can support early deployment with:

* An **investment credit**, which pays a share of the battery's capital cost.
* A **production credit**, which pays for each unit of heat the battery delivers, usually for a limited number of years.

*For more on thermal batteries in industry, see Rissman and Gimon, "Thermal Batteries: Decarbonizing U.S. Industry While Supporting a High-Renewables Grid," Energy Innovation, 2023 (https://energyinnovation.org/report/thermal-batteries-decarbonizing-u-s-industry-while-supporting-a-high-renewables-grid/). The report's web page, which was read, describes thermal batteries as systems that convert electricity to heat, store it and release it when needed; it does not discuss investment or production credits.*

## How the EPS Models It

Thermal batteries compete with fuels and electric equipment when industries buy new heating equipment, in every region, except for the iron and steel industry. The model page [Industry - Thermal Batteries](industry-thermal-batteries) describes the battery, its charging and its costs. Two levers support them, both set separately for each of the five heat bands (below 100 C, 100 to 200 C, 200 to 500 C, 500 to 1000 C and above 1000 C):

* **Investment credit** ('Perc Subsidy for Thermal Battery Equipment'): the share of the battery's capital cost the government pays, from 0 to 100 percent. It lowers the cost that buyers compare with other options, and the government pays the amount in the year of purchase.
* **Production credit** ('Subsidy for Thermal Battery Heat Production'): a payment per unit of heat service delivered (per million BTU in the U.S. EPS; the unit is the region's medium primary energy unit). The model pays the rate in effect in the year a battery was installed to that group of batteries, for a fixed number of years (10 in the U.S. input data), and then it ends. The credit also counts, for the duration, in the cost the buyer compares.

The credits only apply to the heat bands a battery can serve. In the U.S. input data, batteries can serve all five bands, with the band above 1000 C partly excluded because some high-temperature processes cannot use a thermal battery.

### Who Can Claim

The control setting 'Industry Eligibility for Clean Heat Credits' decides which industries receive these credits, as it does for the generic clean heat credits ([Clean Industrial Heat Subsidies](clean-industrial-heat-subsidies)).

### Costs and Cash Flows

The government pays the credits as part of the cash flow type 'indst clean heat subsidy', and the control setting 'GRA for Industry Clean Heat Subsidies' decides how the government pays for them. The credits are transfers, so the input-output model does not count them as production.

There are no baseline credits in the model, so any payment is the effect of the lever. The credits affect adoption relative to the other heat options. The charging electricity of the added batteries raises electricity demand (on the grid in the cheapest hours, or through dedicated clean generation), which is described on the model page. Other levers that make batteries more or less attractive are a lower cost of capital for clean equipment ([Industrial Financing Support](industrial-financing-support)), subsidies for the electricity that charges them (the electricity generation and capacity construction subsidies reach the dedicated generation), and the carbon tax, which raises the cost of the fuels they compete against.

---
*This page was last updated in version 5.0.0.*
