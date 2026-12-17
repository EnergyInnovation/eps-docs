---
title: Steel and Cement Pathway Mandates and Retirement Rules
---
Steel and cement plants last for decades, and a plant's production route is fixed when it is built or rebuilt. Governments that want these industries to change routes therefore work at the points where the route is decided: they can require that a share of new plants use a chosen route, bar the rebuilding of the most polluting plants, set a performance standard that brings the oldest plants to a decision early, or require old capacity to close when new capacity opens.

Each rule leaves part of the problem. A mandate on new plants does nothing while no plants are being built, because it leaves the existing fleet untouched. Rules that bring old plants to a decision early, or retire them, speed up turnover, but the owner still chooses the replacement on cost unless a mandate or other support steers the choice. Pair these rules with pricing and financial support, described on the [Production Pathway Capital Support](production-pathway-capital-support) and [CO2 Intensity Standards for Materials](co2-intensity-standards-for-materials) pages.

*For a more detailed discussion of policies for industrial process emissions, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-process-emissions-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design. The chapter covers performance standards for process emission sources; it does not discuss route mandates, moratoria or capacity replacement rules.*

## How the EPS Models These Rules

The steel and cement production-pathway modules decide, year by year, which capacity is overhauled, which is replaced and which route new capacity takes. They are described on the [Industry - Steel](industry-steel#capacity-by-pathway) and [Industry - Cement](industry-cement#kiln-fleet-capacity-utilization-retirement-and-replacement) pages. The levers on this page act on those decisions. They work in any region whose input data defines the steel or cement module. The lever tables below list each lever, its range and its default; every lever is off at its default.

All levers listed here are set on the Policy Control Center, and each has a "This Year" version on the Policy Implementation Schedule that multiplies the lever by its implementation schedule value. The steel capacity replacement ratio is the exception: because its "off" value is 1, its "This Year" version is one plus the schedule value times the lever's excess over one. The module reads the "This Year" version. The mandate and moratorium levers are set per pathway, and each pathway has its own entry on the implementation schedule.

<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing the steel and cement pathway mandate, steel reline moratorium, furnace and kiln performance standard and capacity replacement levers. Suggested filename: steel-and-cement-pathway-mandates-and-retirement-Levers.png -->

### Pathway Mandates

| Material | Lever | Range | Default |
| --- | --- | --- | --- |
| Steel | 'Minimum Share of New Steel Capacity by Pathway' (one value for each of the seven steel production pathways) | 0 to 1 | 0 |
| Cement | 'Minimum Share of New Clinker Capacity by Pathway' (one value for each of the five cement production pathways) | 0 to 1 | 0 |

A mandate sets a floor on the share of each year's new capacity that is built on a pathway. The lever is a share of new capacity, not of the whole fleet, and it does nothing in a year with no new capacity. Capacity that the mandate does not claim is allocated by cost, using the relative-cost calculation described on the module pages. A mandate can place capacity on a pathway that cost alone would not yet choose, including one that is not yet commercially available in the input data. One limit applies in steel: new scrap-based capacity, including capacity a mandate or another floor assigns to the scrap route, cannot exceed the scrap headroom described on the [Steel Scrap Supply and Use](steel-scrap-supply) page. Any excess goes to the ore-based routes in proportion to their cost-driven choice weights ('New Steel Production Capacity by Pathway').

If the mandated shares add up to more than one, we scale them down in proportion. In steel, the floor on each pathway is the largest of the mandate lever, the floor from low-carbon procurement and the floor from the carbon-intensity standard ('Steel Capacity Share Floor by Pathway'), and the sum of floors is then capped at one ('Mandated Share of New Steel Capacity by Pathway'). In cement, the mandated shares are capped at one among themselves, and the low-carbon share required by procurement and the intensity standard is added as a separate part of the allocation ('Share of New Clinker Production Capacity by Pathway'). The [Clean Materials Purchase Commitments](clean-materials-purchase-commitments) and [CO2 Intensity Standards for Materials](co2-intensity-standards-for-materials) pages describe those two policies.

Mandates act only on new capacity. To change the existing steel fleet as well, combine a mandate with the reline moratorium below.

### Reline Moratorium (Steel)

| Lever | Range | Default |
| --- | --- | --- |
| 'Fraction of Steel Pathway Relines and New Builds Barred' (one value for each steel pathway) | 0 to 1 | 0 |

Steel furnaces are relined at the end of each campaign (a campaign is the years of operation between major rebuilds), and the owner decides whether to reline or replace the furnace. The moratorium bars a share of relines and a share of new builds on the chosen pathway. We apply the barred fraction in two places. It caps the share of capacity that relines ('Steel Reline Share at Decision' cannot exceed one minus the barred fraction), and it cuts the pathway's weight in the choice of route for new capacity ('Steel Pathway Shareweight after Moratorium'). Both are needed: if only relines were barred, the pathway could still be rebuilt on a new site through the new-capacity choice. Capacity that does not reline retires, and the owner replaces it through the ordinary new-capacity choice, which the cost-based choice and any mandate then steer.

The moratorium is the only lever that stops furnaces from relining. It represents a phase-out of unabated blast furnaces. A value of 1 on the traditional blast furnace route stops all relines and new builds of that route once the implementation schedule is complete. The fleet then retires at the pace of its campaign schedule. The model does not count the written-off capital of furnaces retired this way: steel capital spending is booked only when capacity is built or relined ('New Industrial Equipment Capital Cost'), and no variable values the remaining life of retired capacity. A mandate can still assign capacity to a pathway that the moratorium has barred in full, so avoid setting both on the same pathway. The model has no cement equivalent: cement kilns are covered by the performance standard and the replacement rule below.

### Performance Standards

| Material | Lever | Range | Default |
| --- | --- | --- | --- |
| Steel | 'Fraction of Below Standard Steel Capacity Forced to Decide Each Year' | 0 to 1 | 0 |
| Cement | 'Fraction of Below Standard Clinker Capacity Forced to Decide Each Year' | 0 to 1 | 0 |

Each region supplies an input for the share of start-year capacity that falls below a performance standard, by pathway ('SSBS Steel Share of Start Year Capacity Below Standard' and 'CSBS Cement Share of Start Year Capacity Below Standard'). The lever brings that fraction of the remaining below-standard capacity to its overhaul, reline or replace decision each year, ahead of the schedule that the module would otherwise follow. The outcome of the decision is still cost-driven: the owner compares overhauling or relining with replacing, as at any campaign end. The lever only changes when the decision is made. In steel, the below-standard capacity that reaches its scheduled decision is drawn net of the capacity forced to decide this year, so no capacity is counted twice. At a setting of 1, all remaining below-standard capacity is forced to decide in the first year the lever is fully in force; at 0.2, one fifth of what remains is forced each year.

The effect of the standard depends on the region's input data. In the U.S. input data, the steel input is zero (there is no federal furnace standard), so the steel lever does nothing there. The U.S. cement input is 0.09 for the two fuel-burning kiln pathways, the share of U.S. clinker produced in wet, long dry and preheater-only kilns in 2019 as reported by the Portland Cement Association, from a sample covering about 68 percent of U.S. clinker. <!-- TODO: staff to confirm: the CSBS workbook About tab reports a Portland Cement Association environmental product declaration (2023, Table 2) as the production-share source; the 0.09 is a production share, not a capacity share, and the About tab rates confidence as medium --> For another region, enter the share of start-year capacity below that region's standard, for example the share of kilns older than 30 to 40 years where kiln-type statistics are missing (the cement workbook suggests this).

The companion levers 'Percent Improvement in Relined Furnace Energy Intensity' and 'Percent Improvement in Overhauled Kiln Energy Intensity' set how much more efficient a rebuilt plant is. They are described on the [Steel and Cement Kiln and Furnace Fuel Shifting and Efficiency](steel-and-cement-fuel-shifting-and-efficiency) page.

### Capacity Replacement Rules

| Material | Lever | Range | Default |
| --- | --- | --- | --- |
| Steel | 'Steel Capacity Replacement Ratio' | 1 to 2 | 1 |
| Cement | 'Additional Clinker Capacity Retired per Unit of New Capacity' | 0 to 1 | 0 |

A capacity replacement rule requires old capacity to close when new capacity opens, beyond the closures the market already makes. The two levers use different units, so read the range before setting a value.

* **Steel.** The lever is tons of preexisting capacity closed per ton of new capacity built. A value of 1 means no extra closure, and 1.5 means half a ton of extra closure for each ton built. Extra closure in a year is the lever minus one, times that year's new steel capacity, divided among the pathways in proportion to their preexisting capacity, and limited to the preexisting capacity that remains. The same closure term also takes in traditional blast furnace capacity displaced by procurement builds beyond need and by completed capacity conversions, and surplus capacity closed for low utilization ('Additional Preexisting Steel Capacity Retired for Capacity Replacement').
* **Cement.** The lever is extra tons of preexisting capacity closed per ton of new capacity, so 0 means none and 1 means one extra ton closed for each ton built. The closure in a year is the lever times the previous year's new clinker capacity, divided among pathways by their share of preexisting capacity, and limited to preexisting capacity still in service after this year's decisions ('Clinker Capacity Retired under Replacement Rule by Pathway').

Closed capacity comes out of the preexisting fleet only. It is not replaced ton for ton: the comparison of capacity with demand decides how much new capacity to build (in steel, the next year's comparison, because the closure is based on this year's new capacity; in cement, the same year's, because the closure is based on last year's new capacity), and the mandates, standards and cost-based choice decide which pathway builds it. A replacement rule therefore speeds the turnover of the fleet and makes room for cleaner plants. Both levers close capacity only in a market that is building new capacity. Where the fleet has slack and demand is flat or falling, a replacement rule closes little. In cement, a fleet with slack can also absorb part of a shortfall by running the remaining kilns harder (see the module page). The web-app guidance for the cement lever says that, in a slack market, the rule mostly tightens utilization.

The steel lever follows the 'indst steel capacity swap' implementation schedule entry and the cement lever follows 'indst cement capacity swap'.

### How These Levers Relate to the General Early Retirement Lever

The [Early Retirement of Industrial Facilities](early-retirement-of-industrial-facilities) lever ('Minimum Share of Start Year Industrial Equipment Retired') acts on the generic industry equipment structure. The steel and cement modules take the place of that structure for iron and steel's process energy and for cement kilns, so the generic early retirement lever does not retire steel furnaces or cement kilns. In 'Industrial Equipment Energy Use by Fuel Type and Process before Waste Heat Recovery', the iron and steel row for the process end uses is the steel module's energy, so the generic equipment stocks the lever retires do not feed it; the lever still acts on iron and steel's nonprocess energy (facility HVAC, lighting and other nonprocess uses). For category 239 (cement plus lime, gypsum and ceramics), the generic equipment structure is scaled to the non-cement residual and the cement module's fuel is added after it, so the generic lever acts only on the part of the category that is not cement kilns. The levers on this page are how early retirement policy reaches steel furnaces and cement kilns.

## Which Levers Apply to Steel and Which to Cement

Each lever belongs to one material. The steel levers use the steel pathway subscript and the cement levers use the cement pathway subscript, so the restriction is structural. Within each material, the mandate lever (and, for steel, the moratorium lever) has one value per pathway. The performance standard and the replacement lever are single values that apply to the whole fleet of that material.

## Interactions

* **Mandates and the intensity standard and procurement.** In steel, the largest of the three floors applies; in cement, the required low-carbon share is added to the mandated share. See the policy pages cited above.
* **Mandates and subsidies.** Capital subsidies and cost-of-capital support change which pathway wins the cost-based part of the choice. A pathway with a zero commercial-readiness shareweight in the input data takes no cost-driven share, so support for it has no effect until the shareweight opens. In the U.S. input data, 'SPSW Steel Pathway Shareweight' is zero in every year for traditional BF-BOF and for BF-BOF with CCS, so subsidies have no effect on those two pathways. A mandate is how the model places capacity on such a pathway.
* **Moratorium and mandate.** A mandate can still assign capacity to a pathway that is barred in full. Set the moratorium on the unwanted pathways and the mandate on the wanted ones.
* **Moratorium and replacement rule.** Both retire preexisting capacity. The moratorium works through the reline decision of each furnace, and the replacement rule works through new capacity built. They can be used together.
* **Performance standard and kiln efficiency.** The standard brings below-standard kilns and furnaces to a decision early; the efficiency levers make rebuilt plants use less energy. Together they model a regulation that requires upgrade or closure.

<!-- TODO: staff to confirm: whether a cement moratorium equivalent is wanted for the web app; none exists in the model -->

---
*This page was last updated in version 5.0.0.*
