---
title: Steel Scrap Supply and Use
---
Steel made in electric arc furnaces from scrap emits a fraction of the CO<sub>2</sub> that ore-based steelmaking does, so the amount of scrap a region can collect, sort and use limits how much of its steel can be made this way. Scrap supply is shaped by how much steel is already in use and ages out (end-of-life scrap), by scrap collection and sorting systems, by the quality of the scrap (tramp elements such as copper reduce what it can be used for), and by trade. Policies that raise scrap availability include collection and sorting programs, recycled-content rules for steel products, and keeping domestic scrap from being exported. Policies that restrict it include export restrictions by a trading partner and import barriers. Policies can also raise how much scrap existing blast furnace mills use, for example recycled-content rules or incentives to charge more scrap into converters in place of molten iron.

Because scrap competes with ore-based inputs, a policy to expand scrap-based steelmaking should be checked against how much scrap is actually available. Where scrap is already in surplus, adding supply changes little, while a limit on supply can become the constraint that holds back scrap-based steel in later decades.

<!-- TODO: source needed (narrowed): the USGS Mineral Commodity Summaries 2026 Iron and Steel Scrap chapter returned HTTP 403 to automated fetching, and Valdes (1991), Barnett and Crandall (1986) and Dworak, Rechberger and Fellner (2022) were not found online in fetchable form, so the description of scrap supply above is not checked against them -->

## How the EPS Models Scrap Supply

The EPS has three scrap levers, all for steel. Two act on supply and one on use in blast furnace mills. They work in any region whose input data defines the steel module. The steel module's scrap supply and price calculation is described on the [Industry - Steel](industry-steel#scrap-supply-and-price) page.

| Lever | Acts on | Range | Default |
| --- | --- | --- | --- |
| 'Perc Change in Steel Scrap Supply' | Domestic scrap, both at the base price and at the maximum | -0.5 to 1 | 0 |
| 'Perc Reduction in Maximum Scrap Imports' | The most scrap that can be imported | 0 to 1 | 0 |
| 'Additional Steel Converter Scrap Share' | The scrap share of the metal charged to the converters of the two blast furnace routes, in percentage points | 0 to 0.3 | 0 |

Each lever is a single value for the region (it has no pathway or industry subscript), and each has a "This Year" version on the Policy Implementation Schedule that follows its own implementation schedule entry ('indst steel scrap supply', 'indst steel scrap imports' and 'indst steel converter scrap'). Positive values of the first lever add domestic scrap and negative values remove it. A value of 1 on the second lever removes all scrap imports. All three levers apply to steel only. The EPS does not model scrap supply for other metals.

<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing 'Perc Change in Steel Scrap Supply', 'Perc Reduction in Maximum Scrap Imports' and 'Additional Steel Converter Scrap Share'. Suggested filename: steel-scrap-supply-Levers.png -->

### Three Supply Inputs

Three input series, each by year, describe scrap supply before policy:

* 'DSSfSaBP Domestic Scrap Supply for Steel at Base Price': the domestic scrap available at today's price.
* 'MDSSfS Maximum Domestic Scrap Supply for Steel': the most domestic scrap that could be collected if collection rose to a ceiling rate, at a higher price.
* 'MISSfS Maximum Imported Scrap Supply for Steel': the most scrap the region can import.

In the U.S. input data, the base-price supply is about 54 million metric tons a year in 2025, the maximum domestic supply about 62 million, and the maximum imports 5.3 million (the highest USGS imported scrap volume in 2021-2025, held constant). The U.S. series are built from USGS Mineral Commodity Summaries 2026, Iron and Steel Scrap, with a ceiling collection rate drawn from recovery-rate studies (Dworak, Rechberger and Fellner, 2022, and others named in the workbook). <!-- TODO: staff to confirm the U.S. values quoted here against the SSfS workbook About tab: the three SSfS files are unchanged by the P1 fixes, and P1 N22 recommends changing how post-2025 prompt and home scrap track steel demand -->

### What the Levers Change

The first lever multiplies both domestic series by one plus the lever plus 'Perc Change in Steel Scrap Supply due to Remanufacturing', floored at zero ('Domestic Scrap Supply for Steel at Base Price after Policy' and 'Maximum Domestic Scrap Supply for Steel after Policy'). The remanufacturing term is the scrap lost when remanufactured products stay in use instead of being scrapped, as a share of base-price domestic supply. It is zero when no remanufacturing policy is on. The second multiplies the import maximum by one minus the lever ('Maximum Imported Scrap Supply for Steel after Policy').

The steel module draws scrap in a merit order: domestic scrap at the base price first, then imports, then extra domestic collection at a rising price. The levers matter through two channels:

* **The scrap price.** 'Steel Scrap Price Multiplier' is one while last year's scrap use fits within base-price domestic scrap plus the import maximum. Above that point, extra domestic collection follows a constant-elasticity supply curve ('SSSPE Steel Scrap Supply Price Elasticity', 0.2825 in the U.S. data), capped at the domestic maximum. A higher scrap price raises the cost of scrap-based steel in the choice of route for new capacity and raises the cost of scrap used by other routes. More domestic scrap keeps the price flat for longer. Less scrap, or fewer imports, brings the price rise sooner. The calculation uses last year's scrap use to avoid a loop through new scrap furnace capacity. The scrap price changes the choice of route, but scrap purchases are not counted as cash flows, in the same way as the purchases of iron ore.
* **The limit on new scrap furnace capacity.** 'Scrap EAF New Capacity Headroom' is the maximum domestic plus imported scrap, less last year's scrap used by the other routes, divided by the scrap charge per ton of scrap-based steel and by start-year utilization, less existing scrap furnace capacity, plus scrap furnace capacity retired at reline decisions, floored at zero. More supply raises the headroom and permits more scrap furnace capacity to be built. The limit applies to new capacity only. It does not retire furnaces that already exist.

A change in either lever does nothing when neither channel binds. Whether they bind depends on the region's scrap input data. In the U.S. input data, scrap is in surplus in the early years, so an increase in scrap supply or a cut in scrap imports does nothing on its own. A deep enough cut in domestic scrap supply can make the limits bind in later decades, which shifts new capacity toward the ore-based routes. <!-- TODO: verify: the statement that U.S. scrap is in surplus and that only a deep cut in supply binds comes from review runs made on the P2 branch; runs on develop bf9a28e2 plus the converter lever (after the P1 and P2 fixes, before the units fixes and the later lever builds) showed the scrap price multiplier at 1 and scrap imports at 0 in every run, even with the converter scrap lever at its ceiling, which does not test a deep cut in supply; not re-run on 9858f25e -->

The two supply levers change the supply side only. They do not change steel demand, and the costs of programs that raise scrap supply (collection, sorting, export limits) are not counted.

### The Converter Scrap Lever

In a blast furnace mill, molten iron from the blast furnace (hot metal) and scrap are charged together into a converter. 'Additional Steel Converter Scrap Share' adds percentage points to the scrap share of that charge on the two blast furnace routes, traditional BF BOF and BF BOF with CCS. The share starts at the value implied by the scrap per ton of steel in the iron feed input and is capped at a region ceiling, so a value above the gap between the start share and the ceiling has no further effect. Each ton of extra scrap replaces hot metal, so the route needs less iron ore and coal (including the coal made into coke), somewhat less natural gas and electricity, and emits less process CO<sub>2</sub> per ton of steel. Past a balanced share, the converter's own heat cannot melt the extra scrap, and the model adds coal for heat per ton of scrap past it. The mechanism is described in full on the [Industry - Steel](industry-steel#scrap-in-the-converter) page.

The extra scrap comes from the same supply as the scrap electric arc furnace route. It adds to scrap demand, so it can raise the scrap price (when last year's scrap use exceeds base-price domestic scrap plus the import maximum) and it cuts the headroom for new scrap furnace capacity, because that headroom subtracts the scrap used outside scrap furnaces. In the U.S. input data, the start share is about 13.5 percent, the ceiling 30 percent and the balanced share 25 percent. The lever applies to all production on the two routes, not only new capacity. It changes nothing when set to zero. Equipment changes in the mill and the cost of collecting the extra scrap are not counted.

## Interactions

* **Pathway mandates.** A mandate on scrap-based steel sets a floor on that route's share of new capacity (see [Steel and Cement Pathway Mandates and Retirement Rules](steel-and-cement-pathway-mandates-and-retirement)). The headroom limit applies after the floors: 'New Steel Production Capacity by Pathway' caps the scrap route's new capacity, including capacity assigned by a mandate, procurement or the intensity standard, at 'Scrap EAF New Capacity Headroom', and gives any excess to the ore-based routes in proportion to their cost-driven choice weights. Where scrap binds, a scrap mandate can therefore move capacity to ore-based routes rather than to scrap.
* **Intensity standard.** The steel intensity standard assigns its whole floor to the single cheapest qualifying pathway, which in the U.S. data is scrap-based steel. This makes scrap supply decide how much the standard can achieve. See the [CO2 Intensity Standards for Materials](co2-intensity-standards-for-materials) page.
* **Remanufacturing.** The [remanufacturing](remanufacturing) policy lowers both domestic scrap series (see above) and lowers steel demand, because remanufactured products reuse the steel of the old product. See the [Industry - Steel](industry-steel#demand-by-end-use) page.
* **Carbon pricing.** A carbon price raises the cost of ore-based routes against scrap-based steel, so it raises scrap demand. Whether that moves the scrap price depends on whether supply binds (see above).

<!-- TODO: staff to confirm: the web-app text names recycled-content rules as one thing the supply lever and the converter scrap lever can represent; the EPS has no recycled-content requirement for steel, so these levers are stand-ins for any such rule and do not model its enforcement or cost -->

---
*This page was last updated in version 5.0.0.*
