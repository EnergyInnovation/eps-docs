---
title: Industry - Trade and Border Measures
---

## General Notes

This page describes how the Energy Policy Simulator (EPS) lets industrial trade respond to policy. It covers imports and exports of nonenergy products, the carbon border charge, the pollution border fee, tariffs, free allocation of carbon permits, and the reporting of emissions that move abroad. These structures are the same in every EPS region. Which parts matter in a given region depends on its input data and on which policy levers are switched on. Regional values are noted where we describe input data.

These structures belong to the Industry and Agriculture sector. They sit on the Industry - Main, Industry - Cash Flow, and Industry - BAU views, between the cost changes calculated on the [Industry and Agriculture - Cash Flow](industry-ag-cash) page and the production, emissions, and economic effects calculated on the [Industry and Agriculture - Main](industry-ag-main) and [Input-Output Model](io-model) pages. Trade in fuels (coal, oil, natural gas, and so on) is handled separately on the [Fuels](fuels) page, and electricity trade on the [Electricity Imports and Exports](electricity-imports-exports) page. Everything here applies to nonenergy industry categories only. The fuel industries (coal mining, oil and gas extraction, refined petroleum and coke, and energy pipelines and gas processing) are excluded from the border charge, the pollution border fee, and tariff receipts. <!-- TODO: V5 lead: 'Tariff Rate on Imports' is defined for the fuel industries too and its 'This Year' value enters 'Perceived Change in Import Prices due to Border Measures' for them, so a tariff set on a fuel industry would move 'Change in Imports of Nonenergy Products' through the demand term while 'Tariff Receipts' is zero there. Inert unless a user sets a tariff on a fuel industry. -->

Two industries have their own production-pathway modules: [iron and steel](industry-steel) and [cement](industry-cement). Their imports and border fees are calculated inside those modules. The generic structure on this page still supplies their export response, their border charge on imports for the part of the category outside the module, and the dollar-based chain that feeds the economy-wide results.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, section showing the import and export price signals and the attractiveness ratios: 'Perceived Change in Import Prices due to Border Measures', 'Domestic Product Attractiveness Ratio for Imports', 'Domestic Product Attractiveness Ratio for Exports', 'Import Share Shift from Price Signals', 'Percent Change in Exports of Nonenergy Products'. Suggested filename: industry-trade-and-border-measures-PriceSignals.png -->

## Baseline Imports and Exports

For each ISIC code, the EPS reads two baseline shares from input data. 'BDCSoCbIC BAU Domestic Content Share of Consumption by ISIC Code' is the share of domestic consumption that is produced in the region. It leaves out the imported content of the region's own exports, so it is not simply one minus the import share of trade statistics. A trend variable can change it over time (the 'BPCiDCSbIC BAU Percent Change in Domestic Content Share by ISIC Code' input). 'BESoP BAU Export Share of Production' is exports divided by production.

We turn these shares into dollar amounts using BAU industry output:

* 'BAU Imported Output by ISIC Code' is BAU output divided by the domestic content share, minus BAU output (floored at zero).
* 'BAU Exports' is BAU output times the export share of production.

In the U.S. EPS, both shares are calculated in the 'BDCSoCaESoPbIC' workbook from the OECD Input-Output Tables (2022 data, total table, ISIC Rev. 4) and the BEA Use and Supply tables (2017 benchmark, used to split a few combined categories). The workbook's method is: domestic consumption equals production plus imports minus exports, and the domestic content share removes imports that are re-exported.

The "Buy In-Region Products" policy (the 'Fraction of Imported Industrial Outputs Shifted to In Region Suppliers' lever) moves a chosen fraction of BAU imports to domestic suppliers before any price response. 'Domestic Content Share of Consumption Before Import Substitution by ISIC Code' is the BAU domestic content share plus one minus that share times the lever. The price responses below start from this share.

## Price Signals

Trade responds to price changes relative to BAU. We build three price signals.

**Domestic cost signal.** The [Industry and Agriculture - Main](industry-ag-main) page explains how we turn the change in industry expenses into the change in unit cost relative to BAU output. We lag that change by one year, smooth it with 'Smoothing Time for Passthrough Expense Impacts on Industrial Production' (default four years), and remove sales tax. The result is 'Change in Passthrough Expenses as Share of Nonenergy Industry Output by Industry Category'. When the signal is positive, the part of it that the Buy In-Region policy has already redirected does not apply, so 'Portion of Change in Passthrough Expenses as Share of Nonenergy Industry Output Affecting Imports and Exports' multiplies a positive change by one minus the shifted fraction. A negative change passes through unchanged.

The domestic cost signal includes the domestic carbon price. Carbon taxes on fuels and process emissions raise it, and the carbon tax rebates for captured CO<sub>2</sub> and for free allocation ('Change in Industry Sector Carbon Tax Rebates', subtracted in 'Normalized Change in Industrial Nonfuel Expenditures') lower it. The rebate on exported goods is not part of this signal; it enters the export price signal separately (below). We do not remove the carbon price from this signal. Instead, imports and exports receive their own price wedges so that both sides of the comparison reflect carbon costs.

**Import price signal.** 'Change in Import Price Wedge' is the change, relative to BAU, in the carbon border charge share of import value plus the change in the foreign carbon cost share of import value. Both are described below. We lag the wedge by one year and smooth it with the same smoothing time. This avoids a loop within a year: the carbon tax paid this year depends on this year's fuel use, which depends on the production change we are calculating. We then add 'Tariff Rate on Imports This Year', which enters directly with no lag and no smoothing, because a tariff is set by policy and does not depend on model results. The sum is 'Perceived Change in Import Prices due to Border Measures'.

**Export price signal.** Three terms change the price foreign buyers face:

* The domestic cost signal above.
* 'Perceived Change in Export Prices due to Carbon Tax Rebate', which lowers the export price when exporters receive a rebate of the carbon tax they paid. It is the smoothed, lagged change in 'Carbon Tax Rebate Share of Export Value'.
* 'Perceived Change in Export Prices due to Foreign Measures', which raises the export price when trading partners charge a border fee on our exports, and lowers it when partners match our carbon price (so that our goods are less disadvantaged). It is the smoothed, lagged 'Change in Export Price Wedge from Foreign Measures'.

## Armington Substitution of Imports for Domestic Goods

Buyers can switch between domestic and imported versions of the same product when their relative prices change. Economists call this an Armington response. The size of the response is set by 'IESE Import Export Substitution Elasticities', one value per industry category. The elasticity measures how strongly the import-to-domestic ratio moves when the price ratio moves. Larger values mean buyers switch more easily. A value of zero means no price-driven switching. In the U.S. input data the value is zero for coal mining, oil and gas extraction, refined petroleum, energy pipelines, water and waste, and construction.

We first compute 'Domestic Product Attractiveness Ratio for Imports'. It is the domestic cost signal divided by the import price signal (each as one plus the change, floored at 0.01), raised to the power of minus the elasticity. A value below one means domestic goods have become less attractive. A value above one means they have become more attractive.

We then convert the ratio into a change in market shares. If s is the domestic content share before import substitution and A is the ratio, the domestic share after substitution is s×A divided by (s×A + 1 − s). 'Import Share Shift from Price Signals' is the fraction of domestic purchases that moves to imports: one minus A divided by (s×A + 1 − s). We bound the shift so that it cannot exceed all domestic purchases, and cannot remove more than all imports. This share form is the standard constant-elasticity-of-substitution result. It avoids the overstatement we would get from applying the elasticity directly to the shift, which would ignore how much of the market is imported to begin with.

The result is 'Percent of Purchases of Domestically Produced Goods Shifted to Purchases of Imports'. For most categories it equals the shift from price signals. For cement and iron and steel it blends the production module's own import response with the generic shift: 'Cement Category Import Share Shift' and 'Steel Category Import Share Shift' weight the module's shift by the module's share of the category's output ('CSoIO Cement Share of Industry 239 Output' and 'SSoIO Steel Share of Industry 241 Output') and the generic shift by the remainder. See [Industry - Cement](industry-cement) and [Industry - Steel](industry-steel) for the module responses.

<!-- TODO: P2 sweep note: 'Percent of Purchases...' for category 239 and 241 follows the module share weights; the P2 review did not flag a defect in this blend, but the CSoIO and SSoIO input vintages are listed in P1 Q-sweep. -->

### Changes in Demand, Imports, and Domestic Production

A change in price also changes total demand for the product. We use 'Weighted Average Percent Change in Cost of Goods by Industry Category', which weights the domestic cost signal by the domestic content share and the import price signal by the import share. We apply 'EoDfIP Elasticities of Demand for Industrial Products' in constant-elasticity form to get 'Percent Change in Nonenergy Industry Product Demand due to Change in Passthrough Expenses'. Because a border charge or tariff raises the import price, it raises this weighted cost and lowers demand even when no domestic cost has changed.

We then combine demand and substitution. 'Change in Nonenergy Industry Product Imports as Share of Domestic Production' has two parts. The demand part is the demand change times imports as a share of domestic production, which is (one minus the domestic content share) divided by the domestic content share. The substitution part is the shift to imports times one plus the demand change. Multiplying by last year's output and adding the imports of remanufactured products ('Change in Imports of Nonenergy Products due to Remanufacturing'; see [Remanufacturing](remanufacturing)) gives 'Change in Imports of Nonenergy Products' in dollars, and adding BAU imports gives 'Nonenergy Product Imports'. The change in domestic production for domestic sales is minus the shift plus one minus the shift times the demand change ('Percent Change in Nonenergy Industry Domestic Production due to Change in Passthrough Expenses').

## Exports

Foreign buyers respond to the export price in the same way. 'Domestic Product Attractiveness Ratio for Exports' is one plus the domestic cost signal, minus the perceived carbon tax rebate on exports, plus the perceived foreign measures (floored at 0.01), raised to the power of minus the same elasticity.

The size of the response also depends on how large the region is in the world market. 'EMSbIC Export Market Share by Industry Category' is the region's share of world exports of each product. 'Percent Change in Exports of Nonenergy Products' is the ratio divided by (one plus the market share times (the ratio minus one)), minus one, floored at minus one. If the region supplies a large share of the world market, foreign buyers have few alternatives, so a given price change moves exports less. A share of zero reproduces the small-region result, which applies the elasticity directly. Zero is therefore a safe value for a region without data.

'Change in Exports of Nonenergy Products' is BAU exports times this percentage. Exports respond once. They change physical production through 'Percent Change in Nonfuel Production due to Policies', which weights the domestic-sales change by one minus the export share of production and the export change by the export share. They also change export revenue, net of any foreign border charges (see below), through 'Domestic Production and Export Revenue Change by ISIC Code'. The demand and substitution responses described above apply to domestic sales only, so exports are not counted twice.

Domestic consumption of each product is production plus imports minus exports, as calculated on the [Industry and Agriculture - Main](industry-ag-main) page.

## Carbon Border Charge

The carbon border charge is a fee on imports, equal to the carbon price multiplied by the import's carbon content in excess of a benchmark. A region can use it to represent a border carbon adjustment such as the one the European Union applies to cement, iron and steel, aluminium, fertilizers, hydrogen, and electricity.

*(Covered goods, Regulation (EU) 2023/956, Annex I. Source: Council document PE-CONS 7/23, https://data.consilium.europa.eu/doc/document/PE-7-2023-INIT/en/pdf. The Official Journal copy on EUR-Lex could not be fetched, and later amendments were not checked.)*

**Switching it on.** The control setting 'BDCTBA Boolean Disable Carbon Tax Border Adjustment' says whether the charge is on in the baseline. The policy lever 'Toggle Carbon Tax Border Adjustment' reverses that setting, and 'Is Carbon Tax Border Adjustment Disabled' combines the two for the year being calculated. The lever follows its implementation schedule, so a user can start the charge partway through the run. Two input files choose which industries the charge covers: 'BFoICbCTBA BAU Fraction of Industry Covered by Carbon Tax Border Adjustment' for the baseline and 'FoICbCTBA Fraction of Industry Covered by Carbon Tax Border Adjustment' for the policy case. The lever 'Boolean Use Non BAU Carbon Tax Border Adjustment Industry Qualification' picks between them. Both files can represent a partial scope, such as a mechanism that covers only some chemicals.

**The charge per dollar of imports.** 'Carbon Border Charge Share of Import Value' for each industry category is built from these parts:

1. The carbon tax rate for the industry sector ('Carbon Tax Rate').
2. The carbon content of imports, 'CO2e Intensity of Imports Subject to Carbon Border Charge'. This is 'FCIoI Foreign CO2e Intensity of Imports by Industry Category' when that input is above zero. Otherwise we assume imports are as carbon-intensive as the region's own taxed output, 'Taxed CO2e Intensity of Domestic Output'.
3. A benchmark, 'Carbon Border Charge Benchmark Intensity'. The control setting 'Carbon Border Charge Uses Full Import Intensity' (default 1) sets the benchmark to the free allocation per dollar of domestic output, so imports are charged for their full carbon content less the free permits domestic producers get (see "Free Allocation of Carbon Permits" below). Where the setting is zero, the benchmark is the taxed carbon intensity of domestic output, so imports pay only for the amount by which they are dirtier than domestic goods.
4. The coverage fraction from the files above.

The charge is the rate times the larger of zero and (import intensity minus benchmark), times coverage. We then add the pollution border fee (next section) and subtract the foreign carbon cost share (below), flooring the sum at zero. Imports of the fuel industries carry no charge.

**Credit for carbon prices paid abroad.** 'FoDCCMbTP Fraction of Domestic Carbon Cost Matched by Trading Partners' sets how much of the region's carbon price trading partners match with their own carbon prices. 'Foreign Carbon Cost Share of Import Value' is that fraction times the carbon tax rate times the carbon content of imports. It does two things. It is credited against the border charge, as border carbon adjustments commonly credit carbon prices already paid in the country of origin. It also raises the import price wedge, because imports become more expensive when partners price carbon too. The same variable lowers the export price wedge: when partners match our carbon price, our exports are less disadvantaged. The input is a scenario setting and is zero in the U.S. input data, meaning the region acts alone.

**Receipts.** 'Carbon Border Charge Receipts' is the charge share times 'Nonenergy Product Imports'. We calculate the baseline equivalent from the baseline carbon tax rate, baseline coverage, and baseline free allocation, and report the difference ('Change in Carbon Border Charge Receipts'). The baseline version does not include the pollution border fee, because that fee is a policy lever only.

**Rebates on exports.** The control setting 'BRCToEP Boolean Rebate Carbon Tax on Exported Products' says whether exporters get back the carbon tax they paid, when the border adjustment is on. 'Carbon Tax Rebate Share of Export Value' is 'Domestic Carbon Tax Paid per Dollar of Output' times that setting and the coverage fraction. 'Carbon Tax Rebate on Exported Nonenergy Products' is exports times that share. 'Domestic Carbon Tax Paid per Dollar of Output' is industry carbon tax revenue (fuel and process emissions), minus the rebate for captured CO<sub>2</sub> and the free allocation rebate, divided by last year's output. Using the tax actually paid means that free allocation lowers both the export rebate and the charge base.

**Foreign border charges on exports.** The region's trading partners may charge their own border fee on goods they import from us. 'Foreign Border Charge Share of Export Value' is 'SoESFBC Share of Exports Subject to Foreign Border Charges' times the larger of zero and ('FBCR Foreign Border Charge Rate on Exports' times the industry's emissions per unit of output, minus the domestic carbon tax paid per dollar). The foreign fee is thus credited for the carbon price we already charge, so a domestic carbon tax shrinks the penalty. The dollars paid are deducted from the export revenue of nonenergy industries and credited to foreign entities. They are not treated as a cost of production, so they do not raise the domestic cost signal. They do raise the export price wedge, so exports fall.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, section for the carbon border charge, showing 'Carbon Border Charge Share of Import Value', 'CO2e Intensity of Imports Subject to Carbon Border Charge', 'Carbon Border Charge Benchmark Intensity', 'Foreign Carbon Cost Share of Import Value', 'Change in Import Price Wedge'. Suggested filename: industry-trade-and-border-measures-CarbonBorderCharge.png -->

<!-- TODO: P2 item 16 (V11): 'BAU Carbon Border Charge Benchmark Intensity' reads the policy-case setting 'Carbon Border Charge Uses Full Import Intensity'. It is a control setting that does not vary across scenarios, so the leak is inert unless a baseline carbon tax is present; the equation is unchanged on 9858f25e — prose changes if this is fixed. -->

<!-- TODO: P2 item 15 (H4): where 'FCIoI' is zero and there is no carbon tax, the import carbon content falls back to taxed domestic intensity, which is zero, so no border charge or pollution border fee arises; the equation is unchanged on 9858f25e — prose changes if this is fixed. -->

<!-- TODO: open design item (memory free-allocation-structure.md): the free allocation benchmark per dollar is on the model's own emissions basis, but the import carbon content from 'FCIoI' is on the OECD scope 1 basis. For chemicals in particular these differ (the model's chemicals emissions include hydrofluorocarbons from ODS substitutes). The deduction can therefore exceed the import intensity. Inert at U.S. defaults, where free allocation is zero. Decision pending. -->

## Pollution Border Fee

The pollution border fee is a policy lever that charges imports for their emissions, with or without a domestic carbon tax. It lets a user model a border fee on a chosen set of industries.

'Pollution Border Fee Rate by Industry' sets the fee in the region's output currency per metric ton of CO<sub>2</sub>e, by industry category. Its implementation schedule scales it each year. The fee does not apply to cement and iron and steel, which have their own fees (see below). 'Pollution Border Fee Share of Import Value' is the fee rate times the larger of zero and (import carbon content minus a benchmark). The import carbon content is 'CO2e Intensity of Imports Subject to Carbon Border Charge', as above.

The lever 'Pollution Border Fee Charges Full Import Intensity' chooses the benchmark. At its default of zero, the fee charges only the excess over a domestic benchmark. At one, it charges the full carbon content of imports. The excess benchmark, 'Pollution Border Fee Domestic Benchmark Intensity', is the OECD-basis domestic intensity 'DCIoO Domestic CO2e Intensity of Output by Industry Category' scaled by how much the region's own emissions per unit of output (excluding F-gases) have changed since the start year. The scaling lets the benchmark fall as the domestic industry cleans up, while the starting level stays on the same basis as the import intensity input. 'Industrial Emissions per Unit Output Excluding F Gases' and its start-year value provide the scaling. Where 'DCIoO' is zero, the benchmark is the model's own emissions per unit of output.

The fee works without the carbon border adjustment toggle: it adds to the import price wedge whether or not 'Toggle Carbon Tax Border Adjustment' is on. In the receipts and payments calculations it is part of 'Carbon Border Charge Share of Import Value'.

## Steel and Cement Border Fees

Iron and steel and cement each have a border fee lever of their own ('Steel Border Fee Rate' and 'Cement Border Fee Rate'). The rates are entered in the region's output currency per metric ton of CO<sub>2</sub>e and converted to dollars in the model.  Each fee is charged per metric ton of imported product, based on the product's carbon content in excess of the region's own fleet intensity. Two Boolean levers, 'Boolean Steel Border Fee Charges Full Import Intensity' and 'Cement Border Fee Charges Full Import Intensity', change the basis to the full carbon content. Two control settings, 'Boolean Steel Border Fee Follows Carbon Tax Rate' and 'Boolean Cement Border Fee Follows Carbon Tax Rate', set the fee equal to the industry carbon tax rate instead of the lever. If the economy-wide border adjustment is also on, each module nets out the amount that the economy-wide charge already collects, so a ton of imported steel is not charged twice. The price effect of these fees reaches the module's import response, and the revenue is added to the government's border receipts. [Industry - Steel](industry-steel) and [Industry - Cement](industry-cement) describe the details.

## Tariffs

'Tariff Rate on Imports' is a policy lever, by industry category, giving a tariff as a fraction of import value (zero to one). The implementation schedule multiplies it ('Tariff Rate on Imports This Year'). The tariff enters the import price signal directly, with no lag or smoothing, so it affects substitution and demand in the year it applies. It raises the weighted average cost of goods, which lowers demand for the product, and it shifts purchases toward domestic goods. 'Tariff Receipts' is the tariff rate times 'Nonenergy Product Imports', and the revenue goes to the government.

There is no baseline tariff variable, so the lever represents tariffs added on top of the import prices already in the baseline. Outside the steel and cement modules, which track production capacity, the trade chain does not limit how far domestic suppliers can expand. The EPS also does not model retaliation by trading partners (the foreign border charge on exports is an input). The economic gain from a tariff in the EPS is therefore likely to be optimistic.

<!-- TODO: P2 sweep (diagnose-lever-signs): at moderate values the tariff raises total emissions, because output shifts toward domestic industries that are more emission-intensive than the imports they replace. At very high values the effect on output reverses sign, because the content-share gain saturates while the cost increase keeps growing. The P2 report calls both intended behaviour (competing mechanisms, not a defect). -->

## Free Allocation of Carbon Permits

Many carbon pricing programs give industries some permits for free, instead of charging for all emissions. In the EPS, free allocation is represented as a rebate of part of the carbon price an industry pays. The rebate is based on output, so it does not depend on what a plant emits in a given year. It covers industries in which the carbon price is a competitiveness concern. The [Free Allocation of Carbon Permits](free-allocation-of-carbon-permits) page describes the policy. This section describes the calculation.

**The free share and the benchmark.** 'Free Allocation Share by Industry Category' is the share of the benchmark amount that a plant receives free, by industry category and year. It is read from 'BFASbIC BAU Free Allocation Share by Industry Category' in the baseline and from 'FASbIC Free Allocation Share by Industry Category' when the lever 'Boolean Use Non BAU Free Allocation Share' is on. Zero means the plant pays the carbon price on all covered emissions, and one means the plant gets free permits for the full benchmark amount. The benchmark is 'FABaSoSYI Free Allocation Benchmark as Share of Start Year Intensity' times the industry's start-year emissions per dollar of output that are eligible for allocation ('Start Year Emissions Eligible for General Free Allocation per Unit Output'). The benchmark is fixed at the start-year baseline intensity, so it does not shrink when the industry cuts its emissions.

**Eligible emissions.** 'Industry Emissions Eligible for Free Allocation' is the industry's taxed emissions: fuel combustion emissions (fuel used for energy purposes and flared byproduct fuel, counting only the pollutants that the carbon price covers), minus CO<sub>2</sub> sequestered from combustion, plus process emissions of the covered pollutants (zero if the carbon tax exempts process emissions for that industry). This is the amount that carbon price actually applies to.

**The rebate.** 'Industry General Free Allocation Allowances' is the benchmark times last year's output, in tons of CO<sub>2</sub>e. 'Industry Sector Carbon Tax Rebate from General Free Allocation' is the free allocation share times the smaller of the allowances and the eligible emissions, times the carbon tax rate and the fraction of the category subject to the carbon tax. The cap at eligible emissions means an industry that beats its benchmark does not receive a payment for emissions it did not produce. It also means the rebate cannot exceed the carbon tax on the industry's covered emissions.

**Cement and steel.** Cement and iron and steel use per-ton benchmarks inside their modules. 'CABI Cement Allocation Benchmark Intensity' gives allowances per ton of clinker, one value per year for all clinker whatever the production route. 'SABI Steel Allocation Benchmark Intensity' gives allowances per ton of steel for each steel production pathway, because steel emissions per ton differ widely by route. The same free allocation share applies. 'Module Free Allocation Benchmark Allowances' holds these amounts. The part of each category outside the module, such as lime, is handled by the general calculation ('Industry Emissions Eligible for General Free Allocation' is the category total minus the module's own eligible emissions). 'Industry Sector Carbon Tax Rebate from Free Allocation' adds the module rebate and the general rebate. Chemicals also receive the rebate from the chemicals intensity standard in 'Industry Sector Carbon Tax Rebate from Output Based Allocation'; see [Industry - Chemicals](industry-chemicals). In the steel and cement modules, the per-ton value of the free permits that a pathway earns is also subtracted from that pathway's operating cost ('Steel Free Allocation Value per Ton by Pathway' and 'Cement Free Allocation Value per Ton of Clinker'), so permits affect which pathways the modules choose.

**How it offsets the carbon cost.** Free allocation does not change the carbon price that equipment and fuel choices see. Fuel choice, process abatement, and carbon capture decisions in the generic industry structure read the full carbon price, so the incentive to cut emissions stays whether or not the industry gets free permits. The rebate lowers the industry's net expenditure instead. It is subtracted, through 'Change in Industry Sector Carbon Tax Rebates', in 'Normalized Change in Industrial Nonfuel Expenditures', which feeds the domestic cost signal, and, through 'Change in Carbon Tax Rebates', in 'Direct Change in Expenditures by Industry Without Most Production Effects', which sets the dollars passed through to buyers. The signal, and therefore the price increase passed on to buyers, is smaller, so domestic goods lose less ground to imports. The same rebate lowers 'Domestic Carbon Tax Paid per Dollar of Output', which sets the export rebate and the foreign border charge credit. In the border charge, free allocation per dollar of domestic output is the default benchmark, so imports are charged for the carbon the domestic industry does pay for. This is how a phase-out of free allocation and a border charge are phased in together.

**Cash flows.** The rebate is reported with other carbon tax rebates. 'Change in Industry Sector Carbon Tax Rebates' adds the rebate for captured CO<sub>2</sub> and the free allocation rebate. It enters 'Change in Carbon Tax Rebates', which reduces government revenue as the 'carbon tax rebates' government cash flow type, and adds to industry revenue as a transfer from government. The 'carbon tax rebates' row is allocated with the same shares as 'carbon tax revenue' ('GRA for Carbon Tax Revenue'), so the government revenue allocation settings recycle the net change in carbon revenue.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, section for free allocation, showing 'Free Allocation Share by Industry Category', 'Industry Emissions Eligible for Free Allocation', 'Industry General Free Allocation Allowances', 'Industry Sector Carbon Tax Rebate from Free Allocation'. Suggested filename: industry-trade-and-border-measures-FreeAllocation.png -->

## Foreign Emissions from Trade

Industry changes in the region can move emissions to other countries. The EPS estimates this and reports it, but does not add it to the region's own totals, which cover only emissions inside the region.

'Change in Foreign CO2e Emissions from Trade' for each industry category is the sum of two terms, multiplied by 'CO2e Intensity of Foreign Production':

* The change in imports in dollars, which is positive when imports replace domestic goods.
* Lost exports, meaning the exports that fall below BAU. The control setting 'Share of Lost Exports Replaced by Foreign Production' (default 1) sets how much of the lost exports foreign producers make up.

'CO2e Intensity of Foreign Production' is 'FCIoI Foreign CO2e Intensity of Imports by Industry Category' when that input is above zero, and the region's own emissions per unit of output otherwise. For cement and iron and steel, the import term is the module's own import response, in tons of product times the module's import carbon intensity, plus the share of the category outside the module ('CSoIO' or 'SSoIO') times the category's dollar change in imports. 'Total Change in Foreign CO2e Emissions from Trade' is the sum across industries.

'Competitiveness Channel Leakage Rate' divides that total by the region's drop in industrial CO<sub>2</sub>e emissions relative to BAU. It is a supplementary output. Its sign is not meaningful when domestic emissions rise, as can happen under a tariff.

The estimate is a one-way calculation of what moves with trade. It does not include changes in global prices and demand that could raise or lower foreign emissions.

## Cash Flow Effects of Trade Measures

The cash flow calculations are on the [Industry and Agriculture - Cash Flow](industry-ag-cash) page. In summary:

* Border charge and tariff receipts ('Change in Border Receipts by Industry Category') are added to the cement and steel border fee revenue to give 'Change in Total Border Charge Receipts'. This is a government cash flow type called 'border charge revenue', and 'GRA for Border Charge Revenue' sets how the government allocates it, as for other government revenue types. 'Other Changes in Industry Sector Tax and Tax Rebate Revenues' includes the receipts in the government's revenue.
* Domestic buyers pay these receipts. 'Border Charge Payments by Entity' spreads the receipts across the buying entities using the fraction of goods purchased by each entity, leaving out foreign entities. 'Border Charge Payments by Purchasing ISIC Code' then assigns the nonenergy industries' share to purchasing ISIC codes. 'Check for Equality of Border Charge Payments and Receipts' should be zero (within quantization).
* The change in imports and exports by entity ('Change in Nonenergy Industry Product Imports and Exports by Entity') credits foreign entities for added imports and nonenergy industries for exports, with foreign border charges moving from industries to foreign entities.
* The carbon tax rebate on exports enters 'Change in Carbon Tax Rebates'.

<!-- TODO: P2 M3: border fees on cement and steel (and the steel buyer premium) are missing from the by-ISIC expenditure ledger; a check was off by about $1.6B under border fees with procurement when measured on 360b19d6; the equations are unchanged on 9858f25e. Prose changes if this is fixed. -->

## Input Data

| Variable | What it holds | Source in the U.S. input data |
|---|---|---|
| 'IESE Import Export Substitution Elasticities' | Armington elasticity by industry category | Ahmad and Riker, U.S. International Trade Commission Working Paper 2019-05-B, Table 1 (most industries); Delahaye and Milot (2020), Table 2 (agriculture); Reinert and Roland-Holst (1992), Table 1 (other mining). Iron and steel uses 1.49, attributed to U.S. International Trade Commission Publication 5405, Table F.4. <!-- TODO: P1 N15: the 1.49 attribution should be checked against Table F.4; it may be a back-solved value. --> |
| 'EMSbIC Export Market Share by Industry Category' | The region's share of world exports | OECD Trade in Value Added (2025 edition), gross exports, 2022. The workbook has a region drop-down. |
| 'BDCSoCbIC', 'BESoP' | Domestic content share and export share of production | OECD Input-Output Tables (2022) and BEA Use and Supply tables (2017). |
| 'FCIoI Foreign CO2e Intensity of Imports by Industry Category' | Direct emissions per dollar of the industries that make imports, weighted by import partner | OECD Greenhouse Gas Footprints (2025 edition, scope 1 direct emissions, 2022) and OECD Trade in Value Added (2025 edition), with the BEA price index to convert dollars. Zero means no data. |
| 'DCIoO Domestic CO2e Intensity of Output by Industry Category' | The region's own direct emissions per dollar, on the same basis | Same workbook as FCIoI. |
| 'FoDCCMbTP Fraction of Domestic Carbon Cost Matched by Trading Partners' | Scenario setting: how much trading partners match the region's carbon price | Not a data series. Zero in the U.S. input data. The workbook shows a reference column built from UN Comtrade import data. |
| 'FBCR Foreign Border Charge Rate on Exports' | The border fee rate charged on the region's exports | EU allowance price path (observed prices, then an LSEG forecast) times the EU border adjustment phase-in factor; U.S. dollars, 2012 base. The U.S. input represents the EU fee only. |
| 'SoESFBC Share of Exports Subject to Foreign Border Charges' | Share of exports that face the foreign fee | UN Comtrade, 2025 U.S. exports of the covered goods to the EU and UK. Only five categories have nonzero values. |
| 'FASbIC', 'BFASbIC', 'FABaSoSYI' | Free allocation share (policy and baseline) and benchmark | See the [Free Allocation of Carbon Permits](free-allocation-of-carbon-permits) page. |

<!-- TODO: P1 N17: SoESFBC is a dollar share. Covered goods (ammonia, fertilizer, clinker) are more emission-intensive per dollar than the rest of their category, so the foreign border charge on chemicals and cement exports is probably understated. -->

<!-- TODO: P1 N26: seven categories fall outside the FCIoI workbook's review band for the ratio of foreign to own intensity; the workbook documents this and the border fee is uncapped. -->

All values in the table were read from the workbooks' About tabs. Staff should verify them against the primary sources before use.

---
*This page was last updated in version 5.0.0.*
