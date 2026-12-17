---
title: Required Clean Hydrogen Shares
---
A clean hydrogen requirement obliges buyers of hydrogen, or the suppliers who sell to them, to use a minimum share of clean hydrogen. Unlike a subsidy, it does not lower the cost of clean hydrogen. It creates a market for it by setting how much must be bought, and it spreads the extra cost over the buyers who are covered. They need a clear definition of what counts as clean.

Programs define "clean" in different ways. The European Union's Renewable Energy Directive (RED III) requires Member States to ensure that renewable fuels of non-biological origin supply at least 42% of the hydrogen used for final energy and non-energy purposes in industry by 2030 and 60% by 2035. The calculation leaves out hydrogen used as an intermediate product for conventional transport fuels and biofuels (as in refineries), hydrogen made by decarbonizing industrial residual gas, and hydrogen produced as a by-product in industrial installations. The Directive on common rules for the internal markets for renewable gas, natural gas and hydrogen defines low-carbon hydrogen as hydrogen whose energy content comes from non-renewable sources and which meets a 70% greenhouse gas emission reduction threshold compared with the fossil fuel comparator for renewable fuels of non-biological origin. *(Sources: Directive (EU) 2023/2413, Article 22a(1), as agreed by the Parliament and the Council, Council document PE-CONS 36/23, https://data.consilium.europa.eu/doc/document/PE-36-2023-INIT/en/pdf; Directive (EU) 2024/1788, Article 2, point (11), Council document PE-CONS 104/23, https://data.consilium.europa.eu/doc/document/PE-104-2023-INIT/en/pdf. The EUR-Lex copies could not be fetched. Provisions that let Member States lower the industry shares under certain conditions were not checked and are not described here.)*

## How the EPS Models It

There are four levers, and each is a share from 0 to 1 of a sector's or industry's hydrogen use (default 0). The policy implementation schedule phases them in, and each sector and each industry category has its own schedule entry for the green and for the low carbon requirement, so the phase-in can differ between sectors and between industries. They work in any region. See [Hydrogen Supply](hydrogen-supply#hydrogen-demand-and-grades) for the full calculation.

* 'Required Green Share of Hydrogen Demand by Sector' and 'Required Low Carbon Share of Hydrogen Demand by Sector' are set for each demand sector.
* 'Required Green Share of Hydrogen Demand by Industry' and 'Required Low Carbon Share of Hydrogen Demand by Industry' are set for each industry category, for example a quota on chemicals without applying it to refineries or steel.

**Green and low carbon.** Green hydrogen is made by electrolysis with guaranteed clean electricity, from dedicated new off-grid power plants (onshore wind and solar PV in the U.S. input data). Low carbon hydrogen is made by any pathway that the region's input 'HPQaLC Hydrogen Production Pathways Qualifying as Low Carbon' flags. In the U.S. input data, those are electrolysis with guaranteed clean electricity and natural gas reforming with CCS. A region should set the flags to match its own definition. The two shares add: a green requirement of 20% and a low carbon requirement of 50% make 20% green and 50% low carbon hydrogen, and the low carbon grade can be supplied by any flagged pathway, including green electrolysis.  Together they cannot exceed 100% of a sector's hydrogen use, and the green requirement is met first.

**What the requirement changes.** The requirement does not change how much hydrogen a sector uses. It changes the grade of the hydrogen:

* The sector's green share (or low carbon share) is at least the required share. The hydrogen sector builds the capacity needed to supply the extra clean hydrogen and runs the clean plants first.
* The sector pays a price that blends the cost of the grades it buys. A larger clean share raises its price when clean hydrogen costs more than other hydrogen, which can lower its hydrogen use in the sectors that choose their fuel on cost.
* Existing plants that make other grades are not retired early. If they are no longer needed, they run less until they retire on schedule.

**Industry levers.** Each industry's requirement is weighted by its hydrogen use last year into one requirement for the industry sector. The sector-wide requirement for industry (phased in by its own schedule entry for the industry sector) still applies to all industries at once, and the larger of the two applies. The price an industry pays is the blended price for the whole industry sector, so a requirement set for one industry raises the price paid by the other industries as well, except iron and steel, which pays for the clean hydrogen it is required to use at that grade's cost. <!-- TODO: staff to confirm: the cost of an industry-specific requirement is shared across industries through the blended industry price (steel excepted); the web app text says the industry pays the blended price of the hydrogen it buys -->

**Built-in requirements.** Three requirements apply whatever the hydrogen levers say.

* **Chemicals hydrogen injection.** Hydrogen injected into syngas routes under the chemicals hydrogen injection policy must be clean, or the CO<sub>2</sub> would only move to the hydrogen plant. The model raises the chemicals industry's low carbon requirement so that green plus low carbon hydrogen covers at least last year's injected share of its hydrogen use (see [Industry - Chemicals](industry-chemicals)).
* **Clean steel support.** When any clean steel support lever is above zero (the production tax credit, the contract for difference, low carbon procurement, the capital subsidy for hydrogen direct reduced iron, or the lower cost of capital for clean steel pathways), the model sets the iron and steel industry's required low carbon share so that green plus low carbon hydrogen covers all of the industry's hydrogen use (see [Industry - Steel](industry-steel)).
* **Electricity portfolio standards.** The hydrogen burned in power plants must meet the same standard as the plants' electricity, using the share required by the renewable portfolio standard or clean electricity standard (see [Renewable Portfolio Standard / Clean Energy Standard](renewable-portfolio-standard)).

The same grades respond to price. A buyer that earns the clean industrial heat credit can choose clean hydrogen without a requirement (see [Clean Industrial Heat Subsidies](clean-industrial-heat-subsidies)).

<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing the four 'Required ... Share of Hydrogen Demand' levers. Suggested filename: required-clean-hydrogen-shares-Levers.png -->

---
*This page was last updated in version 5.0.0.*
