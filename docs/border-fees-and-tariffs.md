---
title: Border Fees and Tariffs
---

## Background

When one country or region prices carbon and its trading partners do not, domestic producers of traded goods can lose market share to imports from places with lower carbon costs. Production, and the emissions that come with it, can then move abroad. This is called carbon leakage. It weakens the climate benefit of the policy and the political support for it, and it falls hardest on industries that are energy-intensive and compete in international markets, such as cement, iron and steel, chemicals, and aluminum.

Policymakers use several tools to reduce leakage. One is to give trade-exposed industries free carbon permits or rebates tied to their output, which is the subject of the [Free Allocation of Carbon Permits](free-allocation-of-carbon-permits) page. Another is a border carbon adjustment, which charges imported goods for the carbon content that domestic producers of the same goods pay for, and which may also refund the carbon price to domestic exporters. A third is a general-purpose fee on the emissions embodied in imports, set by policy rather than tied to a domestic carbon price. A tariff is a separate tool: it taxes imports by value, whatever their emissions, and is usually adopted for reasons other than climate.

Design choices decide how a border charge works. The main ones are which goods it covers, how the carbon content of imports is measured (actual producer data or a default value), whether the charge is reduced by any carbon price the importer already paid at home, whether it is reduced by the free permits that domestic producers still receive, and whether exporters get a rebate. The European Union's Carbon Border Adjustment Mechanism is a widely cited example. The input files for the EPS describe it as covering cement, iron and steel, aluminum, fertilizers, hydrogen, and electricity, with its charge phased in as free allocation to EU producers is phased out. *(Covered goods, Regulation (EU) 2023/956, Annex I; deduction for a carbon price paid in the country of origin, Article 9; adjustment of the certificates to be surrendered for free allocation, Article 31. Source: the Regulation as agreed by the European Parliament and the Council, Council document PE-CONS 7/23, https://data.consilium.europa.eu/doc/document/PE-7-2023-INIT/en/pdf. The Official Journal copy on EUR-Lex could not be fetched, and later amendments to the Regulation were not checked.)*

Energy Innovation's discussion of carbon pricing notes that, for energy-intensive and trade-exposed industries, support that is not tied to a company's own emissions level can help limit leakage without removing the incentive to cut emissions. See the [Carbon Tax](carbon-tax) page.

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/carbon-pricing/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models Border Fees and Tariffs

The EPS has five levers for trade measures on industrial goods. All of them change the price of imported goods in the way described on the [Industry - Trade and Border Measures](industry-trade-and-border-measures) page. Buyers then switch between domestic and imported goods according to the import-export substitution elasticities, and demand for the product responds to its higher price. Import fee revenue goes to the government. The levers work the same way in every region. Regional input data decides how large the effects are.

### Carbon Tax Border Adjustment

The lever 'Toggle Carbon Tax Border Adjustment' turns the border carbon adjustment on or off, reversing the starting condition that the region sets in the control setting 'BDCTBA Boolean Disable Carbon Tax Border Adjustment'. Where the adjustment is on, imports in each covered industry pay the industry carbon tax rate times their carbon content, less a benchmark. The adjustment also rebates the carbon tax paid on exports if the control setting 'BRCToEP Boolean Rebate Carbon Tax on Exported Products' is on. The lever follows its implementation schedule, so it can start partway through a run. 'Boolean Use Non BAU Carbon Tax Border Adjustment Industry Qualification' picks which industries the adjustment covers: the baseline file or the policy-case file.

Imports are charged for their carbon content using foreign emissions-intensity data where the region has it, and the region's own taxed intensity where it does not. By default (the control setting 'Carbon Border Charge Uses Full Import Intensity' is 1), the benchmark is the free allocation per dollar that domestic producers receive, so where free allocation is zero, imports pay for their full carbon content. If the setting is 0, the benchmark is the domestic industry's taxed carbon content per dollar, so imports pay only for the amount by which they are dirtier than domestic goods. If a region's trading partners already price carbon, the input 'FoDCCMbTP Fraction of Domestic Carbon Cost Matched by Trading Partners' credits that cost against the charge.

In the U.S. input data, the adjustment is off in the baseline (so the lever turns it on), exporters are rebated when it is on, and trading partners are assumed not to match the U.S. carbon price.

### Pollution Border Fee

'Pollution Border Fee Rate by Industry' sets a fee in the region's output currency per metric ton of CO<sub>2</sub>e for each industry category. It is independent of the domestic carbon tax: the fee applies whether or not the region has a carbon price, and whether or not 'Toggle Carbon Tax Border Adjustment' is on. By default, the fee charges only the excess of an import's carbon content over a domestic benchmark. 'Pollution Border Fee Charges Full Import Intensity', when set to one, charges the full carbon content. The fee does not apply to cement and iron and steel, which have their own levers.

### Steel and Cement Border Fees

'Steel Border Fee Rate' and 'Cement Border Fee Rate' set fees per metric ton of CO<sub>2</sub>e on imports of steel and cement. The rates are entered in the region's output currency and converted to dollars in the model. Each fee is charged on the carbon content of the imported product beyond the intensity of the region's own steel or cement fleet. Setting 'Boolean Steel Border Fee Charges Full Import Intensity' or 'Cement Border Fee Charges Full Import Intensity' to one charges the full carbon content. If the economy-wide border adjustment is also on, the fee is reduced by what that adjustment already charges. The control settings 'Boolean Steel Border Fee Follows Carbon Tax Rate' and 'Boolean Cement Border Fee Follows Carbon Tax Rate' can tie each fee to the carbon tax rate. Both fees respond to the module's import response and show in the module's cash flows. See [Industry - Steel](industry-steel) and [Industry - Cement](industry-cement).

### Tariff Rate on Imports

'Tariff Rate on Imports' sets a tariff, as a fraction of import value, for each industry category. The tariff applies with the implementation schedule. It raises import prices at once, with no delay, and its revenue goes to the government. A tariff differs from the border fees in that it ignores emissions. In the EPS, a tariff generally shifts purchases to domestic producers. That raises domestic output, and with it domestic emissions where the domestic industry is more emission-intensive than the imports it replaces.

### What to Watch For

* Border measures change imports and exports but also raise prices for domestic buyers, which can reduce demand. The cost falls on the domestic buyers of imported goods: 'Border Charge Payments by Entity' spreads the receipts across all domestic purchasing entities (such as industries, consumers, and government) in proportion to their purchases of each good.
* The EPS reports emissions that move abroad through trade as a separate output, and does not add them to the region's own totals. See "Foreign Emissions from Trade" on the [Industry - Trade and Border Measures](industry-trade-and-border-measures) page.
* The size of the trade response depends on the elasticities, which come from published studies and are uncertain. In the U.S. input data, iron and steel uses 1.49, while most other manufacturing categories sit between about 2.3 and 4, so iron and steel trade responds less to price. <!-- TODO: P1 N15: the iron and steel elasticity (1.49) attribution to U.S. International Trade Commission Publication 5405 Table F.4 should be verified; it may be a back-solved value. -->
* A region that has no data on the carbon content of its imports uses its own industry's taxed intensity as a stand-in. With no carbon tax, that stand-in is zero, so the border adjustment and pollution border fee do nothing. <!-- TODO: P2 item 15 (H4): the equation is unchanged on 9858f25e; prose changes if this is fixed. -->
* The trade response does not include retaliation by trading partners, and outside the steel and cement modules (which track production capacity) it does not limit how much domestic suppliers can expand, so gains from tariffs may be overstated.

---
*This page was last updated in version 5.0.0.*
