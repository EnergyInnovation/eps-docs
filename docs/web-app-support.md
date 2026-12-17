---
title: Web Application Support Variables
---

The "Web Application Support Variables" sheet contains a variety of outputs, many (but not all) of which are used in the web application interface for the Energy Policy Simulator (EPS).  In general, the EPS uses a single unit for each type of quantity: BTUs for energy, grams for pollutants, etc.  These are often not the best units for display on the graphs in the web application.  Accordingly, another purpose of this page is to convert each output to the units that will be used in the web application.

Most users of the Vensim model will not need to examine or use the variables on this page.  However, referring to this page can be a way to view a variety of interesting and important outputs (useful if you are unsure what sort of model outputs might be worth examining), and it can be a convenient means of seeing certain outputs converted into more meaningful units.  This may sometimes save you the trouble of performing a unit conversion yourself.

## Unit Conversions

Various unit conversion factors are arrayed in the top left side of the sheet.  The following screenshot shows the conversion factors:

![unit conversion factors](/img/web-app-support-UnitConvFactors.png)

Some of these factors, colored in light green, are universally true and so should not be adjusted by the model user, even if customizing the model for a different country.  For example, there will always be one million MWh per TWh.  Conversion factors for coal, natural gas, and liquid fuels (petroleum gasoline, petroleum diesel, biofuel gasoline, biofuel diesel, and jet fuel) can vary by country, because the chemical composition of these fuels may vary from place to place and from year to year.  (In fact, they are implemented as time series in the U.S. model, because the energy content of petroleum gasoline and of biofuel gasoline change very slightly during the model run.)  For some other variables, the choice of output units may vary between regions, such as the choice to use miles or kilometers when reporting passenger or freight distance traveled. 

Dollars per Output Currency Unit converts the model's internal currency unit (dollars) into whatever currency output unit is most appropriate for the modeled country or region.  In the U.S., the output currency units are "billions of US dollars."

Different sizes of the same unit are used when the same type of thing (such as CO2e emissions or a quantity of fuel) is used in two or more graphs with different scales, or as part of a ratio of quantities.  For example, `BpTPEU BTU per Large Primary Energy Unit` is used in the graph of total primary energy consumed, while `BpTPEU BTU per Small Primary Energy Unit` is used in the graph of primary energy per unit GDP. A third size, `BpTPEU BTU per Medium Primary Energy Unit` (one million BTU in the U.S. data), is also on this sheet. A few conversion factors on this sheet are also read by calculations outside the output variables, because some policy levers are entered in display units. The currency factor converts levers set in output currency units into dollars, `BpMMTH BTU per MMT Hydrogen` is also used in hydrogen subsidy, contract-for-difference and emissions calculations, and the medium primary energy unit converts the clean industrial heat and thermal battery heat production subsidy levers, which are set in currency per medium primary energy unit, into dollars per BTU. Changing these factors therefore changes the meaning of those lever settings, not only the units of a graph.

## Output Variables

Variables available for use in the web application are arrayed in columns.  Each column represents one of the first-tier graph categories in the web interface, and the graphs in that column are the graph options that appear in the second-tier graph selector menu within that category.

By convention in the EPS, output variables' names always begin with the word "Output" (and no other variables' names begin with the word "Output").

In most cases, each variable is converted via the relevant conversion factor to obtain its "Output" version.

Some graphs are single-variable graphs.  This means that any given scenario only shows up as a single line on the graph.  For example, in the "Emissions:CO<sub>2</sub>e" category, the "Total (includes land use)" graph is a single-variable graph.  The web application allows the user to display different scenarios as curves on a single-variable graph.  Here is an example of a single-variable output graph as it appears in the Web Application Support sheet:

![output CO2e emissions structure and graph](/img/web-app-support-OutputCO2e.png)

Note that the Y-axis may be scaled differently in Vensim than in the web application.

<!-- TODO: screenshot may need replacement — the Web Application Support Variables view no longer carries a small graph beside each output variable (it held 185 embedded graphs in 4.0.7 and holds 1 in 5.0; a smaller number of graphs were added to sector views), so this picture and the emissions-by-sector pictures below show graphs that are no longer on the sheet -->

Multiple-variable output graphs may be multi-line or stacked area graphs.  While the web application can handle stacked area graphs with positive and negative areas, Vensim does not display this correctly, so some graphs that are likely to have negative elements (such as the "Government Cash Flow Accounting" graph) may be displayed as line graphs in Vensim but as stacked area graphs in the web app.

Sometimes the calculated values in the model are distributed into different "buckets" for use in output graphs.  For example, in the graph of CO<sub>2</sub>e emissions by sector, the agriculture and waste management industry categories are split out from "Industrial Sector Pollutant Emissions" so that they can be displayed as separate series on the graph.

![calculations for emissions by sector graph](/img/web-app-support-EmisCalc.png)

Here is the corresponding graph of emissions by sector:

![emissions by sector graph](/img/web-app-support-EmisbySectorGraph.png)

Some output variables serve graphs in the web application's household and fuel menus. For example, the graph of the change in energy spending per household uses 'Output Change in Average Household Energy Spending', which divides 'Change in Energy Spending per Household' (from the [Cross-Sector Totals](cross-sector-totals) sheet) by the output currency unit. 'Output Total Change in Household Energy Expenditures' reports the change for all households together. The variables 'Output Change in Average Household Spending on Electricity', '... on Gasoline and Diesel', '... on Natural Gas' and '... on Other Fuels' split the same change by fuel, adding the household's building and transportation spending on each fuel. The "other fuels" figure is calculated as 'Output Change in Average Household Energy Spending' minus the electricity, gasoline and diesel, and natural gas figures.

The graphs of fossil fuel use by end use read the variable 'Energy Use by Fuel and End Use' on the Cross-Sector Totals sheet, which adds up the use of each fuel in each end use (electricity generation, each vehicle type, four building end use groups, nine groups of industries, district heat, hydrogen production and carbon removal). The variables 'Output Fuel Use by End Use', 'Output Fossil Fuel Use by End Use', 'Output Coal Use by End Use' and 'Output Refined Petroleum Fuels Use by End Use' convert it to the large primary energy unit. The fossil fuel total leaves out crude oil, because crude oil is refinery input and adding it would count the refined products twice.

The hourly electricity graphs show the six electricity timeslices. For the four representative days, one output variable covers all of them, with the timeslice as a subscript. For the two net peak days, the sheet has separate variables whose names include "Net Peak Summer Day" or "Net Peak Winter Day" (for example, 'Output Total Electricity Dispatched by Hour by Plant Type on Net Peak Summer Day'). Each one picks out the single net peak timeslice, so it has only an hour subscript (plus the plant type, sector component, vehicle type or industry category where the graph needs it). These variables show one average day of the timeslice, not an annual total.

Hourly electricity demand by sector is also available here, for example 'Output District Heat Electricity Demand by Hour' and 'Output Geoengineering Sector Electricity Demand by Hour'. Each multiplies the sector's annual electricity demand by its hourly load factors for every timeslice and hour and converts to terawatt-hours.

The district heat graph of heat production by fuel uses 'Output District Heat Provided by Dedicated Facilities', which counts only heat from dedicated (non-CHP) facilities.

'Energy Related Pollutant Emissions by Fuel' adds up each fuel's emissions across the sectors, including the CCS power plants (hard coal, natural gas combined cycle, biomass and lignite with CCS) and both hydrogen turbine types.  'Percentage Points Contributed to Change in Gross Domestic Product by ISIC Code' divides each industry's change in value added by BAU GDP, so the contributions add up to the percent change in GDP.

Seven more variables report industrial CHP and by-product fuel: CHP fuel use by fuel, CHP electricity generation (in total, by industry and in BTU), CHP electricity sold to the grid, CHP useful heat, and by-product fuel use by fuel (for example, 'Output Industrial CHP Electricity Generation by Industry').  No web application graph uses them.

Wedge diagrams and cost curves cannot be rendered in Vensim.  To see these graph types, you must use the web application.

The Web Application Support sheet itself carries few graphs. Some sector sheets carry small graphs of their own results (for example Cross-Sector Totals, Hydrogen Supply, District Heating and the industry sheets), which can serve as a quick check that those results are producing data; for other outputs, use the graph tools described in [How to Conduct Analysis in Vensim Model Reader](how-to-conduct-analysis). These small graphs are not intended to be used for data analysis, as they generally lack sufficient detail. For data analysis use, it is recommended you use the versions of these graphs that are available through the web application. If you wish to perform data analysis in Vensim, you can follow the guidelines discussed in the help pages in the [How to Conduct Analysis in Vensim Model Reader](how-to-conduct-analysis) section.

---
*This page was last updated in version 5.0.0.*
