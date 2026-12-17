---
title: F-Gas Measures
---
Among the most potent and longest-lived greenhouse gases are fluorinated gases, commonly referred to as F-gases.  F-gases are most frequently used as refrigerants.  Emissions from F-gases occur during product manufacturing as gases leak or are intentionally vented into the atmosphere, as well as via leaks over the lifetime of a product, and finally once the product is no longer in use if not disposed of properly.

The most direct way to prevent F-gas emissions is to set a standard to phase them down.  For example, 148 states and the European Union have agreed to reduce the consumption of F-gases as part of the Kigali Amendment to the Montreal Protocol, with different phase-down schedules set for developing and non-developing countries. 

As a complement to the phase-down of F-gas sales, Europe has also banned the use of F-gases in many new types of equipment (e.g., fridges, air conditioners) where alternatives are available.  In addition, Europe requires periodic checks of existing equipment, as well as recovery of the gases at the end of the equipment’s life.

Taken together, these policies can materially reduce F-gas emissions and unleash innovation around cleaner, safer alternatives.

The Energy Policy Simulator includes four different F-gas policy options: F-gas substitution, F-gas destruction, F-gas recovery, and F-gas equipment maintenance and retrofits. 

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-process-emissions-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models F-Gas Measures

The EPS has four F-gas levers: 'Fraction of F Gas Substitution Achieved', 'Fraction of F Gas Destruction Achieved', and 'Fraction of F Gas Recovery Achieved' (one setting each, applied to the chemicals industry), and 'Fraction of F Gas Inspct Maint Retrofit Achieved' (by industry category, used for chemicals and other metals). 
Each process emissions lever is a fraction (zero to one) of the abatement potential that is achieved, and each follows its policy implementation schedule. The potential comes from the input 'PERAC Mass CO2e Avoidable by Marginal Cost', which gives the mass of emissions, in CO<sub>2</sub>e, that can be avoided in each year at each of a series of cost levels (the cost "buckets" are listed in 'PERAC Marginal Cost Definitions'). Each F-gas measure has its own potential. The EPS reduces F-gas emissions in the industry by the lever setting times the potential that the carbon tax has not already abated, with the cheapest opportunities first. The reduction cannot exceed the industry's baseline F-gas emissions. Costs are assigned to cost buckets. <!-- TODO: V5 lead (gaps G10, confirmed in the equations): when a carbon tax abates part of the potential, the cost allocation over-counts tons. 'Increase in Process CO2e by Policy and Industry', the amount handed to ALLOCATE AVAILABLE, includes the tax-driven tons; the supply, 'Remaining Avoidable Process Emissions after Carbon Tax', excludes them; 'Reduction Achieved by Marginal Cost' then adds the tax-driven tons back, so 'Cost of Process Emissions Policies' counts them twice (emissions are unaffected). Same shape in 4.0.7. Cost prose here describes the intended design. --> For substitution, destruction, and recovery, the cost is an industry expenditure that becomes revenue to industry (equipment and materials). For inspection, maintenance, and retrofit, the cost becomes revenue to labor and consumers, because the work is mostly labor (this is set by 'Boolean Is Industry the Recipient of Funds by Policy'). If 'BDGPfPEP Boolean Does Government Pay for Process Emissions Policies' is 1 for a measure, the government pays the cost. See the [Industry and Agriculture - Cash Flow](industry-ag-cash) page.

F-gases are reported as one pollutant, 'F gases', in CO<sub>2</sub>e terms. The EPS cannot convert them between 20-year and 100-year warming potentials, as explained on the [Fuels](fuels) page.

If a carbon tax covers F-gases in the industry, the EPS implements every bucket whose cost is above zero and below the increase in the carbon price the category faces over the baseline (the carbon tax rate times the fraction of the category subject to the tax, less the same product in the baseline), regardless of the lever. Buckets with zero or negative cost are left to the lever. For chemicals, the price set by the chemicals intensity standard ('Chemicals Intensity Standard Price by Industry') is added to that increase. See the [Carbon Tax](carbon-tax) page for the coverage rules.

In the U.S. EPS, almost all baseline F-gas emissions are booked to the chemicals industry, with about 1% booked to other metals. They include hydrofluorocarbons from substitutes for ozone-depleting substances, which come from refrigeration, air conditioning, foam, and aerosols across the whole economy. The data come from the BPE workbook, which uses the U.S. Environmental Protection Agency's *Global Non-CO2 Greenhouse Gas Emission Projections & Mitigation Potential: 2020-2080* (2025 edition) and has a tab for EPA Vintaging Model projections. The potential comes from the PERAC workbook, which also has a supplement of refrigeration and air-conditioning measures from the EPA's 2019 edition of the non-CO<sub>2</sub> report. <!-- TODO: verify against the BPE and PERAC workbook About tabs and the primary sources; the description of the Vintaging Model and 2019 supplement tabs is from tab names and a working note, and the About tabs do not yet describe them. -->

<!-- TODO: chemicals F-gas basis: in the U.S. input data, chemicals emissions include economy-wide HFC leakage. This is not on the same basis as the OECD scope 1 data used for border fee benchmarks (see the Industry - Trade and Border Measures page). -->

---
*This page was last updated in version 5.0.0.*
