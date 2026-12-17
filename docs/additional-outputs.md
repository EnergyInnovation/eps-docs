---
title: Public Health and Additional Outputs
---

In addition to the totaled quantities available on the [Cross-Sector Totals sheet](cross-sector-totals) and the [Cost Outputs sheet](cost-outputs), the Energy Policy Simulator (EPS) calculates numerous other outputs that are useful for understanding the full range of impacts of the modeled policy package.  A variety of these outputs are available on this sheet.

## Public Health

The EPS calculates emissions reductions of 12 different pollutants, several of which have direct, negative impacts on human health, such as nitrogen oxides (NO<sub>X</sub>), sulfur oxides (SO<sub>X</sub>), and directly-emitted particulate matter (PM).  Most of the same policies that reduce greenhouse gas emissions also reduce emissions of these other pollutants ([carbon capture and sequestration](ccs) being the most important exception), so most policy packages that aim to mitigate climate change also have direct human health benefits.

Typically, to calculate the change in health outcomes due to a change in emissions, two intervening calculation steps are necessary:

1. Changes in pollutant emissions are entered into a gridded air quality model, such as [GEOS-Chem](http://acmg.seas.harvard.edu/geos/) or [CMAQ](https://www.epa.gov/cmaq), to determine the change in ground-level concentration of various pollutants throughout the modeled year.

2. Changes in ground-level concentration are fed into epidemiological concentration-response functions (CRFs), which relate the change in concentration to the change in a rate of a negative health outcome, such as premature mortality.  Multiplying by the business-as-usual rate of that negative health outcome gives the change caused by the policy package.

Though CRFs can be computed quickly, gridded air quality models are slow to run, so they cannot be directly integrated into a computer model that provides real-time interactivity and feedback, such as the EPS.  Fortunately, some organizations that use gridded air quality models, such as the U.S. Environmental Protection Agency, have computed and [published "reduced-form tools"](https://www.epa.gov/benmap/reduced-form-tools-calculating-pm25-benefits) that enable one to calculate the public health benefits of emissions reductions without running a gridded air quality model oneself.  These tools can produce results that are ["reasonably comparable to those derived from full-form models"](https://www.epa.gov/sites/production/files/2019-11/documents/rft_combined_report_10.31.19_final.pdf) and are the best available option for computing public health benefits in the EPS.

The EPS calculates the change in the following public health outcomes caused by the policy package:

- Premature mortality (i.e. deaths, both infant and child/adult)
- Asthma symptoms (albuterol use, chest tightness, cough, shortness of breath, and wheeze)
- Asthma incidence (new cases)
- Hay fever (allergic rhinitis) incidence
- Respiratory emergency room visits
- Respiratory hospital admissions
- Nonfatal heart attacks
- Minor restricted activity days
- Lost workdays
- Lung cancer incidence
- Cardiovascular hospital admissions
- Alzheimer's disease hospital admissions
- Parkinson's disease hospital admissions
- Stroke incidence
- Out-of-hospital cardiac arrest incidence
- Cardiac emergency room visits
- School loss days

In the web interface, these are grouped into eight summary categories; the list above reflects the more detailed set of outcomes tracked in Vensim. 

Particulates are the primary cause of these negative health outcomes, including primary particulates (those directly emitted by combustion) and secondary particulates (those formed in the atmosphere by chemical reactions involving gaseous pollutants).  The health outcomes simulated in the EPS are only due to particulates, not other pollutants (such as ozone), so the public health impacts estimates produced by the EPS may be conservative.

### Model Structure

The total emissions of each pollutant in the BAU and policy cases are obtained from the [Cross-Sector Totals](cross-sector-totals) sheet, and we take the difference to find the change in pollutant emissions caused by the policy package.  (For the small number of EPS models configured to include emissions associated with imported electricity in the in-region emissions total, we exclude these emissions from the public health calculations, as we are only tracking health incidents caused by in-region emissions.)   We then multiply the change in emissions of each pollutant by a set of `Health Outcome Incidence per Ton Pollutant` multipliers, from the reduced-form tools discussed above.  In the U.S. input data, the multipliers come from EPA's COBRA tool.  COBRA works in short tons, so the input workbook assumes its per-ton rates are per short ton and multiplies them by 1.1023 to give rates per metric ton.  Outcomes are quantized (rounded down) in increments set by the input data variable 'Quantization Size for Health Outcomes.'

![public health benefits in the EPS](/img/additional-outputs-PublicHealthBenefits.png)

In some cases, it is useful to be able to see public health benefits in currency units - e.g. for comparison with other costs or savings.  The EPS monetizes avoided premature mortality, adult and infant together, using a Value of a Statistical Life (VSL) figure, taken in as input data.  The other, non-fatal health outcomes are monetized using a separate set of per-incident dollar values (`Health Outcome Valuation`), also taken in as input data; these are multiplied by the avoided incidents of each outcome and summed.  (The per-incident value table assigns zero to the two mortality outcomes, "Premature mortality" and "Infant mortality", which are valued through the VSL path instead, avoiding double-counting.)  In the U.S. input data, the value of a statistical life is EPA's 2006 value, converted to 2012 dollars with the CPI-U (about 8.43 million 2012 dollars per life).  Premature mortality typically represents the large majority of the total monetized benefit, because of the high value assigned to avoided deaths relative to the per-incident values for non-fatal outcomes.

<!-- TODO: P1 item 25: in the U.S. input data the Value of a Statistical Life ('VoaSL') is a 2006 value moved only by inflation, while the per-incident values are from a later source at 2028 incomes; the review recommends updating VoaSL. The value is still the 2006 EPA value on 9858f25e (only the CPI conversion changed) — U.S. data note changes if it is updated -->
<!-- TODO: P1 N40: in the U.S. input data the 'Premature mortality' incidence already includes infant deaths, and the model also has an infant mortality row, so infant deaths are slightly double counted (about 0.1% of electricity PM2.5 mortality) — data note changes if fixed -->

![monetized avoided premature mortality](/img/additional-outputs-MonetizedBenefits.png)

Additionally, the EPS provides an estimated demographic breakdown of premature mortality incidents, where input data are available.  We take in input data from `FoCaAPMbDT Fraction of Child and Adult Premature Mortality by Demographic Trait`, which gives the demographic shares of premature deaths by sector and pollutant, and apply these shares to the avoided deaths from each sector's emissions of each pollutant to allocate them to specific demographic traits.  For the U.S. model, the relevant traits are sex, race, and Hispanic or Latino status.  The main complexity of this process occurs not within Vensim but within the Excel files for the demographic input variables (which draw from results from air quality and public health models).  The sources and methods are carefully documented and explained within that file - simply [download the model](download) and review the file for more details.

The demographic breakdown is further split into infant premature mortality and child-and-adult premature mortality. Infant mortality is calculated using a separate input, `FoIPMbDT Fraction of Infant Premature Mortality by Demographic Trait`, giving the demographic shares of infant deaths attributable to each sector's emissions of each pollutant, while child-and-adult mortality uses `FoCaAPMbDT` as described above. This split lets users compare relative outcomes for infants versus the broader child-and-adult population within each demographic group.

![avoided premature mortality by demographic trait](/img/additional-outputs-AvoidedDeathsDemographics.png)

So that we can display demographic mortality results as percentage changes (which is helpful for making comparisons between demographic groups), we calculate the number of deaths by demographic trait in the policy case by subtracting avoided deaths from BAU deaths (never going below zero). For child and adult deaths, the BAU deaths are the input data variable 'BDbDT BAU Child and Adult Deaths by Demographic Trait', and the policy-case result is 'Child and Adult Deaths by Demographic Trait'. We compare policy-case deaths to BAU deaths to find 'Percent Change in Child and Adult Deaths by Demographic Trait', and we compare the totals across the sex categories to find 'Percent Change in Child and Adult Deaths'. Infant deaths are handled the same way, using 'BDbDT BAU Infant Deaths by Demographic Trait', 'Infant Deaths by Demographic Trait', 'Percent Change in Infant Deaths by Demographic Trait' and 'Percent Change in Infant Deaths'.

In the U.S. input data, both BAU death series come from U.S. Census Bureau population projections (2017 and 2023 series, Table 3): deaths at ages 1 and over for child and adult deaths, and deaths at age 0 for infant deaths.

## Avoided Climate Damages

The model also estimates monetized social benefits from avoided climate damages.  We take the difference in CO<sub>2</sub>e emissions between the BAU and policy cases, and we multiply it by the `Social Cost of Carbon`, a projection of the value to society in avoiding a given quantity of CO<sub>2</sub>e emissions.  In the U.S. input data, it is EPA's 2023 estimate (annual values at a 2.0 percent near-term discount rate), converted from 2020 to 2012 dollars.  The structure is shown below:

![monetized benefits from avoided climate damages](/img/additional-outputs-CarbonBenefits.png)

## Total Monetized Social Benefit

Finally, we sum the changes in monetized public health impacts (from particulates) and monetized climate damages to obtain a total social benefits from emissions reduction, when represented in economic terms (rather than negative outcomes avoided).  We also calculate the social benefit per unit emissions abatement caused by the policy package.  The structure is shown below:

![total social benefits of emissions reductions](/img/additional-outputs-TotSocialBenefits.png)

## Energy-Related Emissions

Some users might want to know the amount of emissions from the production of energy (in any form, such as heat, electricity, light, or force).  All emissions in the Energy Policy Simulator (EPS) are "energy-related" except industrial sector process emissions and anthropogenic LULUCF emissions.  We include the effects of carbon sequestration conducted by the electricity and industry sectors, which effectively reduces these sectors' net CO<sub>2</sub> emissions, so the total energy-related emissions reported here do not include CO<sub>2</sub> sequestered by these sectors.  In contrast, for the geoengineering sector, we do not subtract captured CO<sub>2</sub> (i.e., from direct air capture; DAC) from total energy-related emissions.  (We only include emissions from energy used to power geoengineering processes.)  In the geoengineering sector, the CO<sub>2</sub> removal is the product/purpose and these negative emissions are not considered *energy-related*.

We calculate energy-related emissions for both the BAU and policy cases ('BAU Total Energy Related Emissions' and 'Total Energy Related Emissions').  From "Total Pollutant Emissions," we subtract anthropogenic LULUCF emissions and Industry sector process emissions.  For geoengineering, we take the total emissions excluding captured CO<sub>2</sub>, which also leaves out the CO<sub>2</sub> removed through cement carbonation when the control setting 'BICCUiT Boolean Include Cement Carbonation Uptake in Totals' is on (see [Geoengineering](geoengineering)).  We then convert this to CO<sub>2</sub>e using the user-specified GWP factor.  A screenshot of the structure for the policy case is shown below:

![energy-related emissions excluding leakage](/img/additional-outputs-EnergyRelatedEmis.png)

## Miscellaneous Additional Outputs

This section contains a variety of outputs that may be of use for scenario analysis.  These outputs need little calculation structure (or in some cases, they are simply shadow variables from elsewhere), so they do not merit their own sections on the "Additional Outputs" sheet.

Electricity capacity divided up by type (coal, wind, etc.) but not by plant quality level is provided here.  Similarly, we provide electricity generation (i.e. output) by type but grouped across quality levels:

![electricity capacity and generation by type](/img/additional-outputs-ElecByType.png)

We total up the amount of primary energy from non-fossil sources ('Non Fossil Primary Energy': nuclear, hydro, wind, solar, biomass and geothermal), and we also express this as a share of total primary energy ('Proportion of Primary Energy from Non Fossil Sources').  The denominator is the sum of 'Total Primary Energy Use' over all fuels.  Energy carriers and refined products are zero in that variable, so the sum counts each unit of primary energy once.  Municipal solid waste is counted as a fossil source in this share.  <!-- TODO: staff to decide whether municipal solid waste should count as non-fossil; the commit that fixed the denominator left it as a design choice -->

![non-fossil primary energy](/img/additional-outputs-PrimaryEnergy.png)

We also report the fuel use for each fuel-using sector (transportation, electricity, buildings, industry, and district heat) by fuel:

![fuel use by sector](/img/additional-outputs-SectoralFuelUse.png)

We also calculate the change in net electricity imports, which is used in one output graph.

![change in net electricity imports](/img/additional-outputs-CngNetElecImports.png)

Finally, we calculate the change in battery storage capacity relative to the BAU, which is used in one output graph. Battery storage tracking is split between standalone grid batteries (excluding hybrid) and hybrid grid battery storage, with both quantities reported in MW and MWh.

![change in battery storage capacity](/img/additional-outputs-BatteryCapacity.png)

Lastly, we calculate per-household energy-expenditure outputs in this section, including the total change in average household energy expenditures across all sectors ('Total Change in Average Household Energy Expenditures'), the change in average household building energy expenditures (by building fuel), and the change in average household transportation energy expenditures (by transportation fuel). These are computed by dividing the change in energy expenditures of the "labor and consumers" cash flow entity by the number of households ('NoH Number of Households', read in as input data), giving a per-household figure in dollars per household that is useful for comparing policy effects on average household energy bills. The all-sector figure is also calculated on the [Cross-Sector Totals](cross-sector-totals) sheet as 'Change in Energy Spending per Household', which is the variable the web application graph uses.

![change household energy expenditures](/img/additional-outputs-householdexpenditures.png)

---
*This page was last updated in version 5.0.0.*
