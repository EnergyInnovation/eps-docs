---
title: Cement Clinker Substitution
---
[Cement clinker substitution](http://www.wbcsdcement.org/pdf/CSI%20GNR%20Report%20final%2018%206%2009.pdf) occurs when clinker, the primary material used in cement manufacturing, is substituted with other cementitious materials, such as coal fly ash or blast furnace slag.  Because these materials are byproducts of other industrial and energy processes and can displace the need to create clinker, the use of these substitutes can significantly lower process emissions in cement manufacturing.

Many [policies](http://decarboni.se/publications/deployment-ccs-cement-industry/63-policies-respect-other-co2-abatement-options) can be used to support cement clinker substitution. One common approach is to standardize cement types, as has been done in Europe.  Under this approach, the government sets criteria standards for cement types, to which cement manufacturers must adhere.  Establishing different classes for cement helps ensure cement purchasers of the quality and performance of the cement being purchased.  These standards can also create markets for cements with lower clinker ratios.

Other policies promoting clinker substitution focus on rewarding cement manufacturers for using recycled materials or creating incentives for co-locating cement kilns with other industrial facilities that produce clinker substitutes as by-products.

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-process-emissions-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models Clinker Substitution

The Cement Clinker Substitution lever (the variable 'Fraction of Cement Measures Achieved') sets the share of the full clinker substitution potential (the room between the business-as-usual clinker-to-cement ratio and a minimum achievable ratio) that is achieved, up to the share of that potential that is available in each year. The setting is multiplied by its policy implementation schedule value for each year. The lever acts inside the cement production module, which is described on the [Industry - Cement](industry-cement) page.

We calculate the clinker-to-cement ratio in two steps. The business-as-usual ratio is input data. The amount of additional substitution is the lever's setting, capped at the share of potential that input data says can be available in that year (so that supplies of substitutes and industry practice have time to change), times the room between the business-as-usual ratio and a minimum achievable ratio, which is also input data. A setting of 100 percent therefore moves the clinker-to-cement ratio all the way from its business-as-usual value to the minimum achievable ratio, once the potential is fully available. No driver can push the ratio below that minimum, which acts as a floor. In the U.S. EPS, the minimum achievable ratio is 0.65. No source gives a supply-limited U.S. floor, so this value is an EI judgment, anchored between the global roadmap paths of the Global Cement and Concrete Association and the IEA and the Portland Cement Association's 2024 roadmap target of 0.75 by 2050. The available potential rises from zero in 2025 to its full value in 2050 (0.4 in 2030 and 0.7 in 2040), milestones that are also an EI judgment.

A lower clinker-to-cement ratio reduces the clinker the region's kilns must make for the same amount of cement. The cement module then calculates lower calcination CO<sub>2</sub> (the process emissions from heating limestone) and lower kiln fuel and electricity use. The lever acts only on cement: it does not reduce the process CO<sub>2</sub> from lime and the other non-cement carbonate sources in the cement and other nonmetallic minerals category. Because the module also decides how much kiln capacity to overhaul, replace or build to meet clinker demand, less clinker demand can slow the construction of new kilns.

Substitution has costs, which the module counts:

* **Substitute material.** We multiply the tons of substitute needed by a net cost per ton. This net cost is the substitute's price net of the raw meal and other variable non-energy costs that are no longer incurred on the clinker that is not made. It does not include kiln fuel and electricity savings, which the module captures separately through lower clinker production. The material cost is booked as extra spending by the cement and other nonmetallic minerals industry and as revenue to the quarrying industry.
* **Heat.** Some substitutes, such as calcined clay, need heat to produce. We add that heat to the industry's natural gas use.
* **Calcined clay plants.** Part of the substitute is calcined clay, which requires new plants. The module sizes plant capacity to the clay needed (including any clay that stands in for slag or fly ash that is in short supply, see below), charges the capital cost, and finances it along with the kiln equipment.

One set of input data on the mix of substitutes (calcined clay, limestone, fly ash, slag and natural pozzolan) gives each material's share of the mix by year, its heat per ton and its non-energy cost per ton. The heat, the calcined clay share and the net cost are all built from these, so they always assume the same mix.

Fly ash and slag are by-products of coal power and blast furnace iron-making, so their supply depends on those industries. The module compares the amount of each that cement needs with the amount available. The amount available has two parts: what cement uses today, which moves with coal generation or blast furnace hot metal production in the policy case relative to the business-as-usual case (with a one-year lag), and an additional supply, such as imports or ash recovered from landfills, which is a fixed input. Calcined clay makes up any shortfall, and the clinker-to-cement ratio does not change. The switch adds heat and plant capital. It changes the material cost by the difference in price per ton, which is a saving in the U.S. data, where calcined clay costs less per ton before heat and capital than fly ash or slag. In the U.S. data the additional supply is large, so the limit should rarely bind. The mechanism is described on the [Industry - Cement](industry-cement#slag-and-fly-ash-supply) page.

Three other policies in the EPS also reduce the clinker-to-cement ratio. The model takes the largest of the substitution fractions that the four drivers call for, so they do not add together:

* The **Cement Carbon-Intensity Standard** first closes its gap against last year's fleet CO<sub>2</sub> intensity by increasing clinker substitution, up to the available potential, and uses low-carbon kilns for any remaining gap.
* **Low-Carbon Cement Procurement** blends cement down to the clinker ratio that meets its CO<sub>2</sub> limit, which raises substitution on the share of demand that is procured.
* The **Blended Cement Standard** levers (a minimum share of blended cement and extra non-clinker content in Portland cement) convert a mix of cement types into the clinker content of the cement sold, and ask for the drop below the business-as-usual content as clinker substitution. They are described on the [Blended Cement and Raw Meal Substitution](blended-cement-and-raw-meal) page.

The first two are described on the [Industry - Cement](industry-cement) page and on their own policy pages.

The related **Reduce Cement Content of Concrete** lever lowers the amount of cement used for a given quantity of concrete. It follows the same implementation schedule as clinker substitution, but it reduces cement demand rather than the amount of clinker in each ton of cement.

A ton of blended cement is assumed to perform the same function as a ton of the cement it replaces. The EPS does not represent slower early strength or workability limits of high-substitution blends.

<!-- TODO: web app guidance for this lever (WebAppData PolicyLevers, indst cement measures) says full implementation reduces the clinker share to 60 percent; the U.S. minimum achievable ratio in the model is 0.65 (MACtCR) — update the WebAppData text -->

---
*This page was last updated in version 5.0.0.*
