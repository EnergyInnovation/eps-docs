---
title: Blended Cement and Raw Meal Substitution
---
Cement is made from clinker, which is produced by heating limestone and other rock in a kiln. Making clinker releases CO<sub>2</sub> from the limestone itself (calcination) and from the fuel that heats the kiln. Two groups of policies cut the CO<sub>2</sub> per ton of cement by changing what goes into it, without changing the kiln technology.

* **Cement-type standards** change the mix of cement types sold. Blended cement replaces part of the clinker with other materials such as limestone, slag, fly ash, calcined clay or natural pozzolan. Standards and public purchasing rules can require a minimum share of blended cement in sales, or allow and require more limestone or other additions in ordinary Portland cement.
* **Raw meal substitution** replaces part of the limestone in the kiln feed (raw meal) with materials that already contain lime but no carbonate, such as steel slag. Less limestone breaks down in the kiln, so less calcination CO<sub>2</sub> is released.

Both policies work alongside the general [clinker substitution](cement-clinker-substitution) policy, which sets the clinker-to-cement ratio directly.

<!-- TODO: source needed: policy-design reference for cement-type standards and for non-carbonate raw materials in kiln feed (the Designing Climate Solutions industrial process emissions chapter covers clinker substitution; confirm whether it covers raw meal) -->

*For a more detailed discussion of cement and clinker substitution policies, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-process-emissions-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models It

The three levers act inside the cement production module, which is described on the [Industry - Cement](industry-cement) page. The module is the same for every region. Each lever has a "This Year" variable that phases the setting in with its own policy implementation schedule, and each is off at its default of 0.

### Minimum Blended Cement Share

The lever 'Minimum Blended Cement Share' (0 to 1, default 0) is the share of cement sold that must be blended cement. Enter the target share itself, for example 0.4 for 40 percent. The share ramps from the region's business-as-usual (BAU) blended share to the target along the implementation schedule. If the BAU share is already higher than the target, the lever has no effect.

### Additional Non Clinker Content of Portland Cement

The lever 'Additional Non Clinker Content of Portland Cement' (0 to 0.3, default 0) is the amount of limestone or other additions, in metric tons per metric ton of Portland cement, added on top of what Portland cement contains today. Raising the addition from 10 percent to 15 percent is 0.05. It lowers the clinker content of Portland cement by the chosen amount, never below zero. The upper limit of 0.3 reflects that European standards class cement with more than about 35 percent additions as a different cement type.

### From cement types to a clinker ratio

Each region supplies the clinker content of Portland cement and of blended cement, and its BAU blended share by year. The module combines these with the two levers to find the clinker content of the cement sold, and compares it with the BAU content. The drop below the BAU content is applied to the region's own BAU clinker-to-cement ratio and expressed as a share of the room for substitution (the BAU ratio minus the minimum achievable ratio). That share is one of four drivers of clinker substitution. The others are the clinker substitution lever, the cement CO<sub>2</sub> intensity standard and low-carbon procurement. The module takes the largest of the four, so the policies do not add together. The result is limited by the share of substitution potential available in each year, and the ratio cannot fall below the minimum achievable ratio. The lowered clinker-to-cement ratio then reduces clinker demand, calcination CO<sub>2</sub>, kiln fuel and electricity, and draws on substitute materials at a cost, as described on the [Cement Clinker Substitution](cement-clinker-substitution) page. The substitute materials come from the region's substitute mix input, and the slag and fly ash in that mix are limited to the region's available supply, with calcined clay filling any gap (see [Industry - Cement](industry-cement#slag-and-fly-ash-supply)).

How much a given setting does depends on how different the two cement types are. If blended cement contains only a little less clinker than Portland cement, as in the U.S., a large increase in blended share cuts the ratio a little. Where blended cement is mostly slag or fly ash cement, with much less clinker, the same share cuts the ratio much more. A region that leaves the clinker content inputs at zero gets no effect from the two cement-type levers.

In the U.S. EPS, Portland cement contains 0.914 metric tons of clinker per ton and blended cement about 0.819, because nearly all U.S. blended cement is portland-limestone cement. The BAU blended share is 64.6 percent in 2025, rising to 72 percent in 2050. The U.S. inputs are drawn from U.S. Geological Survey shipment data and Portland Cement Association environmental product declarations, with the clinker content of slag, fly ash and pozzolan blends an EI estimate. From these inputs, raising the blended share to 90 percent in 2035 at full implementation lowers clinker per ton of cement sold by about 2.2 percent against the BAU mix. Raising Portland additions by 0.05 lowers it by about 1.8 percent (hand calculation from the inputs, not a model run).

The model treats a ton of blended cement as doing the same job as a ton of the cement it replaces. It does not represent slower early strength or workability limits of high-substitution blends.

### Cement Raw Meal Substitution

The lever 'Fraction of Limestone in Raw Meal Replaced by Non Carbonate Materials' (0 to 0.3, default 0) is the share of the limestone in the kiln feed replaced by materials that contain lime but no carbonate. Calcination CO<sub>2</sub> per ton of clinker falls by that share on every pathway that calcines limestone, including the pathways with carbon capture. It does not change the clinker-to-cement ratio or the kiln fuel. The model converts the CO<sub>2</sub> avoided to the tons of limestone replaced, and charges the net cost of the replacement material (its price less the limestone no longer quarried), booked with the other substitute material costs. It gives no credit for kiln fuel saved, and it does not limit the replacement material to the region's steel output. The upper limit of 0.3 is well above reported practice, since the supply of suitable materials near cement plants limits real use. In the U.S. data the net cost is close to zero (about 0.76 dollars per metric ton of limestone replaced, in 2012 dollars), and could be either sign at a given plant.

### How the levers combine with other policies

* The two cement-type levers compete with the other clinker substitution drivers: the largest of the four applies.
* The raw meal lever acts on calcination CO<sub>2</sub> and combines with every other cement policy. It lowers the CO<sub>2</sub> captured per ton of clinker on the capture pathways, because less calcination CO<sub>2</sub> is available to capture.
* The levers can be used together with the [cement CO<sub>2</sub> intensity standard](co2-intensity-standards-for-materials), [low-carbon procurement](clean-materials-purchase-commitments) and the [clinker substitution](cement-clinker-substitution) lever.

<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing the levers 'Minimum Blended Cement Share', 'Additional Non Clinker Content of Portland Cement' and 'Fraction of Limestone in Raw Meal Replaced by Non Carbonate Materials'. Suggested filename: blended-cement-and-raw-meal-Levers.png -->

<!-- TODO: web app range step for 'Minimum Blended Cement Share' is 0.01 in WebAppData while the .mdl range step is 0.05; confirm which is intended -->

---
*This page was last updated in version 5.0.0.*
