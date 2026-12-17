---
title: Input-Output Model
---

## I/O Model Capabilities

The Energy Policy Simulator (EPS) calculates the direct (first-order) cash flow effects of the policy package: namely, which entities spend more or less money and which entities receive more or less money, due to changes in prices or quantity of fuel, equipment, or labor purchased, or taxes and subsidies.  This gives a user a sense of the direct "costs" or "savings" of a policy package.  It cannot, by itself, produce outputs such as the change in GDP, jobs (employment), or employee compensation, as those metrics strongly depend on how the recipients of first-order cash flow changes use those dollars (or how they make up the shortfall if their cash flow is reduced).

A macroeconomic input-output (I/O) model is a fully integrated component of the EPS.  The I/O model estimates a modeled policy package's impacts on:
- GDP (total, and value added disaggregated by industry)
- Jobs (total, and disaggregated by industry)
- Employee Compensation (total, average compensation per employee, disaggregated by industry, and disaggregated by union vs. non-union jobs)
- All of the outputs above can also be disaggregated by direct, indirect, and induced impacts.  These terms are explained below.

The EPS captures how money is re-spent (by government, by households, and by each industry), capturing indirect and induced economic activity caused by the policy package.  Feedback loops from the I/O model into the energy-demanding sectors (freight transportation and Industry) allow the EPS to calculate the energy use and emissions associated with indirect and induced economic activity.  See the [Macroeconomic Feedbacks](macro-feedbacks) page.  A labor market offset limits the net change in jobs, value added, and employee compensation when a policy moves the unemployment rate away from its business-as-usual path (see the Labor Market Offset section below).

A set of Government Revenue Accounting (GRA) levers allows the user to adjust the way in which government accounts for changes in its revenue (i.e. how it spends additional revenue, or how it makes up for drops in revenue).  There are five mechanisms government may use:
- changes in regular spending
- changes in deficit spending
- changes in household taxes (including climate dividend payments)
- changes in payroll taxes
- changes in corporate income taxes

The extent to which government employs each of these strategies can be customized, allowing for any combination of these modes.  Additionally, these levers can be set to different values for every tax and subsidy policy in the EPS, as well as how government accounts for changes in interest on the national debt, and how government accounts for other changes in its cash flows (e.g. not driven by tax or subsidy policies, such as government buying electricity instead of gas to heat government buildings if those buildings are electrified).

This powerful set of tools allows for simulation of complicated policy packages; for example, a revenue-neutral carbon tax that is 50% rebated to households as a climate dividend and 50% used to offset payroll taxes, enacted alongside a subsidy for electric vehicles that is 75% funded through increased deficit spending and 25% funded through a reduction in spending on other government programs.

## Economic Categories and Data

The I/O model breaks the economy down into [International Standard Industrial Classification (ISIC) codes (Rev. 4)](https://unstats.un.org/unsd/publication/seriesM/seriesm_4rev4e.pdf), a classification system for economic activity developed and maintained by the United Nations Statistics Division.  Input-output tables specify which ISIC codes (e.g. industries) supply the inputs for each other industry, and which entities buy the outputs of each industry.  Other tables, also divided up by ISIC code, specify the total jobs, value added, employee compensation, and economic output of each ISIC code.  The `ISIC Code` subscript has 52 elements, and every I/O input file must list its rows and columns in that order, because Vensim reads the files by position.  For every region, the I/O source data are reformatted to fit these 52 categories.  Where a source lists a broader industry than the EPS uses, the data are divided between the EPS codes using a more detailed source for the region.

In the U.S. EPS input data, the input-output table ('TIOT Total Input Output Table') is built from the [OECD Input-Output Tables](https://www.oecd.org/en/data/datasets/input-output-tables.html) (the 2022 table for the United States, which lists 50 industries).  The OECD publishes these tables for over 60 countries and regions, so they are a starting point for many other regions.  For some regions, we source data from [EXIOBASE](https://www.exiobase.eu/index.php/about-exiobase), a global, multi-region supply-use and input-output database [publicly available](https://zenodo.org/records/2654460) on Zenodo.  Two OECD industries are each split into two EPS codes using the 2017 benchmark use table from the U.S. [Bureau of Economic Analysis](https://www.bea.gov/industry/input-output-accounts-data) (BEA): other non-metallic minerals into glass (ISIC 231) and cement and other non-metallic minerals (ISIC 239), and utilities into electricity generation and distribution (ISIC 351) and energy pipelines and gas processing (ISIC 352T353).  Output, value added, employee compensation, and employment by ISIC code come from BEA ([gross output by industry](https://apps.bea.gov/histdata/index.cfm) and [components of value added by industry](https://apps.bea.gov/iTable/?isuri=1&reqid=151&step=1)) and from the U.S. Bureau of Labor Statistics ([Current Employment Statistics](https://www.bls.gov/ces/data/employment-and-earnings/2024/table1a_2024)), with industries that span several EPS codes split using BEA shares.  The unemployment rate with no new policies ('BUR BAU Unemployment Rate') comes from the [Annual Energy Outlook](https://www.eia.gov/outlooks/aeo/tables_ref.php) projections (Table 20, Macroeconomic Indicators: AEO 2026 from 2025 onward and AEO 2025 for 2024).  The trends in jobs per unit of output and pay per job are described under Trends in Jobs per Unit Output and Pay per Job below.  For citations to specific tables, [download the EPS](download) and look at the first tab of the Excel file for the variable in which you are interested.

The OECD's input-output tables list 50 industries, which is generally sufficient for the EPS.  However, the OECD lacks sufficient granularity for energy-supplying industries.  Therefore, the EPS tracks energy supply physically and calculates impacts for five fossil fuel and energy utility ISIC codes: coal mining (05), oil and gas extraction (06), coke and refined petroleum (19), electricity generation and distribution (351), and energy pipelines and gas processing (352T353).  Similarly, the EPS uses its more sophisticated [fuel import and fuel export calculations](fuels) to determine the cash flows associated with fuel imports and exports, instead of using the trade data in the OECD table.  The input 'FoPTaFbIC Fractions of Products That are Fuels by ISIC Code' gives the share of each ISIC code's output that is fuel.  In the U.S. input data it is 1 for ISIC 05, 06, 351, and 352T353, less than 1 for ISIC 19, and smaller for ISIC 02 (where biomass is mapped) and ISIC 07 (where nuclear fuel is mapped).  The fuel share of an ISIC code is handled with the energy-based method described below, and the non-fuel share is handled with the dollar-based method used for every other industry.  The more sophisticated handling of energy products and energy industries is the main reason that non-energy industries and energy industries are treated differently on each EPS sector's "Cash Flow" sheet in Vensim, as well as on the [Cross-Sector Totals](cross-sector-totals) sheet.  Several other ISIC codes are broken apart where we need more granularity in the EPS.  For example, we break ISIC 24 - "manufacture of basic metals" - into separate ISIC codes for iron and steel and for other metals.  This allows us to treat the iron and steel industry, which is particularly energy-intensive and has unique process emissions and emissions reductions technologies, separately from other metals.  Mining is split into coal, oil and gas, metal ores, other mining, and mining support services; agriculture, forestry, and fishing are separate; ships and boats are separate from other transport equipment; transportation is split into land, water, air, warehousing, and postal services; and professional and technical activities are separate from administrative and support services.  A list of the industries broken out by ISIC code is available below.  Listed alongside each is the "aggregated category" under which the EPS web tool reports financial outputs for user friendliness -- 52 lines on a graph would be less convenient than the three aggregated categories: fossil and energy utilities, manufacturing and construction, and other.

| ISIC Division/Group | Description | Aggregated Category |
|---|---|---|
| ISIC 01 | Agriculture and hunting | Other |
| ISIC 02 | Forestry and logging | Other |
| ISIC 03 | Fishing and aquaculture | Other |
| ISIC 05 | Coal mining | Fossil and energy utilities |
| ISIC 06 | Oil and gas extraction | Fossil and energy utilities |
| ISIC 07 | Mining of metal ores | Other |
| ISIC 08 | Other mining and quarrying | Other |
| ISIC 09 | Mining support service activities | Other |
| ISIC 10T12 | Food products, beverages, and tobacco | Manufacturing and construction |
| ISIC 13T15 | Textiles, wearing apparel, leather, and related products | Manufacturing and construction |
| ISIC 16 | Wood and products of wood and cork (except furniture) | Manufacturing and construction |
| ISIC 17T18 | Paper products and printing | Manufacturing and construction |
| ISIC 19 | Coke and refined petroleum products | Fossil and energy utilities |
| ISIC 20 | Chemicals | Manufacturing and construction |
| ISIC 21 | Pharmaceuticals | Manufacturing and construction |
| ISIC 22 | Rubber and plastics products | Manufacturing and construction |
| ISIC 231 | Glass | Manufacturing and construction |
| ISIC 239 | Cement and other non-metallic minerals | Manufacturing and construction |
| ISIC 241 | Iron and steel | Manufacturing and construction |
| ISIC 242 | Other metals | Manufacturing and construction |
| ISIC 25 | Fabricated metal products, except machinery and equipment | Manufacturing and construction |
| ISIC 26 | Computer, electronic, and optical products | Manufacturing and construction |
| ISIC 27 | Electrical equipment | Manufacturing and construction |
| ISIC 28 | Machinery and equipment n.e.c. | Manufacturing and construction |
| ISIC 29 | Motor vehicles, trailers, and semi-trailers | Manufacturing and construction |
| ISIC 301 | Building of ships and boats | Manufacturing and construction |
| ISIC 302T309 | Other transport equipment (aerospace, rail, military vehicles, motorcycles, and bicycles) | Manufacturing and construction |
| ISIC 31T33 | Other manufacturing; repair and installation of machinery and equipment | Manufacturing and construction |
| ISIC 351 | Electricity generation and distribution | Fossil and energy utilities |
| ISIC 352T353 | Energy pipelines and gas processing | Fossil and energy utilities |
| ISIC 36T39 | Water and waste | Other |
| ISIC 41T43 | Construction | Manufacturing and construction |
| ISIC 45T47 | Wholesale and retail trade; repair of motor vehicles | Other |
| ISIC 49 | Land transport and transport via pipelines | Other |
| ISIC 50 | Water transport | Other |
| ISIC 51 | Air transport | Other |
| ISIC 52 | Warehousing and support activities for transportation | Other |
| ISIC 53 | Postal and courier activities | Other |
| ISIC 55T56 | Accommodation and food services | Other |
| ISIC 58T60 | Publishing, audiovisual, and broadcasting activities | Other |
| ISIC 61 | Telecommunications | Other |
| ISIC 62T63 | IT and other information services | Other |
| ISIC 64T66 | Financial and insurance activities | Other |
| ISIC 68 | Real estate activities | Other |
| ISIC 69T75 | Professional, scientific, and technical activities | Other |
| ISIC 77T82 | Administrative and support services | Other |
| ISIC 84 | Public administration and defense; compulsory social security | Other |
| ISIC 85 | Education | Other |
| ISIC 86T88 | Human health and social work | Other |
| ISIC 90T93 | Arts, entertainment, and recreation | Other |
| ISIC 94T96 | Other service activities | Other |
| ISIC 97T98 | Private households with employed persons | Other |

The 25 industry categories modeled in the [Industry and Agriculture](industry-ag-main) sector each correspond to one ISIC code ('Industry Category ISIC Code').  Five ISIC codes have no industry category: agriculture and forestry (01T03) corresponds to ISIC 01 only, other mining and quarrying (07T08) to ISIC 08 only, chemicals (20) to ISIC 20 only, and nonroad vehicles (30) to ISIC 302T309 only, so ISIC 02, 03, 07, 21, and 301 are not reached by the parts of the I/O calculations that are set by industry category: the Buy-In Region lever and price-driven import substitution do not change their domestic content shares, the material efficiency lever does not change their purchases from other industries, and the Industry sector's changes in physical production are not booked to them as revenue.

<!-- TODO: G24 (still open): the 'Industry Category ISIC Code' map omitting ISIC 02, 03, 07, 21 and 301 is flagged in the knowledge base as an unfixed bug (at least for 07 and 301); prose changes if the map is extended. -->

## Direct, Indirect, and Induced Economic Impacts

In this document, the effects of the policy package on key economic metrics (e.g. jobs, GDP, employee compensation) are sometimes described as "direct," "indirect," and "induced" impacts.  The EPS captures all three types of impacts.  It can be helpful to have an understanding of the differences between these types of impact.  Consider a hypothetical policy whose effect is to cause the auto manufacturing industry to grow (to increase its output).

- **Direct** economic impacts are those within the affected business itself, caused by the policy or project.  For example, if the policy causes the auto manufacturing industry to hire more workers, those added jobs are a direct impact of the policy.

- **Indirect** economic impacts are those within suppliers of the affected industry.  For example, if the growth of the auto industry causes the auto manufacturers to buy more steel, and steel-making companies hire more workers in response, the added jobs at steel-making companies are an indirect impact of the policy.

- **Induced** economic impacts are those caused by respending of money paid to workers or government as a result of the growth of the affected industry.  For example, the new workers at the auto- and steel-making companies will spend their wages on various items, such as restaurants and leisure travel.  The resulting job growth in the restaurant industry or in the leisure travel industry are an induced impact.  Similarly, if the growth of the auto industry increases government tax revenue (for instance, from workers' income taxes or sales taxes on the additional vehicles sold), and government spends the money on building new highways, added jobs at highway construction companies are an induced impact.

## Note on Policy Effects on Jobs When at Full Employment

As money can be respent with ever-increasing rapidity (more passes per time period), there is effectively no hard limit to how much policy may increase value added or employee compensation.  In contrast, the supply of workers is not infinite.  At times when there is non-trivial unemployment, it is fair to assume that policy effects to boost employment will draw unemployed people into the workforce (if not directly, then because the unemployed people can occupy positions vacated by workers who take the newly-created jobs).  Hence, in most situations, policy-driven job gains can be treated as additive to BAU jobs.

However, at times when the economy is at full employment (e.g. unemployment is extremely low, and the labor force participation rate is very high), jobs added by a policy may take workers from other businesses, who may in turn take workers from other businesses, etc., failing to draw more people into the workforce, due to the lack of non-employed people interested in and able to work.  Even in this situation, creating new jobs can be beneficial because it may increase overall job quality.  (If the new jobs were not more attractive than at least some existing jobs, no workers would switch to the new jobs.)  But the gain in total number of workers will be dampened.

The EPS represents this limit with a labor market offset (see the Labor Market Offset section below).  The offset lowers a policy's net job gain, or makes up part of a net job loss, according to how far the policy moves the unemployment rate from its business-as-usual path.  The direct, indirect, and induced job calculations themselves count every job that a policy's spending supports as one more employed person.

## Credit for I/O Calculation Approach

The I/O model within the EPS follows generally-accepted I/O modeling principles pioneered by Nobel Prize-winning economist [Wassily Leontief](https://en.wikipedia.org/wiki/Wassily_Leontief) and refined by others.

We gratefully acknowledge the invaluable contributions of the [American Council for an Energy-Efficient Economy](https://www.aceee.org/) (ACEEE), [Jim Barrett](https://www.barretteconomics.com/), and [Skip Laitner](https://www.linkedin.com/in/skip-laitner-746b124/) for their guidance and advice in implementing the I/O model within the EPS, and for allowing us to learn from the [DEEPER I/O model](https://www.aceee.org/files/pdf/fact-sheet/DEEPER_Methodology.pdf), originally created by Skip Laitner.

## I/O Calculation Approach

A detailed, illustrated walkthrough of the calculation approach appears below.  Note that inputs to the I/O model pertaining to the direct impacts of the user's chosen policies come from the [Cross-Sector Totals sheet](cross-sector-totals), so if you have interest in how these inputs are obtained, you may wish to review that documentation page before proceeding.

## Creating Time Series Versions of Variables

Most of the source data we use for key I/O variables is static data, meaning it is provided for one historical year.  For several of these variables, we want time series data for every year of the model run.  We therefore create time series versions of several variables ahead of the I/O calculations.  

First, we want economic output (revenue) by each ISIC code.  For this key variable, we use exogenous data for non-fuel products but endogenously calculated revenue for fuels, as we track fuel production and revenue in the [Fuels sheet](fuels) with a detailed methodology.  We take BAU fuel industry revenue by fuel from the [Fuels sheet](fuels), net of taxes paid, and map it to the relevant ISIC codes for each fuel type.  Revenue from domestic sales is multiplied by the BAU domestic content share of consumption, because only the domestically produced share of what is consumed in the region is revenue for local producers.  Export revenue is not reduced by the domestic content share, since exports are produced domestically, but it is limited to the share of exports that the region's own production can supply (the ratio of production to exports in the first model year), so that regions that re-export fuel do not receive revenue for production they do not have.  For electricity and hydrogen, 'Export Backing Share by Fuel' is 1.  Hydrogen exports are always produced in the region, because the model calculates hydrogen production as consumption less imports plus exports.

![domestic energy revenue](/img/io-model-DomEnergyRev.png)

For non-fuel products, we have that data for a historical year in variable 'BObIC BAU Output by ISIC Code.'  We also provide input data for 'BPCiObIC BAU Percent Change in Output by ISIC Code,' which can use projections of output or extrapolate historical data.  We multiply these values to find the BAU output for every year.  The input 'SYObIC Start Year Output by ISIC Code' holds output for the year before the first simulated year.  It is the first value of the lagged BAU output ('BAU Last Year Output by ISIC Code').  

![non-fuel output by year](/img/io-model-NonfuelOutput.png)

Next, we sum up the output for each ISIC code, using the exogenous calculation for all non-fuel products and the endogenous calculation for all fuel products (using the variable 'FoPTaFbIC Fractions of Products That are Fuels by ISIC Code' to determine the share of each ISIC code that is fuel).  The time-series versions of the other I/O variables below use the exogenous percent change in output for non-fuel products, so that fuel price movements do not change employment, value added, or spending patterns when physical activity is unchanged. 

![output by year](/img/io-model-OutputByYear.png)

We now need to create time series versions of several other I/O variables.  For employment and employee compensation, we use changes in physical energy production and imports from the [Fuels sheet](fuels) to estimate changes for the fuel share of energy products ('Percent Change in BAU Energy Production and Imports vs Initial Year by ISIC Code').  For the non-fuel share, we use the exogenous 'BPCiObIC BAU Percent Change in Output by ISIC Code,' since non-energy products are heterogeneous and are presently only tracked in financial terms, not as physical quantities of goods.  Both are then multiplied by the trends in jobs per unit of output and in pay per job described below.

<!-- TODO: screenshot may need replacement — the view now multiplies BAU employment and compensation by 'BPCiJpUObIC' and 'BPCiCpEbIC' as well as the output growth terms -->
![employment and employee compensation by year](/img/io-model-EmployByYear.png)
<!-- SCREENSHOT NEEDED: View "Input-Output Model" in EPS.mdl 5.0.0, showing 'BPCiJpUObIC BAU Percent Change in Jobs per Unit Output by ISIC Code', 'BPCiCpEbIC BAU Percent Change in Compensation per Employee by ISIC Code', 'BAU Employment by ISIC Code by Year', 'BAU Employee Compensation by ISIC Code by Year'. Suggested filename: io-model-JobsAndPayTrends.png -->

### Trends in Jobs per Unit Output and Pay per Job

Without a further adjustment, BAU jobs and employee compensation would grow in step with output, so jobs per dollar of output and pay per job would stay at their base-year values for the whole model run.  In practice, jobs per unit of output usually fall as labor productivity grows, and pay per job usually rises.  Two input files hold the change since the base year for each ISIC code: 'BPCiJpUObIC BAU Percent Change in Jobs per Unit Output by ISIC Code' and 'BPCiCpEbIC BAU Percent Change in Compensation per Employee by ISIC Code.'  'BAU Employment by ISIC Code by Year' is base-year employment, times one plus the growth described above, times one plus 'BPCiJpUObIC.'  'BAU Employee Compensation by ISIC Code by Year' is base-year compensation, times the same growth factor, times one plus 'BPCiJpUObIC,' times one plus 'BPCiCpEbIC.'  The jobs and compensation attached to each dollar of policy-driven output change ('Within Industry Jobs per Unit Output' and 'Within Industry Compensation per Employed Person') are calculated from these by-year variables, so they change over time too.  Labor productivity gains therefore enter the jobs attached to each dollar of policy-driven output change through 'BPCiJpUObIC' alone; policy job changes are not discounted for productivity a second time (see Calculating Change in GDP, Jobs, and Employee Compensation below).

The economy-wide totals for BAU employment and compensation come from the projections 'BEaCP BAU Number of Employees' (the number of employed people) and 'BEaCP BAU Total Employee Compensation.'  We scale the by-industry values to these totals ('BAU Domestic Employment by ISIC Code' and 'BAU Domestic Employee Compensation by ISIC Code').  The scaled values are used where the BAU level of jobs or pay matters: percent changes in jobs by union status and by demographic trait, and compensation per employee.  In the U.S. EPS input data, the number of employed people is the Census Bureau's projected population in five age groups (16-19, 20-24, 25-54, 55-64, and 65 and over) times each group's employed share of the population from the Current Population Survey, averaged over 2023 to 2025 and held constant (about 164.7 million people in 2025 and 174.8 million in 2050).  Working by age group keeps the total from counting children as workers, and lets employment grow more slowly than the population as the population ages.  Total employee compensation starts from the BEA total for the base year and grows with the number of employed people and with the average yearly change in inflation-adjusted compensation per hour worked since 2004 (from the Bureau of Labor Statistics' [Employer Costs for Employee Compensation](https://www.bls.gov/data/)).

In the U.S. EPS input data, the two trend files come from one workbook with a region selector.  For each year, the workbook compares the region's total employment projection with the employment the economy would have if every industry kept its base-year jobs per dollar of output and grew with its output.  The ratio is the economy-wide change in jobs per dollar of output.  Pay per job is fitted to the total compensation projection the same way.  For the United States this gives jobs per dollar of output falling about 1.4% a year and pay per job rising about 0.6% a year.  For the United States, each industry also gets its own jobs rate from the [Bureau of Labor Statistics Employment Projections](https://www.bls.gov/emp/data/industry-out-and-emp.htm) for 2025 and 2035 (jobs divided by real output, summed into the EPS industries).  The workbook keeps half of each industry's difference from the average rate, keeps it in full through 2035, and fades it out in a straight line by 2050.  One economy-wide adjustment per year then keeps total U.S. employment and compensation on the BEaCP projections.  Pay per job uses one economy-wide rate in every region.  Regions whose employment and output inputs are not yet their own are set to zero change, which leaves jobs per dollar of output and pay per job at their base-year values.  For a region that lacks employment projections but has labor productivity growth rates by industry, the workbook has a 'Labor productivity only' method: jobs per dollar of output in each industry fall each year by that industry's labor productivity growth rate, and pay per job does not change.  The workbook holds example rates for this method, taken from [OECD productivity statistics](https://stats.oecd.org/) by broad sector group; the U.S. does not use them.


For Value Added and Government and Household Expenditures, we scale these variables by the exogenous percent change in output ('BPCiObIC BAU Percent Change in Output by ISIC Code'); for value added, the fuel share of each energy ISIC code is instead scaled by the change in physical energy production and imports.  Note that the government and household spending variables are only used to determine the proportion of spending going to each ISIC code.  Therefore, the time series projection here is meant simply to reflect how growth or shrinkage in one ISIC code relative to another is reflected in changes in government and household spending.  It does not matter whether these variables contain accurate absolute amounts spent, as they are not used for that purpose.

![value added and government and household expenditures by year](/img/io-model-IOInputsbyYear.png)

## Incorporating Macroeconomic Feedbacks

Government and households can respend any increase in cash they get due to the policy package (and, conversely, can reduce their spending if the policy package decreases their available cash).  Households will always change their spending, while government's response to changes in its cash flow is specified using GRA settings, discussed below.

The inputs to the I/O model already include direct changes in cash flow for government and households, such as when households spend less money on fuel and more money on vehicles due to fuel economy standards.  However, there are also indirect effects on household and on government cash flow caused by the policy package's effects on industry.  For example, if industrial output increases, industries may hire and pay more workers, which increases household cash flow.  Some of industries' increased output may go to taxes, and some of the increased employee compensation will go to individual income taxes, so increases in industrial output also lead to increases in government cash flow.  To capture these indirect effects, we use a macroeconomic feedback loop.  Here, we incorporate the results of the macroeconomic feedback loop on government and on household (i.e. "labor and consumers") cash flow, combining these effects with the direct policy-driven changes in cash flow for government and households.  There is also a control setting that can be used to disable this feedback, which is primarily for model debugging purposes and should generally not be used by model users.  See the [Macroeconomic Feedbacks page](macro-feedbacks) for more detail on the calculations behind the 'Last Year Change in Domestic Individual Income Tax Revenue by ISIC Code' and 'Last Year Change in Labor and Consumers Earnings After Income Taxes' variables shown in the screenshot below.

![incorporating macroeconomic feedbacks](/img/io-model-MacroFeedbacks.png)

## Government Revenue Allocation Settings

One of the key inputs to the I/O model is the change in cash flow for each ISIC code and each tracked cash flow entity.  (There are nine cash flow entities: government, non-energy industries, labor and consumers, foreign entities, and five energy suppliers: electricity suppliers, coal suppliers, natural gas and petroleum suppliers, biomass and biofuel suppliers, and other energy suppliers.)  These totals are calculated on the [Cross-Sector Totals sheet](cross-sector-totals), but they do not yet reflect the choices of how government will respend increases in revenues or make up for decreases in revenues.  This section of the model is where the user sets that behavior.

First, we obtain the change in government revenue due to each tax or subsidy policy in the EPS, as well as the change in interest paid on the national debt (which we calculate later in the IO model, explained below, and use with a one-timestep delay to avoid circularity errors).  We load these changes in cash flows into a single variable subscripted by `Govt Cash Flow Type`.  Currently, the following government cash flow types are broken out: 

- carbon tax revenue
- carbon tax rebates (rebates of the carbon tax to industries and for captured CO<sub>2</sub>)
- border charge revenue
- fuel tax revenue
- EV subsidy
- battery production subsidy
- elec gen subsidy (including production subsidies for existing plants and zero-emission credits)
- elec cap construction subsidy
- distributed solar subsidy
- fuel subsidy
- CCS subsidy
- indst financing support (government cost of financing support for industrial equipment)
- indst clean heat subsidy (clean heat and thermal battery investment and production credits, including cement and steel pathway investment subsidies and clean heat production credits)
- indst efficiency subsidy (efficiency and waste heat measure subsidies)
- indst proc emis subsidy (incentives for process emissions policies)
- indst clean materials support (steel, cement, and chemicals clean materials support)
- hydgn production subsidy
- national debt interest
- remainder (all other changes in government cash flow, summed)

<!-- TODO: screenshot may need replacement — the list of government cash flow types has 19 types (carbon tax rebates, border charge revenue, industry support types and the hydrogen production subsidy were added) -->
![government cash flow types](/img/io-model-GovtCashFlowTypes.png)

GRA settings are set as integer weights, from zero to 10, for each government cash flow type, for each of the five GRA mechanisms (listed in the "I/O Model Capabilities" section above).  They are set this way, rather than as percentages, so that if a user adjusts a single GRA lever, we are always able to calculate shares that add to 100% without adjusting the values of the other GRA levers for that cash flow type.

For each government cash flow type, we take the proportionate weights given to each of the five mechanisms, load them into a subscripted variable, and convert them to a percentage of each cash flow that is being handled by each mechanism.

<!-- TODO: screenshot may need replacement — the GRA weights have a row for each of the 19 government cash flow types -->
![converting GRA weights to percentages](/img/io-model-GRAWeights.png)

Next, we multiply each government cash flow type by the percentage assignments to different GRA mechanisms to divide up how government is accounting for that change in revenue.  We sum across policies, so we get the total change in revenue that needs to be handled under each of the five mechanisms.  (We apply a quantization factor at this stage to dampen rounding error, which is otherwise visible when no policies are enabled.)

![allocating government revenue changes by mechanism](/img/io-model-GovtRevByMechanism.png)

## Deficit Spending and National Debt Interest

Changes in deficit spending affect the government's budget deficit.  (If the government budget has a surplus, then these spending changes reduce or increase that surplus, but the terminology used in the EPS refers to a budget deficit.)  Changes to the budget deficit are cumulated across each year of the model run to find the cumulative change in the national debt (or surplus) as of each modeled year.  (As with other stock variables in the EPS, Vensim doesn't add inflows to the stock total until the following year, so we must separately add the current year's change in budget deficit to the stock variable to get the current year's cumulative change in the national debt.)

![cumulative change in the national debt](/img/io-model-CumCngNatDebt.png)

We use an interest rate taken from input data to calculate the change in the amount of interest the government pays on the national debt in each year.  (If the modeled region has a surplus, this is the inverse of the change in interest earned on the surplus.)

![change in interest paid on national debt](/img/io-model-NatDebtInterest.png)

We allocate the change in interest paid on the national debt to cash flow entities based on what share of government debt they hold.  The only cash flow entities that can be holders of national debt are "non-energy industries," "labor and consumers," and "foreign entities."  These cash flow assignments are delayed by one year to avoid circularity, then added to the total changes in cash flows for each entity on the [Cross-Sector Totals](cross-sector-totals) sheet.  Assignment of the non-energy industries' share to ISIC codes is also handled on that sheet.

![change in interest paid on national debt allocated to cash flow entities](/img/io-model-AllocatedNatDebtInterest.png)

## Change in Household Savings and Spending

Households do not respend all of an increase in cash flow that they receive in response to a policy package.  Households save some of the money, investing it in real assets (e.g. paying for a home), bank accounts, equities, etc.  Similarly, a reduction in household cash won't immediately reduce spending by the same amount - a household may tap into its savings to help maintain its prior level of consumption.  This is represented by the personal savings rate, the share of disposable household income that is saved or invested.  In the United States, from 2012-2019, the [average personal savings rate was 7.4%](https://fred.stlouisfed.org/series/PSAVERT).

Changes in savings do not affect industrial output in the same way as consumption.  Consumption directly leads to economic output.  Savings can make more money available to businesses, which they can invest in expanding their operations.  However, this does not necessarily lead directly to increased economic output.  It depends on prevailing economic conditions.

* In poor economic times (such as during a recession), interest rates are extremely low, and there is plenty of cheap capital available to any business that wants to invest.  Meanwhile, businesses are often looking for ways to lower their expenditures, such as by laying off workers or delaying capital equipment purchases, to survive the lean times.  A lack of capital for investment isn’t the problem.  The problem is that there isn’t enough demand for products.  So households saving money (whether buying equities, or putting money in the bank) is unlikely to simulate additional industrial production.

* In excellent economic times (during a boom), interest rates are high (at least traditionally, since one role of a central bank is to set interest rates to rein in inflation and prevent an overheated economy).  There is ample consumer demand, and businesses are investing to expand their operations.  At these times, household savings might lead to more industrial production, because it might give them access to more (or more affordable) capital with which to expand their businesses to meet existing demand.

However, there are sources of capital for businesses aside from domestic household savings.  For example, in the U.S., a large amount of investment comes from overseas, as well as from savings by U.S. businesses.  Household savings is a minor contributor to overall investment, responsible for just [6.7% of gross domestic investment from 2000-2004](https://www.stlouisfed.org/publications/regional-economist/july-2005/do-we-have-a-saving-crisis).  If sufficient capital is available from other sources, an incremental increase in domestic household investment might not boost economic output by much.

Computer models cannot predict when recessions or economic booms will happen in the coming decades.

In the EPS, we assume that policy-driven changes in household savings remain with households and do not contribute to changes in economic output.  We believe this is the most reasonable approach given the limitations on the circumstances under which incremental changes in household savings meaningfully allow industry to expand its output.

First, we total the change in household cash flow before savings, adding the value calculated on the [Cross-Sector Totals](cross-sector-totals) sheet and any cash government redirects to households via personal/household income tax rebates or climate dividends.

![change in household cash flow before savings](/img/io-model-CngHouseholdCashBeforeSavings.png)

We use the household savings rate to determine the change in household spending - i.e. all of the change in household cash flow that did not go into or come out of savings.

![change in household spending](/img/io-model-CngHouseholdSpending.png)

We calculate the change in savings in the current year, subtracting the change in spending from the change in cash flow.

![change in household savings](/img/io-model-CngHouseholdSavings.png)

We also track the cumulative change in household savings across the model run.  This cumulative figure is not used in the I/O model calculations but is available as an output of interest.

![cumulative change in household savings](/img/io-model-CumCngHouseholdSavings.png)

## Calculating Effects of Buy-In Region Policy

### Calculating In-Region Share of Outputs

One last step before calculating the change in domestic output by ISIC code is to calculate the effects of the "Buy-In Region" policy lever, which causes shifts in the amount of consumption of domestically produced goods vs. imported goods.  This policy is implemented on the [Industry and Agriculture sheet](industry-ag-main).  The calculation flow on the I/O page is broken into a few sections.  First, we calculate the domestic content share of purchases directly caused by the policy package, based on the BAU domestic content share of consumption for each ISIC code and the chosen policy settings.  For each industry category, the domestic content share rises from its BAU value toward 100% in proportion to the lever 'Fraction of Imported Industrial Outputs Shifted to In Region Suppliers.'

![direct effects of Buy-In Region policy](/img/io-model-BuyInRegionDirectEff.png)

We also add in the price-driven import substitution calculated on the [Industry and Agriculture sheet](industry-ag-main), and calculate the Change in Domestic Content Share of Consumption by ISIC Code relative to BAU.  The price-driven import substitution multiplies the share by one minus 'Percent of Purchases of Domestically Produced Goods Shifted to Purchases of Imports,' and the result is 'Domestic Content Share of Consumption by ISIC Code.'  For cement and other non-metallic minerals (ISIC 239) and for iron and steel (ISIC 241), the shift in purchases comes from the physical cement and steel modules for the part of the category each module covers ('Cement Category Import Share Shift' and 'Steel Category Import Share Shift'), and from the price signal for the rest, so the dollar flows of imports, domestic production, I/O output, and jobs follow the module (see [Industry - Cement](industry-cement) and [Industry - Steel](industry-steel)).

![change in domestic content share by ISIC code](/img/io-model-CngDomContentShr.png)

### Calculating the In-Region Leontief Inverse Matrix

A key input for the I/O model is a Leontief inverse matrix, which provides coefficients to represent the interconnectedness of each ISIC code.  This is further explained in the Calculating Jobs and Value Added Requirements per Unit Output section of the I/O documentation below.  The EPS calculates the matrix inside Vensim, in every year, from the input-output table.  It has to, because the Buy-In Region lever and price-driven import substitution change how much of each industry's output is supplied domestically, and the material efficiency lever changes how much each industry buys from other industries.  To understand this step, it is crucial to understand what a Leontief inverse matrix is.  A screenshot of the upper left portion of the OECD's domestic Leontief inverse matrix file for the United States (showing the first six ISIC code categories, in the OECD's own layout) appears below.  Please refer to it while reading the following explanation.

<!-- TODO: screenshot may need replacement — the picture shows an OECD file with the OECD's own industry list, not the EPS's 52 ISIC codes; the explanation of how to read the matrix is unchanged -->
![OECD Domestic Leontief Inverse Matrix screenshot](/img/io-model-DomesticLeontiefInvMatrix.png)

A Leontief Inverse Matrix provides a set of multipliers that illustrate how spending by each ISIC code in the economy affects each other ISIC code, as well as how it affects itself, after all respending effects are accounted for.  (Recall that each ISIC code contains many businesses, which may produce different products, so long as those products fall within the same ISIC code.)  The same industries appear in the rows and the columns (i.e. the matrix is square).

If a policy intervention increases (or decreases) the jobs, value added, or employee compensation of an ISIC code in a row by 1 unit, the resulting effect on all industries is shown in each column of that row.  The initial 1 unit is included for the industry in the current row, and then indirect effects account for the values in all other columns, as well as the amount exceeding 1 in that industry's own column.

For example, the "Agriculture" row in the table above has a 1.18 value in the "Agriculture" column (cell C9).  This means that if policies directly generate 100 jobs in agriculture, the ultimate effect will be to generate 118 agricultural jobs, because 18 more jobs are needed to supply the inputs for the 100 new agricultural jobs (such as growing feed crops for animals).  In the "Agriculture" row, the "Mining and extraction of energy producing products" column (cell D9) has an extremely low value (0.001) because the mining industry does not buy agricultural products, so inputs from agriculture are not needed for the mining industry to generate value.  In contrast, the column for the "Food products, beverages, and tobacco" industry (cell G9) has a value of 0.288, which is a very high multiplier.  This is because the agriculture industry is a very important supplier to the food, beverage, and tobacco industry, so growth of agriculture tends to accompany growth in the food and beverage industry.

If you read down a column, you see the amount of input from the industry in each row needed to produce 1 unit of value for the industry in the column.  For example, in the row for "Mining and extraction of energy producing products," the column for "Agriculture" (cell C10) has a value of 0.02, which is 20 times higher than the value in the agriculture row for the mining industry (cell D9).  This is because energy is an input to agriculture, so roughly 2 energy extraction jobs are needed to supply every 100 agriculture jobs.

If you multiply a one-dimensional "demand matrix" (a vector) of values by the Leontief Inverse Matrix, you obtain the amount of output from each industry required to meet that demand.  For example, if there is an external demand for $1000 worth of value from every industry, the Leontief Inverse Matrix multiplied by a vector with $1000 for each industry would provide the change in output produced by each industry to meet that demand.  The change in external demand (output) can be the result of a policy package, as calculated earlier.

The model only calculates the policy-induced change in domestic jobs, GDP, and employee compensation, not the global changes, meaning we want to use a Leontief inverse matrix that only captures domestic production (and filters out purchases of imported goods).  We start from 'TIOT Total Input Output Table,' the input-output table expressed as technical coefficients: each entry is the amount of input from the supplying ISIC code (the source, in the rows) that the buying ISIC code (the target, in the columns) needs per dollar of its own output.  We multiply each row by the domestic content share of consumption of the source ISIC code ('Domestic Content Share of Consumption by ISIC Code,' which includes the effects of the Buy-In Region lever and of price-driven import substitution for the ISIC codes that have an industry category; the other ISIC codes keep their BAU share) to obtain 'Domestic Input Output Table.'  Because the share applies to a supplying industry's whole row, a change in the share changes the matrix for every buyer of that industry's output.  The material efficiency lever then scales each entry down ('Domestic Input Output Table after Material Efficiency'; see Material Efficiency in Intermediate Inputs below).  We subtract this table from the identity matrix ('DIOT Minus A Matrix') and invert the result with Vensim's matrix inversion function.  The result is 'Calculated Domestic Leontief Inverse Matrix.'  Because the domestic content share changes with the policy settings, the matrix is calculated again in every year.  The model forms the same matrix on the total (domestic plus imported) basis ('TIOT Minus A Matrix'), but nothing uses it.  The workbook for the U.S. table documents a check of the inverse of the table against the inverse that the OECD publishes for its 2022 table; the two agree to about five millionths.

<!-- TODO: screenshot may need replacement — the Input-Output Model view now shows the table, the domestic table after material efficiency, 'DIOT Minus A Matrix' and 'Calculated Domestic Leontief Inverse Matrix'; it no longer blends two input matrices -->
![calculated in-region Leontief Inverse Matrix](/img/io-model-InRegionLeontiefInvMatrix.png)

### Effects of Buy In-Region Policy on BAU Output

The Buy In-Region policy shifts not only the changes in output caused by other policies from foreign to domestic suppliers.  It also shifts the BAU output from foreign to domestic suppliers.  We therefore need another small section to calculate this shift of the BAU (imported) output, shown in the screenshot below.  Note that shifting of BAU output caused by price-driven import substitution is already handled in the [Industry and Agriculture sheet](industry-ag-main), so it is not added here.

![BAU imported output shifted in-region](/img/io-model-BAUImportedOutputShifted.png)

## Material Efficiency in Intermediate Inputs

The policy lever 'Percent Reduction in Nonenergy Intermediate Inputs from Material Efficiency' (by industry category) lowers the materials that each industry category buys from other industries per unit of its own output, and the wholesale trade and freight that move those materials.  It does not lower every purchase.  (The lever is described on the [Material Efficiency, Longevity, and Re-Use](material-efficiency-longevity-reuse) page.)  A change in how much each industry buys per unit of output changes the coefficients of the input-output table, rather than any dollar flow, and the I/O model calculates changes from dollar flows (changes in demand multiplied by the inverse matrix).  A change in coefficients is invisible to that calculation, so the EPS adds the two sides of the change by hand: the output lost by the supplying industries, and the cost savings of the buying industries.  Using less material takes design and engineering work, so part of the gross saving is spent on that work.  All of these are calculated from BAU quantities, which avoids a loop in which policy-case output would drive its own change.

**The improvement by supplier and buyer.**  'Material Efficiency Improvement' has the supplying ISIC code (source) in the rows and the buying ISIC code (target) in the columns.  For a buying industry category, each source row equals the lever's setting for the year ('Percent Reduction in Nonenergy Intermediate Inputs from Material Efficiency This Year') times a scope weight for the source row ('MESWbIC Material Efficiency Scope Weight by ISIC Code').  Material suppliers have a weight of 1 and are cut in full.  In the U.S. input data these are forestry and logging (ISIC 02), mining of metal ores (07), other mining and quarrying (08), textiles and apparel (13T15), wood products (16), paper and printing (17T18), chemicals (20), rubber and plastics (22), glass (231), cement and other non-metallic minerals (239), iron and steel (241), other metals (242), and fabricated metal products (25).  Services, construction, purchased parts and finished goods (machinery, electronics, vehicles, and similar), farm products, food, and pharmaceuticals have a weight of 0 and are not cut.  Parts and finished goods are left out so that the steel inside a purchased part is cut only when the lever is also set for the industry that makes the part; cutting both would count the same steel twice.  Wholesale and retail trade (ISIC 45T47) and transport (ISIC 49 to 53, the range 'Distribution Margin Source ISIC Code') are treated differently.  In a basic-price input-output table, the markups and freight on the goods a buyer purchases are recorded as purchases from these industries, and they fall when the buyer buys fewer materials.  Each of these rows is therefore cut by the lever, times the share of the buyer's goods purchases that come from in-scope material suppliers ('Material Efficiency In Scope Share of Goods Purchases by ISIC Code,' calculated over the range 'Goods Source ISIC Code,' the goods-producing ISIC codes 01 to 31T33, energy goods included and mining support services, ISIC 09, left out), times the row's weight.  That weight is the share of the row that is markups and freight on goods rather than other purchases such as repairs or warehousing.  In the U.S. input data it is 0.87 for trade and 0.83 for transport, from the Bureau of Economic Analysis 2017 margin and use tables.  The five fossil fuel and energy utility source rows are always zero.  Industry energy purchases are modeled physically (see the [Industry and Agriculture](industry-ag-main) page), so cutting the energy rows of the table would count the same saving twice.  Buying ISIC codes that are not industry categories (most service industries, and ISIC 02, 03, 07, 21, and 301; see the industry category list above) have zero improvement.  The row for cement and other non-metallic minerals (ISIC 239) also carries the cement-content-of-concrete lever, whose physical effect is calculated by the cement module.  The material weights follow from the ISIC definitions, so they suit any region whose input-output table uses the standard ISIC codes; a region can keep the U.S. trade and freight weights or replace them with its own margin data.

**The table.**  'Total Input Output Table after Material Efficiency' and 'Domestic Input Output Table after Material Efficiency' multiply each entry by one minus the improvement and add the spending on design work described below ('Material Efficiency Implementation Coefficient').  The domestic version feeds the inverse matrix described above.

**The suppliers' lost output.**  'Change in Output due to Material Efficiency by ISIC Code' is minus the sum, over buyers, of the improvement times the table coefficient times BAU output of the buyer, plus the spending on design work received by the paid industries (described next), all times the supplier's BAU domestic content share.  It is added to 'Industry Contribution to Change in Domestic Output by ISIC Code,' so the supplying industries' jobs, value added, and supply chain effects fall.  It also becomes a percent change in production for the supplying industry category ('Percent Change in Production due to Material Efficiency by Industry Category'), which enters the percent change in non-fuel domestic sales and so the physical production changes that drive industrial energy use and process emissions.  The economic accounts already book the output change directly, so that percent change is divided back out of 'Change in Nonenergy Industry Revenue due to Production Changes.'

**The buyers' savings and the cost of the design work.**  Using less material takes extra design, engineering, and testing work.  'MEICSoGS Material Efficiency Implementation Cost Share of Gross Savings' (by industry category) is the spending on that work as a share of the gross saving, and 'MEISSbIC Material Efficiency Implementation Spending Split by ISIC Code' says which industries are paid.  'Material Efficiency Gross Intermediate Cost Savings Share by ISIC Code' is the sum, over suppliers, of the improvement times the table coefficient: the share of the buying industry's output that it no longer spends on inputs.  The spending share ('Material Efficiency Implementation Spending Share by ISIC Code') is the cost share times the gross saving, leaving out the part of the saving that comes from the cement-content lever, whose substitute materials carry their own cost.  'Material Efficiency Intermediate Cost Savings Share by ISIC Code' is the gross share minus the spending share.  Multiplied by BAU output, it gives 'Direct Production Cost Savings due to Material Efficiency by Industry Category,' which reduces industry expenditures on the [Industry - Cash Flow](industry-ag-cash) sheet.  The spending itself ('Material Efficiency Implementation Spending by Industry Category,' the spending share times BAU output) is split among the paid industries and added to their output in 'Change in Output due to Material Efficiency by ISIC Code.'  It is also added to both input-output tables after material efficiency as a purchase, so that it draws on the paid industries' own supply chains.  Material suppliers lose the full gross sales either way.  The buying industry passes the net saving on to its customers as lower prices, in the share set by 'SoCiIEPTtB Share of Change in Industry Expenses Passed Through to Buyers' (1, the whole saving, for every industry in the U.S. input data).  In the U.S. input data, the cost share is 0.5 for every industry, from the McKinsey Global Institute's 2011 resource cost curve (the investor's view, for steel users), and all of the spending goes to professional, scientific, and technical activities (ISIC 69T75), where ISIC places design and engineering work.  The workbook collects ten sources.  The published costs convert to shares from about 0.02 for small cuts in existing plants to about 1.8 for deep changes to individual parts, and the workbook notes that deeper cuts cost more: 0.5 suits lever settings around 0.1, and a value nearer 1 fits much higher settings better.

**Jobs and value added.**  When a buying industry passes its savings on, each dollar of its output buys the same goods for fewer dollars.  'Material Efficiency Price Index by ISIC Code' is one minus the sum of the savings share and the remanufacturing savings share ('Remanufacturing Intermediate Cost Savings Share by ISIC Code'), times the pass-through share.  Jobs per unit output and value added per unit output ('Within Industry Jobs per Unit Output' and 'Within Industry Value Added per Unit Output') are divided by this index, so a dollar of output that is lower in price carries the same jobs and value added.  Pay per job is not divided by it, because pay is per job, not per dollar of output.  Passing the saving on does not change the buying industry's own jobs or value added: its revenue falls by the same amount as its costs, and that price cut is taken out of its contribution to output (see [Industry Contribution to Change in Industrial Output](#industry-contribution-to-change-in-industrial-output)).  With less than full pass-through, the margin the industry keeps adds to its value added per unit, a second-order effect the index does not capture.
<!-- SCREENSHOT NEEDED: View "Input-Output Model" in EPS.mdl 5.0.0, showing 'Material Efficiency Improvement', 'MESWbIC Material Efficiency Scope Weight by ISIC Code', 'Material Efficiency In Scope Share of Goods Purchases by ISIC Code', 'Material Efficiency Implementation Spending Share by ISIC Code', 'Material Efficiency Implementation Coefficient', 'Total Input Output Table after Material Efficiency', 'Domestic Input Output Table after Material Efficiency', 'Change in Output due to Material Efficiency by ISIC Code', 'Material Efficiency Intermediate Cost Savings Share by ISIC Code', 'Material Efficiency Price Index by ISIC Code'. Suggested filename: io-model-MaterialEfficiency.png -->

## Remanufacturing in the Input-Output Model

The [remanufacturing](remanufacturing) levers replace some purchases of new products with purchases of remanufactured ones.  The page on remanufacturing describes how the purchases, prices, imports, and savings are calculated.  The I/O model receives the result in four places.

* **Domestic production.**  'Change in Domestic Production due to Remanufacturing' is the sales of domestic remanufactured products, less the domestic new product sales that are lost, net of sales tax.  It is part of 'Domestic Production and Export Revenue Change by ISIC Code,' which is domestic output already and is not reduced by the domestic content share (see below).  Imported remanufactured products add nothing here.
* **Supplier output.**  'Change in Supplier Output due to Remanufacturing by ISIC Code' is the manufactured parts and materials that remanufacturers do not buy, taken from the manufacturing supplier industries in proportion to what the product industry buys from each, and times their domestic content share.  It is added to 'Industry Contribution to Change in Domestic Output by ISIC Code.'
* **The remanufacturer's value added and jobs.**  'Material Purchases Avoided by Remanufacturing by ISIC Code' is the money that goes to the remanufacturer's labor and margin instead of to parts.  It is added to 'Direct Change in Domestic Value Added by ISIC Code,' and to 'Direct Change in Domestic Jobs by ISIC Code' at the industry's ratio of jobs to value added.
* **Buyers' savings.**  'Direct Production Cost Savings due to Remanufacturing by Industry Category' reduces industry expenditures ('Direct Change in Expenditures by Industry Without Most Production Effects') like the material efficiency saving, is passed on to customers in the same way, and lowers the price index described above.

<!-- SCREENSHOT NEEDED: View "Input-Output Model" in EPS.mdl 5.0.0, showing 'Industry Contribution to Change in Domestic Output by ISIC Code' with its remanufacturing term, and 'Direct Change in Domestic Value Added by ISIC Code' and 'Direct Change in Domestic Jobs by ISIC Code' with 'Material Purchases Avoided by Remanufacturing by ISIC Code'. Suggested filename: io-model-Remanufacturing.png -->

## Calculating Change in Domestic Output by ISIC Code

### Government and Household Spending Contribution to Change in Industrial Output

As the next step, we calculate the policy-driven change in output for each cash flow entity and each ISIC code tracked in the EPS.  The variable `Government Revenue Change Allocated by Mechanism` contains the change in government cash flow broken down into the five GRA mechanisms, and these pieces are assigned to different entities accordingly.

Note that government and household contribution to the change in industrial output is based on the change in money available for government and households to spend - i.e. change in cash flow, not change in revenue.  (Some of the change in revenue has already been spent on products and is already included in the change in industry revenue, so we need to use the change in cash flow for government and households to avoid double-counting.)  In contrast, industry contribution will be handled using change in revenue, not change in cash flow (discussed below).

First, we calculate the impact of changes in regular government spending, which is used to account for the change in government cash flow that was assigned to regular spending via the GRA levers.  We assume these changes in cash flow increase or decrease spending on ISIC codes in proportion to how the existing government budget is spent, as defined in variable `GaHEbIC Government Expenditures by ISIC Code` and converted to a time series variable as shown above. 

![allocation of change in Government expenditures to ISIC codes](/img/io-model-GovtOutputAllocated.png)

Change in households' spending are allocated to ISIC codes in the same proportions as existing household expenditures.  The change in households' cash flow includes any cash received from the GRA "household taxes" mechanism, which includes increases and decreases in individual income taxes, as well as climate dividend payments (if any).  They do not include any change in household savings, as noted above.

![allocation of change in Household expenditures to ISIC codes](/img/io-model-HouseholdsOutputAllocated.png)

Next, we remove the "foreign content share" (the fraction of the spending on each ISIC code that is supplied by foreign entities - i.e. imports) from the both the government and household contributions.  This restricts the changes in output to those affecting domestic suppliers in each ISIC code, which helps us calculate the effects of the policies on domestic (rather than domestic + foreign) jobs, GDP, and employee compensation.

One part of industry revenue is not reduced by the foreign content share.  'Domestic Production and Export Revenue Change by ISIC Code' is, for the industry categories, the change in revenue from domestic sales (net of sales tax), including the change in sales of remanufactured and new products when remanufacturing is on ('Change in Domestic Production due to Remanufacturing'), plus the change in exports, net of any foreign border charges.  These amounts are already revenue to domestic producers, because the trade response has already moved purchases to imports, so applying the content share again would count the import share twice.  'Industry Contribution to Change in Domestic Output by ISIC Code before Shifting BAU Imported Output' therefore applies the content share to the rest of the change in global output and adds this term unreduced.  See [Industry - Trade and Border Measures](industry-trade-and-border-measures).

![limiting government and household changes via domestic content share](/img/io-model-DomesticContentShareGovHhld.png)

Finally, we sum the government and household contributions to change in output by ISIC code, because respending of these dollars will cause induced impacts on jobs, GDP, and employee compensation.  Changes in industry contributions to change in output by ISIC code are kept separate from this total, because those changes in output produce direct and indirect effects, not induced effects, and we wish to keep the effects separate because they are handled differently in macroeconomic feedback loops and so that they may be reported individually in output graphs.

![summing changes to domestic output by ISIC code](/img/io-model-SumGovtHouseholdOutputChange.png)

### Industry Contribution to Change in Industrial Output

The contribution of changes in government and household spending to industrial output was calculated based on the change in cash flow (e.g. change in revenues minus change in expenditures) for government and for households, as discussed above.  This is the money they have available to respend.  The industry contribution is calculated based on policies' impacts on industry revenue, not industry cash flow.  This is because industry's output is generally the same as its revenue, and even if it does not change its net income (because the change in expenditures on things such as input materials, wages, and taxes equals the change in revenues), industrial output has nonetheless increased, as industry is producing more/fewer goods, paying more/fewer workers and taxes, etc.  (Expenses that industry passes through to buyers, such as sales taxes, are removed from this contribution before jobs, value added, and employee compensation are calculated, as discussed below.)

To start calculating the industry contribution to change in output, we sum the changes in government revenue that were transferred to industry via the GRA levers.  Changes in payroll taxes are allocated to ISIC codes in proportion to each ISIC code's total employee compensation, while changes in corporate income taxes are allocated to ISIC codes in proportion to each ISIC code's total value added.

![government revenue change allocated to industry](/img/io-model-GovtRevToIndustry.png)

Policy-driven changes in nonenergy industries' revenues have already been assigned to ISIC codes in the various sectors elsewhere in the EPS and summed on the [Cross-Sector Totals](cross-sector-totals) sheet.  Here, we do these things:
- We add in any change in government cash flow that was reallocated to ISIC codes using the GRA settings.
- We assign changes in fuel industry revenue to their corresponding ISIC codes.  This is because in each sector's cash flow sheets, we have tracked changes in Nonenergy ISIC Code Revenue separately from energy revenue, which has a more detailed treatment on the [Fuels](fuels) sheet.  For calculating indirect (supply chain) effects, we use a version of this total in which the change in fuel industry revenue is replaced by the change in physical fuel production valued at BAU revenue per unit of production.  Fuel price changes alter revenue without altering real activity, so this keeps price effects from driving supply chain jobs and value added.  For electric utilities (ISIC 351), this term is zero, because the electricity sector's purchases of fuel, equipment, and services are already modeled explicitly.
- We subtract government transfer payments that are included in industry revenue.  Subsidy payments to industries and carbon tax rebates move cash without any production behind them, and the real spending they enable already enters the model through other terms, so 'Change in Government Transfer Payments Included in Nonenergy Industry Revenue by ISIC Code' is subtracted from industry revenue at this point.  The entity cash flow accounts keep the transfers, so the accounting checks still balance.  The government's financing support payments to lenders are not subtracted, because they replace revenue lenders would otherwise earn for the same lending service.

<!-- TODO: screenshot may need replacement — government transfer payments included in industry revenue are now subtracted at this step -->
![clean up of change in industry output to ISIC codes](/img/io-model-IndustryOutputAllocated.png)

In the buildings sector, spending on new building components, spending on retrofits, and spending on distributed solar each have their own shares by ISIC code.  Retrofit money is mostly envelope work and installation, so most of it goes to construction (ISIC 41T43), with the rest split among equipment makers, wholesale and retail trade (ISIC 45T47), and freight (ISIC 49).  Equipment prices include wholesale, retail, and freight markups, so for new equipment only the manufacturer's share goes to the equipment industry.  When owners finance retrofits and distributed solar, the lender's advance is spending by ISIC 64T66 (financial and insurance activities), and the loan repayments and the subsidies paid on those purchases are revenue to ISIC 64T66.  See the [Buildings Sector (cash flow)](buildings-sector-cash) page.

<!-- TODO: G55b (still open): the subsidies paid on building retrofits and distributed solar are revenue to ISIC 64T66 in 'Buildings Sector Change in Nonenergy Industry Revenue by ISIC Code,' but 'Change in Government Transfer Payments Included in Nonenergy Industry Revenue by ISIC Code' subtracts only the Industry sector's subsidy payments for ISIC 64T66, so the building subsidies stay in the revenue handed to the I/O model.  Prose changes if they are subtracted. -->

Next, we remove the "foreign content share" (the fraction of the spending on each ISIC code that is supplied by foreign entities - i.e. imports) from the total (as we did above for the government and household respending effects).

(The import/export code on the [Fuels](fuels) sheet is not a replacement for doing this for the fuel industries.  The fuel trade code adds revenue for fuel exports and adds expenditures for fuel imports, but we use revenues here (not cash flows), so the revenues used here still include any changes in payments to foreign fuel suppliers.  Therefore, no exception is made for fuel industries here.)

Changes in the cash flow assigned to "foreign entities" due to the policy package are assumed not to influence the extent to which foreign entities buy goods or services from the modeled region, as (1) these changes in cash flow are divided up among many foreign countries/regions and are likely to be very small next to the total size of the economies of these regions, and (2) foreign economies are likely to spend the vast majority of their cash on their own domestically-produced goods and services, and on imports from countries other than the modeled country.

<!-- TODO: screenshot may need replacement — 'Domestic Production and Export Revenue Change by ISIC Code' is now exempt from the content share in this step -->
![limiting industry changes via domestic content share](/img/io-model-DomesticContentShareIndst.png)

Expenses passed through to buyers (such as raising the price of a good by the amount of a tax levied on that good) don't increase output for employment (or employee compensation) purposes.  An industry doesn't need more workers because it is not making more products.  Therefore, we remove industry's revenue from passthrough costs from industry's contribution to output.  The same adjustment works in reverse when an industry passes a saving on as a lower price: the fall in its revenue is not a fall in output.  The same adjusted output is used for jobs, employee compensation, and value added.  For more on how passthrough costs are calculated, see the [Industry - Cash Flow](industry-ag-cash) documentation page.

![removal of passthrough costs from industry output](/img/io-model-IndustryPassthruRemoval.png)

Finally, we need to add in the effects of the Buy-In-Region policy on BAU output (this policy's effects on the change in output is already captured above), the change in output due to material efficiency (described above), and the change in supplier output due to remanufacturing ('Change in Supplier Output due to Remanufacturing by ISIC Code').  Together with the contribution before shifting BAU imported output, these make up 'Industry Contribution to Change in Domestic Output by ISIC Code.'

<!-- TODO: screenshot may need replacement — the contribution also includes 'Change in Output due to Material Efficiency by ISIC Code' and 'Change in Supplier Output due to Remanufacturing by ISIC Code' -->
![adding Buy-In-Region effects](/img/io-model-BuyInRegionContribution.png)

## Calculating Jobs and Value Added Requirements per Unit Output

We begin by taking in data on total output, jobs (employment), value added, and employee compensation for each ISIC code.  These data come from the sources described in the "Economic Categories and Data" section above.

Some details about these three metrics:

- Jobs includes all employed people working within an ISIC code, including self-employed people, such as sole proprietors.

- Value added is a metric of the amount of additional value an industry contributes to its outputs, relative to what it paid for its inputs.  For example, if a company purchases raw steel for $10 and sells an item made of steel for $15, the value added is $5.  Value added funds business operations unrelated to purchasing inputs, such as a business paying its own workers, paying taxes it owes, investing in expanding the business, and producing profit for the business owners.  The value of the inputs was already captured in the "upstream" industry that produced those inputs (and industries still farther upstream - for instance, a maker of raw steel may purchase iron ore as an input).  Value added, summed across the entire economy, is one way to calculate GDP without double-counting.  (Summing the output of all industries would obtain a result that is too high due to a large amount of double-counting.)

- Employee compensation includes not just salary, but also bonuses, employer-paid benefits, employer contributions to retirement plans, etc.

We divide jobs and value added by output to obtain "within industry" jobs and value added per unit of output that ISIC code generates.  This provides a measure of the direct (first-order) job intensity and value added intensity of each ISIC code.  These intensity or "Direct Requirements" variables will be used later to help us calculate the direct impacts of the policy package.  We also divide employee compensation by jobs to obtain compensation per employed person, which converts changes in jobs into changes in employee compensation.

Changes in product prices do not change the number of workers required to produce a product.  For energy products, a change in fuel prices can raise or lower a fuel industry's revenue without changing how much energy it produces.  Therefore, for the fossil fuel and energy utility ISIC codes, we also calculate jobs and value added per unit of energy production, dividing each year's BAU jobs and BAU value added by that year's BAU quantity of energy produced by that ISIC code.  This quantity is fuel production from the [Fuels sheet](fuels) (for ISIC 352T353, natural gas production and imports plus heat production), or electricity generation for ISIC 351.  These intensities apply to the fuel share of each ISIC code, as set by 'FoPTaFbIC Fractions of Products That are Fuels by ISIC Code,' while the non-fuel share uses the intensities per unit of output.

![within-industry job, value added, and employee compensation intensities](/img/io-model-WithinIndustryIntensities.png)

Just below on the IO Model sheet, we calculate "Direct Plus Indirect Requirements" variables. These requirements variables are used to assist in the calculation of induced impacts (because induced impacts are not typically reported broken into direct and indirect components - that is, how much of the induced activity was induced by direct spending and how much was induced by indirect spending). To do this, we must convert these direct ("within-industry") intensities into final intensities that include direct and indirect requirements. Each "within industry" intensity is multiplied by the Calculated Domestic Leontief Inverse Matrix we found above, which represents how spending by each ISIC code in the economy affects each other ISIC code. 

However, we don't want to multiply the Leontief Inverse Matrix by quantities of output change directly.  This is because we aren't interested in the final change in _output_ of each industry.  We want to know the final change in _jobs_, _value added_, and _employee compensation_ for each industry.  (The difference between output and value added was explained above.)  Therefore, we must convert the multipliers obtained from the Leontief Inverse Matrix for output to produce results for jobs, value added and industry.  Therefore, we multiply by the within-industry job and value added intensities to obtain a pair of Leontief Inverse Matrix-like variables that convert changes in output to changes in jobs and value added, rather than remaining in units of output.  These are called the "Requirements" variables, as they specify the number of jobs or amount of value added that was "required" (i.e. created) to bring about a known change in output.  Changes in employee compensation are later calculated from the changes in jobs.

<!-- TODO: screenshot may need replacement — the requirements variables now use 'Calculated Domestic Leontief Inverse Matrix', and 52 ISIC codes -->
![Requirements variables](/img/io-model-DirectIndirectRequirements.png)

To calculate "indirect" effects on jobs, GDP, and employee compensation, we need versions of the requirements variables that exclude direct impacts.  To obtain this, we calculate an alternate version of the matrix ('Calculated Leontief Inverse Matrix Excluding Direct Impacts').  We subtract the identity matrix (a matrix containing 1s along the diagonal, for matching ISIC codes, and 0s elsewhere) from the Calculated Domestic Leontief Inverse Matrix to remove the initial output unit (job or currency unit) assigned to an ISIC code.  This leaves only the multipliers across all ISIC codes that reflect the indirect activity from adding a unit of output to a given ISIC code.  We then multiply the within-industry intensities by our modified Leontief inverse matrix to obtain requirements variables that include only indirect effects.

<!-- TODO: screenshot may need replacement — the indirect requirements now use 'Calculated Leontief Inverse Matrix Excluding Direct Impacts' built from the domestic inverse -->
![indirect requirements variables](/img/io-model-IndirectRequirements.png)

## Calculating Change in GDP, Jobs, and Employee Compensation

Now that we have constructed our "requirements" variables, we can multiply the policy-driven changes in output by ISIC code (vector variables calculated earlier) by each requirements variable, to obtain the number of jobs and amount of value added that the policy package brought about in the course of creating the known change in output for each ISIC code.  The change in employee compensation is the change in jobs multiplied by compensation per employed person.

We do this separately for direct, indirect, and induced impacts, so we may report them in these categories in our final output.  Direct impacts utilize only industry contribution to change in output (e.g. direct effects of policies on industry from the various sectors, plus any changes in taxes paid by industry due to GRA levers).  These changes in output are multiplied by the direct (e.g. within-industry) requirements variables.  For the fossil fuel and energy utility ISIC codes, only the non-fuel share of direct impacts is calculated this way.  The fuel share is the change in physical energy production for that ISIC code multiplied by jobs or value added per unit of energy production, so that direct energy industry jobs and value added follow physical production rather than fuel prices.

<!-- TODO: screenshot may need replacement — direct value added adds 'Material Purchases Avoided by Remanufacturing by ISIC Code' to the total; direct jobs add the latter at the ratio of jobs to value added -->
![direct policy impacts](/img/io-model-DirectImpacts.png)

Indirect impacts also utilize industry contribution to change in output, as we are looking for the effects on the industries that supply the directly-impacted industries.  But indirect impacts use the special versions of the requirements variables calculated earlier (built from the matrix without the identity) that exclude direct effects.  Indirect impacts use the supply chain version of the industry contribution described above.  For the fossil fuel and energy utility ISIC codes, indirect impacts count only supply chain purchases by other fossil fuel and energy utility ISIC codes, since energy purchased by the rest of the economy is already part of the change in physical energy production used for direct impacts.  The fuel share of these indirect impacts is then scaled by the ratio of policy-case to BAU physical energy production for that ISIC code (using the prior year's ratio for value added).  For ISIC 02 (biomass) and ISIC 07 (nuclear fuel), the fuel revenue in the supply chain version stays in dollars, because these two codes have no physical energy index yet, so the fuel share of their output converts to jobs and value added at the intensity of the whole industry.

![indirect policy impacts](/img/io-model-IndirectImpacts.png)

Induced impacts use the contribution to output caused by changes in household spending and regular government spending (i.e. on ordinary government budget, not specifically targeted at any industry as part of a policy).  These are multiplied by the version of the requirements variables that include both direct and indirect effects, since induced impacts are traditionally not broken out into direct and indirect components.  Household and government respending on energy-producing ISIC codes is excluded from the induced calculation, since energy demand in the EPS does not respond to income and energy industry jobs and value added follow physical energy production.  The fossil fuel and energy utility ISIC codes therefore have no induced impacts, as they would arise only from respending on these excluded ISIC codes.

![induced policy impacts](/img/io-model-InducedImpacts.png)

The EPS works in inflation-adjusted currency units.  That is fine for calculating value added, as it is an amount of money.  However, jobs have been converted from money using the "within industry" job intensities per unit output (or, for the fuel share of the fossil fuel and energy utility ISIC codes, from physical energy production using job intensities per unit of energy production).  In reality, labor productivity tends to increase over time, so the same output can be produced by fewer workers.  The EPS includes this in the job intensities themselves: 'BAU Employment by ISIC Code by Year' is multiplied by one plus 'BPCiJpUObIC' (see Trends in Jobs per Unit Output and Pay per Job above), so jobs per unit of output follow the input trend (they fall over the model run in the U.S. input data).  The direct, indirect, and induced job impacts therefore need no further discount for productivity.  The variables for jobs 'after Productivity Effects' only apply a quantization factor at this stage, to ensure our outputs are an even multiple of 1 job.  Because the change in employee compensation is calculated from the change in jobs (multiplied by compensation per employed person), it reflects the same productivity trend.  The structure is essentially identical for direct, indirect, and induced job impacts, so only the version for direct impacts is pictured here.

<!-- TODO: screenshot may need replacement — the view no longer divides job changes by a labor productivity factor; the 'after Productivity Effects' variables only quantize the jobs -->
![discounting job gains by labor productivity growth rate](/img/io-model-LaborProductivityGrowth.png)

Finally, we sum the direct, indirect, and induced impacts, and the labor market offset described in the next section, to find the total impacts of the policy package on jobs, value added, and GDP.

![summing impact types](/img/io-model-SumImpactTypes.png)

We now have our predicted changes in jobs, value added, and employee compensation.  (A change in value added is the same as a change in GDP, since the sum of value added across all entities in society equals GDP.)  However, to calculate absolute values of these metrics in the policy case, we have to account for growth of jobs, GDP, and employee compensation in the BAU case, which is discussed in the Obtaining Time-Series Values section below.

## Labor Market Offset

The direct, indirect, and induced calculations count every job that a policy's spending supports as one more employed person, however few people are looking for work, and every job lost as lost for good.  When unemployment is low, new jobs draw workers from other employers instead.  The labor market offset limits job gains and losses for this reason.  It follows the labor market chain of the E3ME model (Cambridge Econometrics, E3ME Model Manual, version 9.0): when a policy lowers unemployment, pay rises; higher pay makes employers across the economy want fewer workers and draws more people into the labor force; both push unemployment back up.  The offset enters jobs, value added, employee compensation, and the GDP measure behind the industrial production feedback (see the [Macroeconomic Feedbacks](macro-feedbacks) page).  The control setting 'BELMO Boolean Enable Labor Market Offset' (0 or 1, default 1) turns it on and off.  With the setting at 0, the offset terms are zero.  With no policy, results are the same either way, because unemployment stays at its business-as-usual rate.

**Unemployment rate.**  'Unemployment Rate' is the labor force minus employment, as a share of the labor force.  It is written as the business-as-usual rate plus the effect of the changes in employment and in the labor force, so it equals the business-as-usual rate exactly when neither has changed, and it is floored at zero.  The business-as-usual rate is the input 'BUR BAU Unemployment Rate,' a time series.  'Net Change in Labor Demand' is the sum, over ISIC codes, of the direct, indirect, and induced job changes.  'Net Change in Employment' is that sum minus 'Jobs Offset Elsewhere.'  The change in the labor force is 'Percent Change in Labor Force due to Pay Response.'

**Pay.**  'Target Pay Change due to Labor Market Pressure' is minus 'LMPR Pay Response to Unemployment' times the natural logarithm of the ratio of the unemployment rate to the business-as-usual rate.  Pay therefore falls when unemployment is above its business-as-usual rate and rises when it is below, and the response grows steeply as unemployment gets low.  In the ratio, the unemployment rate is not allowed to fall below 'LMPR Minimum Unemployment Rate' (or the business-as-usual rate, if that is lower), a guard for the calculation.  'Pay Change due to Labor Market Pressure' is a stock (its rate is 'Rate of Change in Pay due to Labor Market Pressure') that moves toward the target over the adjustment time 'LMAT Labor Market Adjustment Time.'  The model never uses an adjustment time shorter than one year times one plus 'Labor Market Pay Feedback Strength,' which is the pay response times the sum of the employer and workforce responses, scaled up as unemployment falls.  A shorter time would make pay overshoot its resting point and swing from year to year.  Because a stock receives its inflow in the following year, a new job counts in full in its first year, and pay begins to respond after that.

**Effect on jobs.**  'Jobs Offset Elsewhere' is 'LMPR Employer Response to Pay' times the pay change times total BAU employment: the part of a net job gain that is lost in other industries, or, when pay falls, the part of a net job loss that is made up there.  'Percent Change in Labor Force due to Pay Response' is 'LMPR Workforce Response to Pay' times the pay change.  The offset is spread over every industry except the fossil fuel and energy utility ISIC codes, in proportion to BAU employment ('Percent Change in Nonenergy Output due to Labor Market Offset'), because energy industry jobs and value added follow physical energy delivery.  'Change in Domestic Jobs due to Labor Market Offset by ISIC Code' is that percent times BAU employment by ISIC code.  'Change in Domestic Value Added due to Labor Market Offset by ISIC Code' is the same percent times BAU value added, and 'Change in Domestic Compensation due to Labor Market Offset by ISIC Code' is the offset jobs times compensation per employed person.  Each is added to the direct, indirect, and induced terms in 'Change in Domestic Jobs after Productivity Effects by ISIC Code,' 'Change in Domestic Value Added by ISIC Code,' and 'Change in Domestic Employee Compensation by ISIC Code.'  The change in pay itself is only a signal.  It is not added to anyone's income, because the model has no prices against which to measure it.  'Output Change in Labor Demand' and 'Output Unemployment Rate' report the labor demand and the unemployment rate.

**Inputs.**  Four numbers are read from the file 'LMPR' and one from 'LMAT' (the adjustment time).  'LMPR Pay Response to Unemployment' is the percent change in pay for each 1 percent change in the unemployment rate (not percentage points), with the sign reversed.  'LMPR Employer Response to Pay' is the percent fall in the number of workers employers want for each 1 percent rise in pay.  'LMPR Workforce Response to Pay' is the percent rise in the labor force for each 1 percent rise in pay.  'LMPR Minimum Unemployment Rate' is the guard described above and must be above zero.  The LMPR workbook has a drop-down for whether the region is a country or a state or province.  A country is treated as a job market that workers cannot easily move into, so its workforce response counts only people who start working.  A state or province can also draw workers from the rest of the country, so the workbook adds the people who move in to the workforce response.  Choose the country setting for a state model if the policy is adopted across the whole country, because then no state can draw workers from the others.  The workbook's notes say that at the supplied country values a little under 60 percent of a net job gain remains once the response settles, and that the employer response has the most effect on results.  The unemployment input needs a projection to 2050 for the region; where much work is informal, a broader measure of spare labor than the headline rate keeps the job market from looking too tight.  For a state, province, or other region inside a country, the workbook for 'BUR' suggests the national forecast plus the usual difference between the region's rate and the national rate.

In the U.S. input data, 'BUR' is the unemployment rate in the Annual Energy Outlook 2026 (Table 20, Alternative Electricity and Transportation case) for 2025 onward and in the 2025 outlook for 2024, between about 4.0 and 4.5 percent through 2050.  The pay response is 0.1, from studies of how pay differs between places with different unemployment rates (Blanchflower and Oswald, 2005, *The Wage Curve Reloaded*).  The workforce response is 0.25, from meta-analyses of how many more people work when pay rises (Chetty and coauthors, 2012; the Congressional Budget Office, 2012).  The employer response is 0.5, a judgment close to the average across the studies reviewed by Lichter and coauthors (2014), whose estimate with output held fixed is 0.246; the model has no prices, so the value also stands in for the fall in sales that higher costs bring.  The minimum unemployment rate is 0.01.  The adjustment time is 5 years, a judgment based on Blanchard and Katz (1992), who find that the effect of a state job shock on unemployment fades over about five to seven years; no study measures it for a whole country.  The workbook About tabs give full citations and the reasoning.

<!-- SCREENSHOT NEEDED: View "Input-Output Model" in EPS.mdl 5.0.0, showing the labor market offset block: 'BUR BAU Unemployment Rate', 'Unemployment Rate', 'Net Change in Labor Demand', 'Jobs Offset Elsewhere', 'Net Change in Employment', 'Target Pay Change due to Labor Market Pressure', 'Pay Change due to Labor Market Pressure', 'Percent Change in Nonenergy Output due to Labor Market Offset', and the three 'due to Labor Market Offset by ISIC Code' variables. Suggested filename: io-model-LaborMarketOffset.png -->

## Obtaining Time-Series Values for Jobs, GDP, and Employee Compensation

The approach above allows us to calculate time-series data for the effects of the policy package on jobs, GDP, and employee compensation.  However, our BAU data for jobs, GDP, and employee compensation by ISIC code come from a static, historical year from the I/O input data, scaled forward by the growth indices and trends described in the Creating Time Series Versions of Variables section above.  (No public, projected future time-series data for jobs, value added, employee compensation, and output, all disaggregated by ISIC code, are available, as far as we are aware.)  We generally don't need time-series BAU quantities if we are only interested in showing policy impacts (in absolute numbers of currency units or jobs) in output graphs, without macroeconomic demand feedbacks.  However, we do need BAU quantities to obtain certain values, specifically:

- Percentage change in contribution to GDP by ISIC code, used in [macroeconomic energy service demand feedbacks](macro-feedbacks)

- Percentage change in GDP (as opposed to change in absolute dollars)

- Change in compensation per employee (the absolute changes in number of employees and amount of compensation paid isn't sufficient to find the change in average compensation per employee)

- Energy use or emissions outputs in units of intensity per unit GDP

Therefore, we must calculate our own time-series BAU values of all three key metrics.

The calculation structure we use is identical for each of the three metrics (jobs, GDP, and employee compensation), so we will only walk through one of them here.  The other two are obtained the same way (except there is no need to calculate a non-disaggregated version of policy case total jobs or EE compensation).  We will use GDP as our example.

First, we take in a future projected BAU GDP time series that is not divided up by ISIC code (e.g. we don't know each ISIC code's contribution to GDP in the BAU case).  We add the policy-driven change in GDP (summed across ISIC codes) to find the policy case GDP.

We also apportion the time-series BAU GDP using the time-series BAU value added by ISIC code (see Creating Time Series Versions of Variables above), to obtain an estimate of future GDP apportioned by ISIC code.  This is the main variable that would be improved if projected value added data disaggregated by ISIC code were available.

Finally, we add the policy-driven changes to value added by ISIC code to the BAU value added by ISIC code to find GDP, apportioned by ISIC code, in the policy case.

![calculating policy case GDP](/img/io-model-PolicyCaseGDP.png)

## Percent Changes in GDP

We calculate the policy-driven percentage change in GDP in two ways.

First, we divide up the total percentage points of change in GDP by the ISIC codes contributing to it.  This allows us to preserve the magnitude of our total change in GDP, express it as a percentage change, and apportion that percentage change to the ISIC codes that contributed to it.  Each ISIC code's contribution ('Percentage Points Contributed to Change in Gross Domestic Product by ISIC Code') is its change in value added divided by BAU GDP, so the contributions sum to the percent change in GDP.  The resulting output graph is extremely similar to the "change in GDP" output graph, but with the units of percentage points rather than currency units.  This helps to put GDP changes in context, since a model user may not intuitively know how large the projected future-year GDP for the modeled region is.

![percentage point change in GDP by ISIC code](/img/io-model-PercPointChngInGDP.png)

Second, we calculate the percentage change in the absolute size of each ISIC code's contribution to GDP.  This is a good metric for the policy-driven percent growth or shrinkage of each ISIC code.  It cannot be summed across ISIC codes to obtain overall percent change in GDP because ISIC codes have varying sizes.

![percent change in each ISIC code's contribution to GDP](/img/io-model-PercCngGDPContribByISIC.png)

## Outputs in Intensity per Unit GDP

Some countries or regions set emissions or energy use goals in terms of intensity per unit GDP rather than establishing absolute energy use or emissions targets.  We calculate three X-per-unit-GDP metrics, so we can calculate and graph performance of the policy package against these metrics.

We simply divide each of: total CO<sub>2</sub>e emissions, energy-related CO<sub>2</sub> emissions, and total primary energy use by GDP.

![outputs in terms of GDP intensity](/img/io-model-GDPIntensityOutputs.png)

## Compensation per Employee

Using the time-series values for number of jobs and for compensation by ISIC code calculated above, we calculate the change in average compensation by employee two ways: separately by ISIC code, and overall across the economy.

Calculating change in compensation per employee separately by ISIC code illustrates how policies change the compensation of the average employee within a particular ISIC code, but it fails to capture whether more or fewer workers are within that ISIC code (e.g. it fails to capture workers shifting between ISIC codes, such as workers in a low-paid industry getting jobs in a higher-paying industry, or vice versa).  Therefore, it is not a good metric of a policy package's overall benefits (or drawbacks) in terms of employee compensation.

Calculating average change in employee compensation for all workers, without disaggregating by ISIC code, is the better metric of how a policy affects overall employee welfare, since it captures both changes in payments within each ISIC code, as well as movement of workers between ISIC codes.

The policy case and BAU case values are calculated using the same methodology, so only policy case values will be shown here.

First, we divide total employee compensation (by ISIC code) by the number of employees (by ISIC code) to obtain average employee compensation by ISIC code.

![compensation per employee by ISIC code](/img/io-model-CompPerEEByISIC.png)

We weight the average compensation per employee in each ISIC code by the number of employees in that ISIC code to obtain a weighted average compensation per employee across the economy.

![average compensation per employee](/img/io-model-AvgCompPerEE.png)

We calculate the BAU equivalents of these values, and then we take the difference between the BAU and Policy cases to obtain the change caused by the policy package.

![change in compensation per employee](/img/io-model-CngCompPerEE.png)

## Union Representation

To calculate the change in union-represented jobs and non-union-represented jobs, we take in input data for the percentage of jobs within each ISIC code that are represented by unions.  (We currently use time-invariant union representation shares using the latest available data, though using future projected time series data may be possible in a future EPS release, if reliable projections of future changes in union representation share by ISIC code are available.)  We multiply both BAU jobs and the change in jobs (including the labor market offset) in each ISIC code by that ISIC code's union representation share to find the total domestic jobs and the change in domestic jobs in union-represented jobs.  The remainder are non-union-represented jobs.

![change in union-represented and non-union jobs](/img/io-model-CngUnionNonUnionJobs.png)

## Employment by Demographic Trait

In many regions, employment varies drastically by demographic trait in each sector. For example, coal mining in the U.S. largely employs white males between the ages of 25 and 65. Agriculture, on the other hand, employs a more uniform distribution of males and females, a higher share of Hispanics, and more workers over the age of 65. As a result, the impact of policies on employment by demographic trait varies by sector. To calculate effects of policies, the model reads in the demographics of employees by ISIC code and multiplies it by BAU and policy-scenario employment to find the percent change by demographic trait. 

![change in union-represented and non-union jobs](/img/io-model-DemographicTraitEmployment.png)

## Macroeconomic Feedbacks

The results of the IO model are also used in macroeconomic feedback loops, discussed on the [Macroeconomic Feedbacks](macro-feedbacks) documentation page.

---
*This page was last updated in version 5.0.0.*
