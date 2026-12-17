---
title: Grid-Scale Electricity Storage
---
Grid-scale electricity storage policies require minimum levels of energy storage such as batteries, pumped hydro, or compressed air, to store electrical energy.  Typically, storage policies set a minimum level of storage capacity that must be achieved in a target year with clear, annual targets ramping up to the final year value.  This additional storage increases the flexibility of the electric grid, enabling a more dynamic balance between variable generation and variable demand.

In the EPS, a storage mandate can be represented with the mandated grid battery construction lever (`Boolean Use Non BAU Mandated Grid Battery Capacity Construction Schedule`).  In the BAU case, the model builds a scheduled quantity of grid battery capacity each year from input data (`BPMGBSA BAU Policy Mandated Grid Battery Storage Additions`), representing batteries that are planned or required regardless of their economics.  When the lever is enabled, the model replaces that BAU schedule with a user-specified schedule of annual additions (`PMGBSA Policy Mandated Grid Battery Storage Additions`). The replacement applies in every year in which the lever times the selected policy implementation schedule is above zero, so a ramped schedule switches the user schedule on at the start of the ramp.  Mandated batteries are added on top of any batteries the model builds for economic reasons, add to grid battery spending, and are available to the grid for storage dispatch.  This lever is independent of the mandated construction lever for generating capacity (see [Policy Mandated Capacity Additions and Retrofits](electricity-sector-main#policy-mandated-capacity-additions-and-retrofits)).

Because energy storage represents a rapidly developing set of technologies, policies should be technology neutral and focus on acquiring storage capacity at least-cost.  Reverse auctions, in which developers submit bids to the body choosing projects, are an effective mechanism for minimizing costs and remaining technology neutral.

## Other Grid Battery Levers

### Minimum annual grid battery additions

A second storage policy requires a minimum quantity of new grid battery capacity to be deployed each year, set in megawatt-hours of battery per year (`Minimum Additional Grid Batteries Deployed`, with a range of 0 to 500,000 MWh per year and a default of 0). The web application lists it as "Minimum Annual Grid Battery Additions," and the model assumes diurnal batteries discharge over four hours, so 10 GWh of battery corresponds to 2.5 GW of power capacity.

In the model, this setting does not change results: it has a Policy Control Center entry and an implementation schedule row, but no equation reads it. In particular, the total of new grid battery capacity ('New Grid Battery Capacity', the economic additions plus the batteries built for reliability) has no minimum, and the setting has no "This Year" variable that applies the schedule. A minimum is therefore not enforced, and a user who sets it will see no effect. <!-- TODO: P2 D2 (confirmed dead, P3 G14/V7): 'Minimum Additional Grid Batteries Deployed' has no consumers and its schedule row is never read; commit 032d8dc1 added a 'This Year' variable and a floor on new battery capacity that are not on develop. The web app still lists "Minimum Annual Grid Battery Additions" (list for Dan). Prose changes if the floor is restored -->

Where a region wants to require batteries today, use the mandated grid battery construction lever described above.

### Subsidies for grid batteries

Grid batteries that are built because they are profitable respond to two subsidy levers, in addition to any subsidies in the BAU case:

* **Subsidy for grid battery production** (`Additional Subsidy for Grid Battery Production`, in output currency per kWh of battery capacity produced; negative values remove subsidy). The subsidy is paid on the share of batteries produced domestically, and a share of it is passed through to battery buyers as a lower price. The model adds the passed-through amount to the discharge revenue that drives battery deployment.
* **Subsidy for grid battery capacity** (`Additional Percent Subsidy per Unit Grid Battery Capacity Deployed`, as a share of battery capital cost; negative values mean a tax or the removal of subsidies). The model adds the subsidy per unit of capacity, spread over the financing period, to the same revenue.

Only the pass-through share of the production subsidy raises the revenue that decides how many batteries are added; the rest stays with the manufacturer. See [Economic Storage Additions](electricity-sector-main#economic-storage-additions) for the calculation.

---
*This page was last updated in version 5.0.0.*
