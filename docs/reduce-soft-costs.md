---
title: Reduce Soft Costs
---

Often, there are significant regulatory inefficiencies or permitting challenges that raise costs, lengthen timelines, or discourage investment in clean technologies. These "soft costs" can take many forms: large paperwork requirements for receiving rebates, burdensome environmental quality studies, slow permitting processes, etc. In many instances there are valid reasons for these requirements. Nevertheless, there is a trade-off that occurs between regulatory burden and financial attractiveness of clean technology investments.

Pre-zoning specific areas for specific types of infrastructure can be a promising approach to reducing soft costs for large clean energy projects.  For example, a large area of desert, lacking critical wildlife habitat, might be pre-zoned as “solar-ready,” and solar projects in that area have greatly reduced requirements for project-specific permitting or approvals.  Another way to lower soft costs is to standardize necessary forms and allow online submission (over the internet).

## How the EPS Models It

The lever `Percent Reduction in Soft Costs of Capacity Construction` lowers the soft costs of new power plants by a percentage, set by power plant type and phased in by the implementation schedule. Soft costs are the costs of things other than equipment, such as permitting, financing and project management. The model finds the soft costs of a plant type by taking a soft-cost input and multiplying it by one minus the reduction.

The construction cost equation separates soft costs from hard (equipment) costs only for the plant types whose construction costs can fall through endogenous learning: onshore wind, offshore wind, solar PV, and the four plant types with carbon capture and sequestration (hard coal, natural gas combined cycle, biomass and lignite). For these plant types, the model applies learning and the research and development cost reductions to the hard cost (the total construction cost less the BAU soft cost), adds the reduced soft cost back, and uses the total as the construction cost. For every other plant type, the construction cost equation does not use the soft cost input, so this lever has no effect on them. In the U.S. input data (`CCaMC-BSCpUC.csv`), every other row is marked "NOT USED" and set to zero.

In the U.S. input data, the soft cost of wind and solar PV is calibrated so that BAU construction costs match the Moderate scenarios of NREL's Annual Technology Baseline, using soft cost shares from NREL's *U.S. Solar Photovoltaic System Cost Benchmark: Q1 2018* (solar PV), the U.S. Department of Energy's *Wind Vision* (2015, onshore wind) and NREL's *Offshore Wind Balance-of-System Cost Modeling* (2015, offshore wind). For the four plant types with carbon capture, the U.S. input does not hold soft costs: it holds the construction cost of the matching plant without carbon capture, so that learning acts only on the added cost of the capture equipment. For these plant types, this lever therefore lowers the cost of the underlying power plant, not its soft costs.

See [Annualized Cost per Unit Output for New Capacity](electricity-sector-main#annualized-cost-per-unit-output-for-new-capacity-ie-lcoe) for how the construction cost is used.

<!-- TODO: P3 G50 (V6): for the CCS plant types, the U.S. CCaMC workbook fills CCaMC-BSCpUC with the non-CCS plant's construction cost (tab 'CCaMC-BSCpUC' rows 19-22 reference 'CCaMC-BCCpUC'), so the soft cost lever and the R&D lever split the cost differently from the wind and solar types. Staff decision: whether the lever should apply to CCS types at all; also fix the workbook About tab, which says soft cost data are used only for wind and solar PV. -->

<!-- TODO: P2 question 4 (electricity R&D and soft-cost levers compound): in 'Construction Cost per Unit Capacity before Construction Subsidies', last year's cost (which already includes the soft cost reduction and the R&D reduction) is the starting point of each year's calculation, so both levers accumulate every year instead of acting once; at a 50% soft cost reduction, wind and solar hard cost reaches 0 within about 3 years of 2027. Prose changes if the P2 fix (a pre-R&D hard-cost state variable plus a Last Year twin) merges -->

---
*This page was last updated in version 5.0.0.*
