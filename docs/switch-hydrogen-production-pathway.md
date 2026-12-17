---
title: Switch Hydrogen Production Pathways
---
<!-- TODO: confirm with staff: retire/redirect this page? The EPS has no lever that switches production between pathways; the modeling section below points to the levers that now steer the pathway mix. If staff retire the page, redirect it to hydrogen-production-subsidy and update the sidebar -->

Of the 70 million metric tons (Mt) of [hydrogen produced each year](https://www.iea.org/topics/hydrogen/production/) worldwide today, 76% comes from reforming natural gas, 22% from coal gasification, and only 2% is made via electrolysis – that is, using electricity to split water into hydrogen and oxygen.  Since producing hydrogen gas from fossil fuels produces CO2 emissions, hydrogen production emits [830 Mt of CO<sub>2</sub> per year](https://www.iea.org/topics/hydrogen/production/), equivalent to the annual emissions from the energy used by 100 million U.S. homes.

Electrolysis (and certain other, emerging production pathways, such as [thermochemical water splitting](https://www.energy.gov/eere/fuelcells/hydrogen-production-thermochemical-water-splitting)) produce hydrogen without direct CO<sub>2</sub> emissions.  Shifting more production to these pathways will be critical if hydrogen is to be a significant contributor to overall greenhouse gas (GHG) emissions abatement.

These hydrogen production technologies remain at an early stage, so the main mechanism by which government can encourage this shift is to [support research and development (R&D)](research-and-development) efforts into clean hydrogen technologies.  Monetary incentives such as tax credits or [Carbon pricing](carbon-tax) can also help improve the economics of electrolysis relative to GHG-producing hydrogen pathways.

## How the EPS Models the Pathway Mix

The EPS has no lever that directly assigns a share of hydrogen production to a pathway.  Instead, new hydrogen plants choose their pathway on cost (a logit choice weighted by the shareweights 'HPS Hydrogen Production Shareweights'), and existing plants run until they retire.  The [Hydrogen Supply](hydrogen-supply#choosing-grades-and-pathways-existing-plants-first-then-new-plants) page describes this.  Policy therefore steers the mix by changing the cost of a pathway, or by requiring a share of clean hydrogen.  These levers work in any region.

* **Cost of production.**  [Hydrogen Production Subsidy](hydrogen-production-subsidy) ('Additional Subsidy for Hydrogen Production by Pathway') pays a per-kilogram amount to new plants on the pathways you select.  [Hydrogen Contracts for Difference](hydrogen-contracts-for-difference) ('Hydrogen CfD Strike Price') pays the gap between a plant's cost and a reference price.  [Hydrogen Capital Grants](hydrogen-capital-grants) ('Perc Subsidy for Hydrogen Production Capital Costs') pays a share of equipment cost.  A carbon tax raises the cost of the pathways that burn fossil fuel, except that blue hydrogen gets back the tax on the CO<sub>2</sub> it captures ([Carbon Tax](carbon-tax)).
* **Required clean shares.**  [Required Clean Hydrogen Shares](required-clean-hydrogen-shares) sets a minimum share of each sector's hydrogen use that must be green (electrolysis with guaranteed clean electricity) or low carbon (the pathways the region counts as low carbon).  Hydrogen producers build the capacity to meet the requirement.
* **Research and development.**  'RnD Hydrogen Capital Cost Perc Reduction' lowers the capital cost of hydrogen production equipment by pathway (see [Research and Development](research-and-development)).

The production subsidy, contract for difference and capital grant are locked in for plants built while they are in effect.  A carbon tax also changes the running cost of existing plants, and so which of them run.  A required clean share changes which plants are used and built to meet that share.  Plants already running are never retired early.  They keep their pathway until their retirement schedule ends, and they run less if demand for their grade falls, so the mix changes as the fleet turns over.

---
*This page was last updated in version 5.0.0.*
