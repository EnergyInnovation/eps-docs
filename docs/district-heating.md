---
title: District Heating
---

## General Notes

In the Energy Policy Simulator (EPS), "heat" is an energy carrier like electricity. It is generated centrally by district heat plants (which may be CHP plants and also produce electricity), then distributed to buildings and facilities that use the heat.

"District heat" refers only to the heat that is generated centrally and piped to a building or industrial facility. Heat that is generated and used on-site at an industrial facility is not "district heat" and is not included in the "heat" energy carrier total. (Similarly, electricity that is generated and used on-site at an industrial facility is not included in the "electricity" total, as this total serves to inform the model how much demand the Electricity Supply sector must serve.  The exception is a change in industrial combined heat and power output, which changes what plants buy from the grid; see [Industrial Combined Heat and Power](industry-chp).)

In the U.S., district heat is a relatively minor part of the energy system. It is only used by commercial buildings, not by residential buildings, nor industrial facilities. Our U.S. input data considers this energy use in the commercial building sector, so we are not currently utilizing the district heat module in the U.S. model. However, the structure in this model section supports countries for which district heat plays a more important role (so the model can be easily customized by swapping input data).

All calculations for district heating (policy case, BAU case, and cash flow) are handled on one sheet in the Vensim model. As is the case for other sectors, the documentation here only discusses the policy case and cash flow, not the BAU case.

## Emissions and Fuel Use

First, we find the total usage of the "heat" energy carrier by the Buildings and Industry sectors, accounting for heat distribution losses.

![total heat use](/img/district-heating-TotHeatUse.png)

<a id="convert-coal"></a>

Next, we find the fraction of district heat that is generated from each fuel (e.g. coal, natural gas, etc.). The BAU fractions are taken in as time-series input data, and the fractions in the policy case can be adjusted by the district heat fuel shifting policy lever. This lever allows the user to shift the fuel mix from the BAU case to whatever fractions are specified for the policy case in the input data variable `RHFF Recipient Heat Fuel Fractions`. The total heat use is then divided up by the fuels that provide that heat. For most regions, we use this lever to shift district heating fuels to electricity by default.

![fuel used to create district heat](/img/district-heating-FuelUse.png)

Next, we determine the fraction of district heat that is provided by combined heat and power (CHP) plants. BAU data break out the CHP share of district heat by fuel, to allow for the circumstance where heat-providing CHP plants tend to more often burn one fuel type (such as natural gas), while dedicated heat plants tend to more often burn a different fuel type (such as coal).

We assume CHP plants would have been run irrespective of heat demand in order to provide electricity, and so, these plants should be included within the Electricity Sector. To avoid double-counting these plants, we only consider heat provided by "dedicated facilities" (i.e. non-CHP plants) in the "District Heating" part of the model.

<a id="chp"></a>

The user may use the district heat CHP conversion policy to specify what fraction of heat provided by non-CHP plants in the BAU case should instead be provided by CHP plants in the policy case, thus effectively removing those plants from consideration within the "District Heating" model sheet.

Where the CHP that supplies district heat sits at power plants, its heat output falls when those plants generate less than in the BAU case.  The input 'BESSDHC Boolean Electricity Sources Supplying District Heat CHP' marks the power plant types that supply that heat (1) and the others (0).  'Fleet Availability Factor for District Heat CHP' is last year's policy-case generation from the marked plant types divided by their BAU generation in the same year, capped at 1.  It is 1 if the BAU generation is zero.  The factor scales the BAU CHP fraction in 'Fraction of District Heat from CHP', and the heat that CHP no longer supplies comes from dedicated facilities instead.  Last year's generation avoids a loop through the district heat electricity demand of the same year.  In the U.S. input data, no plant type is marked, so the factor is always 1.

We remove the fraction of heat provided by CHP plants, to obtain the amount of heat provided by dedicated (non-CHP) facilities.

![CHP fraction of district heat](/img/district-heating-CHPFraction.png)

Some heat can be lost through the boiler walls, and in transmission and distribution systems (e.g. for hot water or steam), and there may be other inefficiencies in heat plants and distribution systems. We calculate the amount of fuel that dedicated district heat facilities must burn in order to meet the heat demand, accounting for heat losses and inefficiencies.

![district heating efficiency](/img/district-heating-Efficiency.png)

We separate out any electricity demand by district heat facilities, to include in the total electricity demand, which is calculated on the [Cross-Sector Totals](cross-sector-totals) sheet.

![district heating electricity use](/img/district-heating-ElectricityUse.png)

Finally, we apply the emissions intensities by fuel to obtain emissions by pollutant. We use industry-sector (rather than utility-sector) pollution emissions indices, because district heat plants are smaller than utility-scale electricity generating plants and may be more similar to major industrial facilities in terms of size. We also report a version of the emissions summed across fuels, so that total emissions of each pollutant from the District Heating sector can be more quickly assessed.

![emissions from district heating](/img/district-heating-Emissions.png)

## Changes in Cash Flow

### Cost of Shifting to CHP Facilities

The model estimates the cost associated with purchasing necessary equipment to provide a greater share of district heat from CHP facilities, as a result of the district heat CHP conversion policy. To do this, we begin by taking the difference between the amount of heat provided by dedicated (non-CHP) facilities in the Policy and BAU cases. For purposes of cost calculation, we subtract out the change in total heat use (due to efficiency or pricing policies in heat-demanding sectors) from the amount of heat shifted to CHP facilities. This effectively assumes that reductions in heat use come from reduced usage of dedicated facilities, rather than reduced usage of heat from CHP facilities.  The relevant model structure is shown in the following screenshot:

![heat shifted from dedicated to CHP facilities](/img/district-heating-HeatShiftedToCHP.png)

The quantity calculated above refers to the total amount of heat shifted to CHP facilities in the policy case relative to the BAU case. For purposes of knowing how much equipment needs to be purchased in the current model year, we need to know the amount of shifting from dedicated to CHP facilities that happened in the current year. To do that, we subtract last year's total shifted quantity from this year's total shifted quantity (never going below zero, so only new shifting is charged), as shown in the following screenshot:

![heat shifted to CHP facilities this year](/img/district-heating-ThisYearHeatShifted.png)

We multiply the heat shifted this year by the input data variable 'CECpUES CHP Equipment Cost per Unit Energy Shifted', the cost of the equipment needed to shift one unit of annual heat output to CHP, to find the 'Cost of CHP Conversion for Heat'. In the U.S. input data, this value is derived from Rocky Mountain Institute, *Reinventing Fire: Bold Business Solutions for the New Energy Era* (2011), which gives the investment cost and the annual energy savings of cogeneration and waste heat recovery; the workbook's About tab explains the conversion, including the adjustment from 2010 dollars to the 2012 dollars used for the model's other U.S. cost inputs. It is a single value for all years, though the variable can hold a time series for other regions. CHP equipment prices specifically for district heat plants are not available, so this cost represents CHP equipment generally. The resulting change in revenue is assigned to ISIC 28 (Machinery and equipment not elsewhere classified), for use in the [Cross-Sector Totals](cross-sector-totals) sheet and, ultimately, in the [Input-Output model](io-model).

<!-- TODO: P1 (Q-sweep): the U.S. CECpUES figures were measured off a published RMI chart (2011); the review flags this source for replacement — U.S. data note changes if the input is updated -->
<!-- Note for reviewers: CECpUES is converted from 2010 to 2012 dollars in its workbook, matching the U.S. internal currency year (OCCF converts 2012 dollars to 2024 output dollars at 0.713109). -->


![cash flow change for industrial equipment suppliers](/img/district-heating-EqptSupplierCash.png)

### Cash Flow Changes due to Spending on Fuels and Fuel Taxes

In each of the BAU and policy cases, the amount of fuel consumed to generate district heat is multiplied by the cost per unit energy (by fuel) to determine the total amount spent of fuel ('Amount Spent on District Heating Fuels' and 'BAU Amount Spent on District Heating Fuels'). The cost per unit energy, 'District Heat Fuel Cost per Unit Energy', is the pretax price for the district heat and hydrogen sector plus 'District Heat Fuel Total Tax or Subsidy Amount per Unit Energy'. That total is the carbon tax per unit energy for district heat fuels ('District Heat Fuel Carbon Tax Amount per Unit Energy', which is calculated for district heat on its own) plus the other fuel tax or subsidy amount that district heat and hydrogen share. The quantity of fuel consumed is multiplied by the amount of tax per unit energy to determine the quantity that was spent on taxes on the district heat fuels. We take the difference in the quantity of taxes spent in the BAU and policy cases to find the change in taxes paid. We take the difference in total amount spent on fuels, and we subtract the change in taxes paid, to find the change in amount of money going to the fuel industry (by fuel).

![cash flow changes due to spending on fuels and fuel taxes](/img/district-heating-FuelCost.png)

### Allocating Expenditures and Revenues

District heat facilities are part of the "other energy suppliers" cash flow entity, so we assign all expenditures on fuel and equipment by district heating facilities to this cash flow entity. We also divide by the total quantity of heat generated to find the change in expenditures (positive or negative) per unit heat compared to the first simulated year, which is used to adjust the price of heat on the [Fuels](fuels) sheet relative to the first year price.

![allocating change in district heating expenditures](/img/district-heating-AllocatingExpenditures.png)

Changes in fuel tax revenues are allocated to the government. Changes in revenues from equipment sales are allocated to the "non-energy industries" cash flow entity. (They were already also allocated to the proper ISIC code for use in input-output calculations, as noted above.) Changes in revenues from selling fuels are allocated to the corresponding fuel suppliers.

![allocating change in district heating revenues](/img/district-heating-AllocatingRevenues.png)

---
*This page was last updated in version 5.0.0.*
