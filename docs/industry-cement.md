---
title: Industry - Cement
---
## General Notes

The cement and other nonmetallic minerals industry category (ISIC 239) bundles cement with lime, gypsum, ceramics and similar products. Cement dominates this category's process CO<sub>2</sub> and a large share of its fuel use, and it is the part of the category where policy can change the technology: kiln type, kiln fuel, carbon capture, and how much clinker goes into each ton of cement. For this reason the EPS models cement in its own module, the "Industry - Cement" view, instead of relying only on the generic industry structure described on the [Industry & Agriculture Sector (main)](industry-ag-main) page.

The module follows the physical chain of cement-making. Cement demand sets how much clinker is needed. Clinker is made in kilns, and each kiln belongs to one of five production pathways. Kilns reach the end of an investment cycle ("campaign"), at which point their owners overhaul them, add carbon capture, or retire them and build something new. The kilns in place determine the fuel burned, the CO<sub>2</sub> released by fuel and by limestone, the carbon captured, and the costs. Because the module computes these quantities itself, policies that act on kilns (a subsidy for a certain kiln type, a contract for difference, a standard on CO<sub>2</sub> per ton of cement) have a mechanism to act through.

The module is part of the shared `EPS.mdl` code and is the same for every region. The regional character comes from the input data in `indst/_cement`. For example, the U.S. EPS starts with a single kiln pathway (the dry kiln with precalciner), because essentially all U.S. clinker is made that way, while a region with many older kilns would enter a different starting mix. Where we mention numbers below, they come from the U.S. input data and are labelled as such.

The module covers only the cement part of ISIC 239. The rest of the category (lime, gypsum, ceramics) stays on the generic industry structure, and we call it the "residual" below. The section "How the Module Connects to the Generic Industry 239 Structure" explains how we split the category without double counting.

As elsewhere in the EPS, each variable that policy can affect has a "BAU" twin that carries the business-as-usual case, and results are reported as differences. In this module nearly every equation has such a twin, shown on the lower half of the view with a "BAU" prefix. We describe each calculation once, for the policy case.

### Pathways and Other Subscripts

The module uses seven module-specific subscripts.

* **Cement Production Pathway** has five elements: dry kiln with precalciner, dry kiln with CCS, electric kiln, electric kiln with CCS, and alternative chemistry cement. The dry kiln with precalciner is the conventional kiln. The CCS elements add carbon capture; the electric kilns replace fuel with electricity; and alternative chemistry cement stands for processes that make a cement-like binder without calcining limestone. Whether a pathway is commercially available in a given year is set by input data (see "Choosing Pathways for New Kilns").
* **Cement Capture Pathway** is the subset of pathways with carbon capture: dry kiln with CCS and electric kiln with CCS.
* **Cement Production Support Program** has three elements: clean heat production credit, low carbon production credit, and carbon contract for difference. These are the three payments that go to a kiln for a fixed number of years after it is built.
* **Cement Use** has two elements, concrete and mortar. We use it only for carbonation.
* **Cement Type** has two elements, portland cement and blended cement (see "Cement Types").
* **Cement Substitute Material** has five elements: calcined clay, limestone, fly ash, slag and natural pozzolan. **Cement Byproduct Substitute Material** is its subset of fly ash and slag (see "Slag and Fly Ash Supply").

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, full view at low zoom showing the section layout (policy case on top, BAU twins below). Suggested filename: industry-cement-Overview.png -->

## Cement and Clinker Demand

### Total Cement Demand

We start from business-as-usual cement demand, read in as input data ('BCD BAU Cement Demand') on an apparent-consumption basis (production plus imports minus exports). 'BAU Total Cement Demand' scales this input by the exogenous GDP adjustment, so a user-specified recession reaches cement like every other industry.

In the policy case, 'Total Cement Demand' equals BAU demand times one plus 'Percent Change in Cement Consumption due to Policies', times one minus 'Percent Reduction in Cement Content of Concrete This Year' (the cement content lever, described below). The percent change in cement consumption combines four effects that the generic industry structure already calculates for ISIC 239: the change in demand caused by the pass-through of policy costs to buyers, the change from macroeconomic feedbacks, the changes from the policies that reduce demand for industrial products (including the material efficiency policy), and the change in output of supplier industries when remanufactured products displace purchases of new products ('Percent Change in Production due to Remanufacturing Supplier Savings'; see [Remanufacturing](remanufacturing)). We take the generic material efficiency effect for category 239 net of the cement-content lever's component, because the cement module applies that lever directly to cement demand and we do not want to count it twice. See the [Industry & Agriculture Sector (main)](industry-ag-main) page for the generic calculations.

### Clinker-to-Cement Ratio and Clinker Substitution

Clinker is the cement ingredient that requires calcined limestone and kiln fuel. Blended cements replace part of the clinker with other materials, such as fly ash, slag, limestone or calcined clay. We call these materials "substitutes."

The business-as-usual clinker-to-cement ratio is input data ('BCtCR BAU Clinker to Cement Ratio'). The policy-case ratio is 'Clinker to Cement Ratio', equal to the BAU ratio minus 'Fraction of Additional Clinker Substitution This Year', which we calculate as follows. Four drivers each propose a substitution fraction: the clinker substitution lever ('Fraction of Cement Measures Achieved This Year'), the cement CO<sub>2</sub> intensity standard ('Intensity Standard Clinker Substitution Fraction'), low-carbon procurement ('Procurement Clinker Substitution Fraction'), and the cement-type policies ('Cement Type Clinker Substitution Fraction', described under "Cement Types" below). We take the largest of the four, so they do not add together, and cap it at the share of potential available in that year (input data 'CSPAbY Clinker Substitution Potential Available by Year'), which represents how fast the supply of substitutes and the industry's practices can change. We multiply the result by the room available for substitution: the BAU ratio minus the minimum achievable ratio ('MACtCR Minimum Achievable Clinker to Cement Ratio'). A fraction of 1 therefore takes the ratio from its BAU value down to the minimum achievable value. The available potential is an input share that reaches at most 1 (in 2050 in the U.S. data), so no driver can push the ratio below that floor.

Total clinker demand ('Total Clinker Demand') is total cement demand times the clinker-to-cement ratio.

A ton of blended cement is treated as doing the same job as a ton of the cement it replaces. The model does not represent slower early strength or workability limits of high-substitution blends.

Substitution carries costs and some energy use. We calculate them from one set of marginal-mix inputs (the 'CSMI' variables), so that the heat, the calcined clay plant sizing and the material cost all assume the same mix of substitutes. The cement module treats five substitute materials (the subscript 'Cement Substitute Material'): calcined clay, limestone, fly ash, slag and natural pozzolan. Input data gives, for each year, the share of each material in the substitution mix ('CSMI Substitute Material Share of Substitution'), and, for each material, the heat needed to produce a ton ('CSMI Substitute Material Heat per Ton') and its non-energy cost per ton ('CSMI Substitute Material Non Energy Cost per Ton'). One more input is the non-fuel cost of making clinker that is saved when a ton of clinker is replaced ('CSMI Avoided Clinker Non Fuel Cost per Ton').

'Additional Clinker Substitution Tonnage' is the substitution fraction times domestic cement production. It applies a fraction defined on clinker to cement tons made in the region, as an approximation.

* **Heat.** 'Cement SCM Production Energy This Year' is the additional substitution tonnage times the mix-weighted heat per ton, plus an adjustment when slag or fly ash run short (see "Slag and Fly Ash Supply"). We add it to industry 239's natural gas use.
* **Calcined clay plants.** 'Cement Calcined Clay Needed This Year' is the additional substitution tonnage times the calcined clay share of the mix, plus any calcined clay that fills a slag or fly ash shortfall. New plant capacity ('New Calcined Clay Production Capacity') is whatever exceeds last year's capacity, and its capital cost is that capacity times 'CSCC Calcined Clay Plant Capital Cost'. This capital joins the cement pathway equipment capital and is financed with it (see "Cement Cash Flows").
* **Material cost.** 'Cement Substitute Material Net Cost This Year' is the additional substitution tonnage times the mix-weighted non-energy cost per ton, less the avoided clinker non-fuel cost, plus the cost adjustment for any shortfall, plus the net cost of replacing limestone in raw meal (see "Raw Meal Substitution"). "Net" means net of the raw meal and other variable non-energy costs of the clinker that is no longer made. The clinker fuel and electricity savings are not included here, because the module already captures them through lower clinker production.

### Cement Types: Blended Cement and Portland Additions

Two policies set the mix of cement types sold instead of setting the clinker ratio directly: a minimum share of blended cement ('Minimum Blended Cement Share') and extra non-clinker content in Portland cement ('Additional Non Clinker Content of Portland Cement'). The policy design is described on the [Blended Cement and Raw Meal Substitution](blended-cement-and-raw-meal) page. The module turns them into a substitution fraction as follows.

The subscript 'Cement Type' has two elements, portland cement and blended cement. Blended cement means any cement that replaces part of the clinker with other materials (limestone, slag, fly ash, calcined clay or natural pozzolan). Input data gives the clinker content of each type, in metric tons of clinker per metric ton of cement ('CTI Clinker Content by Cement Type'), and the business-as-usual share of cement sold that is blended, by year ('CTI BAU Blended Cement Share').

* 'Blended Cement Share This Year' is the BAU share plus the gap between the lever and the BAU share, with the gap multiplied by the lever's policy implementation schedule value. The gap is never negative. If the BAU share is already above the lever, the lever does nothing.
* 'Additional Non Clinker Content of Portland Cement This Year' is the lever times its policy implementation schedule value.
* 'Clinker Content of Cement Sold' is the Portland share times the Portland clinker content less the additions (not below zero), plus the blended share times the blended clinker content. 'BAU Clinker Content of Cement Sold' is the same calculation with the BAU blended share and no additions.
* 'Cement Type Clinker Substitution Fraction' turns the drop in clinker content below the BAU content into a share of the substitution potential: the BAU clinker-to-cement ratio times one minus the ratio of policy content to BAU content, divided by the room between the BAU ratio and the minimum achievable ratio, and not above 1.

The type shares scale the region's own BAU ratio instead of replacing it. A region's ratio includes cement outside the two types (for example masonry cement) and stock changes, and scaling keeps them. If a region leaves the type inputs at zero, the ratio of policy content to BAU content is 1 and the policies do nothing. The fraction enters the largest-of-four choice above, so it is limited by the available potential and by the minimum achievable ratio like the other three drivers. It lowers the clinker ratio only. The substitute tonnage, heat and cost come from the CSMI mix, not from the materials that the blended cement type actually contains.

In the U.S. data, Portland cement (Type I/II) contains 0.914 metric tons of clinker per ton, and blended cement contains about 0.819, because nearly all U.S. blended cement is portland-limestone cement (Type IL) with only a little less clinker than Portland cement. The U.S. BAU blended share is the 2021-2025 shipment data (64.6 percent in 2025), then straight lines to 68 percent in 2030, 70 percent in 2035, 71 percent in 2040 and 72 percent in 2050 (an EI judgment, shared with the BCtCR input). Because the two clinker contents are close, U.S. type policies move the ratio little. For example, from the input values, a blended share of 90 percent in 2035 at full implementation lowers clinker per ton of cement sold by about 2.2 percent against the BAU mix, and raising Portland additions by 0.05 lowers it by about 1.8 percent (hand calculation from the inputs, not a model run).

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, the cement-type block beside the clinker ratio showing 'Blended Cement Share This Year', 'CTI Clinker Content by Cement Type', 'Clinker Content of Cement Sold', 'Cement Type Clinker Substitution Fraction'. Suggested filename: industry-cement-CementTypes.png -->

### Slag and Fly Ash Supply

Of the five substitute materials, two are by-products of other sectors: fly ash from coal power plants and slag from blast furnace iron-making (the subscript 'Cement Byproduct Substitute Material'). Policies that cut coal power or blast furnace iron can therefore limit how much of these the substitution mix can draw on. For each of the two materials the module compares what cement plants need with what is available.

* **Needed.** 'Cement Byproduct Material Required' is the material's content in cement today ('CBSS Byproduct Content of Cement', metric tons of material per ton of cement), times domestic cement production, plus the additional substitution tonnage times the material's share in the mix.
* **Available.** 'Cement Byproduct Material Available' is the same content times BAU domestic cement production times last year's supply ratio, plus an input of additional supply that cement could draw on and does not use today ('CBSS Additional Byproduct Supply Available to Cement', metric tons per year by year, for example imports). Only the first part moves with coal generation or hot metal. The additional supply is a fixed input and does not fall when those industries shrink.
* **Supply ratio.** 'Cement Byproduct Supply Ratio' is the policy case over the BAU case of the material's source. For fly ash the source is generation from the four coal electricity sources (hard coal and lignite, with and without CCS): 'Coal Electricity Generation for Fly Ash Supply' over its BAU twin. For slag it is 'Blast Furnace Steel Production for Slag Supply' over its BAU twin, which equal 'Steel Hot Metal Production' and 'BAU Steel Hot Metal Production' from the steel module. Hot metal is the output of the steel pathways that feed a converter (traditional BF BOF and BF BOF with CCS) times the converter metal charge per ton times one minus the converter's scrap share. More scrap in the converters therefore means less hot metal and less slag. See [Industry - Steel](industry-steel). The module uses last year's ratio ('Last Year Cement Byproduct Supply Ratio', starting at 1), which avoids a loop through industry fuel use.

In a run with no policies, production equals BAU, the supply ratios are 1 and the additional substitution is zero, so what is needed never exceeds what is available. The limit therefore assumes that the region's BAU clinker ratio can be achieved with its BAU slag and fly ash; it measures only how policy moves supply away from BAU. Slag and fly ash that concrete plants use directly are outside the model, and so is fly ash used as a raw material in the kiln feed.

**When by-product materials run short.** 'Cement Byproduct Material Shortfall' is what is needed less what is available, not below zero. Calcined clay fills the gap, and the clinker ratio does not change. Three calculations carry the shortfall:

* 'Calcined Clay Filling Byproduct Shortfall' (the sum over the two materials) is added to the calcined clay needed, so the clay plants and their capital are built and charged.
* The extra heat is the shortfall times the calcined clay heat per ton less the short material's heat per ton, and joins 'Cement SCM Production Energy This Year'.
* The extra cost is the shortfall times the calcined clay non-energy cost per ton less the short material's cost per ton, and joins 'Cement Substitute Material Net Cost This Year'. When calcined clay costs less per ton than the material it replaces, as it does for fly ash and slag in the U.S. data, a shortfall lowers this cost while raising heat, CO<sub>2</sub> and plant capital.

Low-carbon procurement reads a substitute cost and CO<sub>2</sub> per ton ('Cement Substitute Material Cost per Ton of Substitution' and 'Cement Substitute Material CO2 Intensity'). Both use 'Cement Substitute Material Share Expected by Procurement', which moves the share of each by-product that was unmet last year ('Last Year Cement Byproduct Share of Policy Draw Unmet') to calcined clay. The share unmet is the shortfall as a share of the policy's own draw on the material, and is zero when nothing is short. Using last year's value avoids a same-year loop (procurement, substitution, shortfall, cost, procurement).

In the U.S. data, cement today contains about 0.0030 metric tons of slag and 0.0021 metric tons of fly ash per ton of cement (USGS, 2019), because most U.S. slag and fly ash go to concrete plants. The additional supply is 2.1 million metric tons of slag a year (imports, held flat) and about 3.6 million metric tons of fly ash a year (ash recovered from ponds and landfills), so the limit should rarely bind in the U.S. (CBSS About tab). The additional supply is far larger than the amount that moves with coal power and hot metal, so even a full coal phase-out barely changes what is available to U.S. cement. With the additional supply set to zero and production and supply at BAU levels, every extra ton of slag or fly ash in the substitute mix would become calcined clay.

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, the by-product supply block showing 'Cement Byproduct Supply Ratio', 'Cement Byproduct Material Available', 'Cement Byproduct Material Required', 'Cement Byproduct Material Shortfall', 'Calcined Clay Filling Byproduct Shortfall', 'Cement Calcined Clay Needed This Year'. Suggested filename: industry-cement-ByproductSupply.png -->

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, section "Cement and Clinker Demand" showing 'BAU Total Cement Demand', 'Total Cement Demand', 'Clinker to Cement Ratio', 'Fraction of Additional Clinker Substitution This Year', 'Total Clinker Demand'. Suggested filename: industry-cement-Demand.png -->

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, the sections for substitute materials, calcined clay plants and substitute material costs, showing 'CSMI Substitute Material Share of Substitution', 'Cement Calcined Clay Needed This Year', 'Cement Substitute Material Net Cost This Year'. Suggested filename: industry-cement-SubstituteMaterials.png -->

### Net Imports and the Import Response

Not all cement and clinker demand is served by domestic kilns. Input data ('BFoCDMbNI BAU Fraction of Clinker Demand Met by Net Imports') gives the business-as-usual share met by net imports; it is negative for net exporters, in which case the module produces more clinker than the region consumes. The policy-case share, 'Fraction of Clinker Demand Met by Net Imports', equals the BAU share (reduced by any shift of imported goods to in-region suppliers that the generic trade policies cause) times 'Cement Import Share Response Factor', capped at 1.

The response factor captures how imports respond when domestic cement becomes more or less expensive than imports. We calculate a target import share with a standard constant-elasticity form. The import attractiveness ratio equals the change in import prices relative to the change in domestic prices, raised to the power of minus the import price elasticity (input data 'CIBP Cement Import Price Elasticity'). Import prices change with border measures and with any cement border fee, expressed relative to the delivered import price ('CIBP Cement Import Delivered Price'). Domestic prices change with the generic pass-through of cost changes for category 239. Only a part of demand can be reached by imports ('CIBP Cement Import Reachable Share of Demand'); the target share applies the attractiveness ratio to that reachable part. The response factor then moves toward the target through a smoothing delay of at least one year ('CIBP Cement Import Share Adjustment Time'), because import contracts, terminal capacity and shipping do not adjust instantly.

<!-- TODO: verify the reason for the U.S. adjustment time (1.2 years) before describing it; the CIBP About tab and the trade-stage notes tie it to a steel analogy -->

Domestic clinker demand is total clinker demand times one minus the net import share, and domestic cement production is total cement demand times one minus the net import share. Imported cement is 'Cement Imports in Cement Tons'.

The module computes the policy-driven change in imports for the cement part of category 239. The generic structure computes it for the rest. 'Cement Category Import Share Shift' blends the two, weighting the module's result by the cement share of category 239's output (input data 'CSoIO Cement Share of Industry 239 Output') and the generic result by one minus that share. This blended shift feeds the generic calculation of purchases shifted to imports ('Percent of Purchases of Domestically Produced Goods Shifted to Purchases of Imports'), so the trade response in category 239's dollar imports, domestic production, input-output output and jobs follows the module.

We also report leakage: 'Change in Foreign CO2 from Cement Import Response' is the change in the import share times total cement demand times the CO<sub>2</sub> intensity of imported cement ('CIBP Cement Import CO2 Intensity'). Together with the generic leakage for the rest of the category it forms 'Change in Foreign CO2 from Category 239 Imports', which feeds the foreign leakage reporting. As elsewhere, leakage is reported but not added to the region's totals.

### Cement Border Fee

A cement border fee is a fee on the CO<sub>2</sub> embodied in imported cement. The policy lever and its design options are described in the 'Steel and Cement Border Fees' section of the [Border Fees and Tariffs](border-fees-and-tariffs) policy page. The module applies it as follows. The fee rate is either the carbon tax rate (if 'Boolean Cement Border Fee Follows Carbon Tax Rate' is on) or the fee rate set by the user. We subtract the amount that an economy-wide carbon border adjustment already charges on covered imports, so that imports are never charged twice ('Cement Border Fee Rate Net of Carbon Border Adjustment'). The fee per ton imported is that net rate times the import's CO<sub>2</sub> intensity. By default the fee applies only to the part of the import's intensity above the domestic fleet's intensity from last year; a user setting can instead charge the full import intensity. The fee raises the import price in the import response above. Fee revenue ('Cement Border Fee Revenue') is the fee per ton times imports. We book it as government border charge revenue (it enters 'Change in Total Border Charge Receipts' and the industry sector's tax revenue totals), paid by domestic cement buyers (nonenergy industries) as a miscellaneous expenditure, on the assumption that importers pass the fee through to purchasers.

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, section "Cement Imports and the Border Fee" showing 'Fraction of Clinker Demand Met by Net Imports', 'Cement Import Share Response Factor', 'Cement Border Fee per Ton Imported', 'Cement Imports in Cement Tons'. Suggested filename: industry-cement-Imports.png -->

## Kiln Fleet: Capacity, Utilization, Retirement and Replacement

### Capacity Stocks

We track clinker production capacity in tons of clinker per year, separately for each pathway, in two groups.

* **Preexisting capacity** is the kiln capacity in place at the start of the run. It starts at start-year clinker production by pathway ('SYCPbP Start Year Clinker Production by Pathway') divided by the start-year utilization ('SYCCU Start Year Cement Capacity Utilization'), which converts production to nameplate capacity.
* **Model-run capacity** is capacity built (or retrofitted with capture) during the run.

Total capacity by pathway ('Clinker Production Capacity by Pathway') is the sum. Capacity is a beginning-of-year stock: utilization, tightness, marginal operating cost and the decision to build all read last year's capacity, so that a kiln's overhaul decision never sees its own same-year retirements.

### Utilization and Tightness

'Cement Fleet Utilization' is domestic clinker demand divided by last year's total capacity. We turn it into a measure of how tight the market is: 'Cement Fleet Tightness' is zero at or below a lower utilization bound ('CULB Cement Utilization Lower Bound'), one at or above an upper bound ('CUUB Cement Utilization Upper Bound'), and linear in between. The bounds are the utilization levels the region has historically seen in a slump and at a practical ceiling.

Production by pathway ('Clinker Production by Pathway') is capacity times the upper utilization bound, scaled down uniformly across pathways if demand is below that level. Every pathway therefore runs at the same utilization. Demand above what the fleet can serve at the upper bound shows up as 'Unserved Clinker Demand This Year', a diagnostic that should be zero.

Investment decisions use an expected utilization rather than this year's value: 'Cement Expected Utilization for Investment Decisions' smooths fleet utilization over 'Cement Utilization Smoothing Time' (three years), starting from the start-year value. This keeps a one- or two-year demand dip from scrapping and rebuilding capacity.

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, section "Kiln Fleet Utilization and Tightness". Suggested filename: industry-cement-Utilization.png -->

### The Overhaul-or-Replace Decision

Kilns do not retire on a fixed age. Each year, some capacity reaches the end of a campaign and its owner makes a decision. We then model three outcomes, chosen by a logit (relative-cost) calculation:

1. **Overhaul** the kiln for another campaign, at the overhaul cost.
2. **Add carbon capture** to a conventional kiln (open once the capture pathway is commercially available).
3. **Retire** the kiln and replace its output.

The shares come from a three-way relative-cost calculation using the industrial equipment logit coefficient ('IELC Industrial Equipment Logit Coefficient for Process Choice'; -6 in the U.S. data). The weight of overhauling is the overhaul shareweight ('CRSW Cement Overhaul Shareweight') times the ratio of the overhaul continuation cost to the replacement alternative cost, raised to the logit coefficient. The weight of retrofitting with capture is built the same way from the retrofit continuation cost and the commercial-readiness shareweight of the capture pathway. The weight of retiring is one. 'Cement Overhaul Share at Decision' is the overhaul weight divided by the sum of the three weights, and 'Cement Capture Retrofit Share at Decision' is the capture weight divided by the same sum. Whatever is neither overhauled nor retrofitted retires. Because the shareweights are calibrated to the logit coefficient, they must be refitted if that coefficient changes.

* The **overhaul continuation cost** is the overhaul capital cost per ton of annual capacity (after any R&D reduction) times a capital recovery factor spanning one campaign, divided by expected utilization (capped at the upper bound), plus the operating cost per ton of clinker on that pathway.
* The **replacement alternative cost** blends two ways of replacing the lost output. If the fleet has slack, the rest of the fleet absorbs the output, at its capacity-weighted marginal operating cost (capital is already sunk). If the fleet is tight, new capacity must be built, at the average levelized cost of new capacity. The weight between them comes from the replacement blend weight, a function of tightness (input data lookup 'CRBWvT Cement Replacement Blend Weight vs Tightness'). A cap keeps absorption from ever being priced above new-build cost.
* The **capture retrofit continuation cost** is the overhaul capital plus the capture equipment, less any capital subsidy, spread over a campaign, plus the operating cost of the dry kiln with CCS, plus the part of the capture credit that will not be earned within the campaign (the operating cost credits the capture subsidy every year, but it pays for a fixed term), less expected production support.

<!-- TODO: P2 V10: on develop 9858f25e the capture capital for cement and steel modules still reads the raw CCS capital cost input (not the learned cost) — prose changes if corrected. P2 K3 is under "CCS on Cement" -->

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, section "Overhauling or Replacing Kilns at Campaign End". Suggested filename: industry-cement-OverhaulDecision.png -->

### Which Capacity Faces a Decision

Preexisting and model-run capacity follow different timing rules.

**Preexisting capacity.** Input data ('CPRS Cement Preexisting Capacity Overhaul Decision Schedule') gives, by pathway and year, how much of the starting fleet reaches a decision. It is built from the age distribution of the fleet and spreads each age group's decisions over several years instead of putting them all in one year. The amount facing a decision in a year ('Preexisting Clinker Capacity Facing Overhaul Decision by Pathway') is the scheduled amount, plus capacity that was overhauled one campaign ago and now returns to the pool, plus any capacity forced to decide by the kiln performance standard, less capacity that already added capture partway through a campaign (its scheduled slot passes without pulling other kilns forward), all capped at the remaining preexisting capacity. Overhauled capacity re-enters the pool after one campaign length ('CPPL Cement Pathway Campaign Length'), through a third-order delay.

**Model-run capacity.** New capacity, capacity overhauled earlier in the run, and capacity retrofitted with capture all enter a delay pipeline and reach a decision one campaign length later ('Model Run Clinker Capacity Reaching Campaign End by Pathway'). It then faces the same decision, with the same overhaul share. Asset life ('CPAL Cement Pathway Asset Life') does not drive retirement; it only sets the period over which new capital is recovered in the levelized cost.

Retired capacity leaves the stock. It is not replaced ton for ton; instead, the fleet's capacity is compared with demand, as described next.

### Building New Kilns

'Unmet Clinker Production Capacity Need' is the amount by which domestic clinker demand exceeds what last year's capacity, less this year's retirements, could produce at the start-year utilization norm. New capacity by pathway ('New Clinker Production Capacity by Pathway') is that need times the share of new capacity assigned to the pathway, times the replacement blend weight ('Cement Replacement Blend Weight'), divided by the start-year utilization to convert production to nameplate capacity. Multiplying by the blend weight means a slack fleet absorbs part of the shortfall without building, by running existing kilns harder (production can rise to the upper utilization bound, which is above the start-year norm).

### Choosing Pathways for New Kilns

'Share of New Clinker Production Capacity by Pathway' has three parts:

1. A **mandated share**: the pathway mandate lever ('Minimum Share of New Clinker Capacity by Pathway'), scaled down if the shares sum to more than one.
2. A **required low-carbon share**, assigned by the procurement and intensity standard policies (described under the policy mechanisms), split among the qualifying low-carbon pathways.
3. A **cost-driven share** for everything else, which is the remaining fraction times the pathway's share of the total choice weight.

The choice weight is 'Cement Pathway Choice Weight': the pathway's commercial-readiness shareweight ('CPSW Cement Pathway Shareweight', a time series that is zero until a pathway is expected to be commercially available and ramps to one), times its levelized cost relative to the cheapest eligible pathway, raised to the logit coefficient. A pathway with a zero shareweight is not eligible and is excluded when finding the cheapest cost. The mandate and requirement parts can assign capacity to a pathway whose own shareweight is still zero.

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, section "Choosing Pathways for New Kilns". Suggested filename: industry-cement-ChoosingPathways.png -->

### Capture Retrofits

Conventional kilns can add carbon capture in two ways. At a campaign-end decision, the retrofit is one of the three outcomes above. In addition, kilns can retrofit partway through a campaign. 'Cement Mid Campaign Retrofit Rate' is a maximum annual share of conventional kiln capacity (5 percent, 'Cement Maximum Mid Campaign Retrofit Rate') times the readiness of the CCS pathway, times a ramp that is zero until the retrofit's full cost is a hurdle percentage (5 percent) below the running cost of the conventional kiln it would replace, and one when it is 20 percent below. Mid-campaign retrofits apply to preexisting and model-run conventional kiln capacity that is not already facing a decision. The retrofitted capacity is taken out of the conventional kilns' decision schedule in proportion, so its scheduled slot passes without pulling other kilns forward. Retrofitted capacity moves to the model-run dry kiln with CCS stock ('Clinker Capacity Added by Capture Retrofits by Pathway') and faces its next decision one campaign after the retrofit.

The retrofit capital cost per ton is the conventional overhaul cost plus the capture plant a new kiln with capture would carry; we assume no additional cost for fitting it to an existing kiln.

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, sections "Capture Retrofits at Campaign End and the Capture Credit Term" and "Adding Capture Partway Through a Campaign". Suggested filename: industry-cement-CaptureRetrofits.png -->

### Capacity Replacement Rule and Kiln Performance Standard

Two policies change which kilns face a decision. The **capacity replacement rule** ('Additional Clinker Capacity Retired per Unit of New Capacity') retires preexisting capacity beyond what the market retires on its own: last year's new capacity times the lever, apportioned across pathways by their share of preexisting capacity, and limited to preexisting capacity that remains in service after this year's decisions ('Clinker Capacity Retired under Replacement Rule by Pathway'). The **kiln performance standard** ('Fraction of Below Standard Clinker Capacity Forced to Decide Each Year') forces a share of the starting capacity that falls below a modern energy-performance standard (input data 'CSBS Cement Share of Start Year Capacity Below Standard'), and has not yet faced a decision, to face its decision each year, ahead of its scheduled slot. Those kilns then follow the ordinary overhaul-or-replace choice.

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, sections "Kilns Reaching Campaign End", "Clinker Capacity Stocks, New Builds, and Production" and "Kiln Performance Standard and Capacity Replacement Rule". Suggested filename: industry-cement-CapacityStocks.png -->

## Pathway Costs

Each pathway has a **levelized cost per ton of clinker** that we use to choose among pathways for new kilns ('Cement Pathway Levelized Cost per Ton of Clinker'):

* capital cost per unit of annual capacity (including capture equipment, after any capital subsidy) times a capital recovery factor over the asset life, divided by expected utilization (capped at the upper bound and floored at 5 percent),
* plus the new-build operating cost,
* minus the expected value of production support (discussed below).

The **capital cost** comes from input data for each pathway ('CPCaOC New Build Capital Cost per Unit Annual Capacity'; overhauls use 'CPCaOC Overhaul Capital Cost per Unit Annual Capacity'), reduced by the R&D lever. For the pathways with capture, we add the capture plant: the generic industry CCS capital cost per ton of annual capacity, times the tons captured per ton of clinker. For the electric kiln with CCS, the capture plant is the direct-separation unit described in "CCS on Cement" below. The capital recovery factor uses the pathway's cost of capital: the industry's weighted average cost of capital, lowered for pathways that qualify for clean equipment financing when the clean equipment cost-of-capital policy is used. The hurdle-rate premium used for small equipment purchases is deliberately excluded, since it is a behavioral parameter for small purchases and not a plant-scale investment criterion.

The **operating cost** per ton of clinker is the sum of:

* kiln fuel and electricity at the industry's fuel prices (after any kiln fuel shift), net of the fuel-price carbon tax on feedstock fuels (which we price through the process CO<sub>2</sub> term instead),
* the process CO<sub>2</sub> per ton times the marginal process emissions carbon tax rate,
* an adjustment to the fuel carbon tax for the marginal carbon price factor,
* the operating cost of carbon capture (from the CCS sector's industry inputs: O&M, transport and storage cost after any storage limit, capture energy, less per-ton subsidies and carbon tax rebates on captured CO<sub>2</sub>),
* minus the value of free allocation per ton, and, for new builds only, plus the part of the capture subsidy that will not be earned over the asset life (because the capture credit pays for a fixed term).

For new builds, the fuel terms are multiplied by the new-build energy intensity ratio ('CNBEIR Cement New Build Energy Intensity Ratio'), because newly built kilns use less energy per ton than the existing fleet. The overhaul continuation cost uses the fleet-typical intensity, since an overhaul does not rebuild a kiln to best available technology.

**Expected production support** is the sum, over the three support programs, of the payment each program offers per ton of clinker, times the share of the asset life that the program pays for. A program that pays for a fixed number of years counts at its present value, discounted at the pathway's cost of capital. The programs are the clean heat production credit (the generic industrial clean heat credit, applied to the kiln's energy), the low carbon cement production credit, and carbon contracts for difference.

<!-- TODO: P2 S3: capital recovery factors are written with ZIDZ and return 0 at a zero cost of capital (not reachable from the web app) -->

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, sections "Operating Costs per Ton of Clinker" and "Cement Pathway Capital Subsidy". Suggested filename: industry-cement-PathwayCosts.png -->

## Kiln Fuel and Energy Use

### Energy Intensity and Fuel Mix

For each pathway, input data ('CEIbPaF Cement Energy Intensity by Pathway and Fuel') gives the energy used per ton of clinker, by fuel. For the electric kilns and alternative chemistry cement, all energy is electricity. For the conventional and CCS dry kilns, we split the thermal energy among coal, natural gas, petroleum fuels and biomass (which in the U.S. data represents alternative fuels such as tires and waste), and add the kiln's electricity.

The fuel mix changes over time with the trend in industry 239's fuel use in the BAU input data. 'BAU Cement Kiln Fuel Mix Index' is each kiln fuel group's (coal, natural gas, petroleum fuels) share of the category's kiln-fuel energy in the BAU input data, relative to its start-year share, so the module follows the same fuel trajectory as the BAU input data (for example, a rising natural gas share). The petroleum group is counted once in the normalizing sums, although two input elements (diesel and residual oil) carry its combined energy. 'Cement Fuel Mix Renormalization Factor by Pathway' then rescales the non-electric fuels so that total thermal energy per ton stays at the input value. Because the index comes from BAU data, the fuel mix is the same in the BAU and policy cases. The module has no fuel choice that responds to prices: the only policy that changes the kiln fuel mix is the kiln fuel shift policy. The pathway choice acts only on kiln types.

Two further adjustments multiply energy and combustion CO<sub>2</sub> through 'Cement Energy Intensity Multiplier by Pathway':

* Newly built capacity uses the new-build intensity ratio. A pathway's multiplier falls as the share of its capacity built during the run grows.
* Overhauled preexisting capacity improves its energy intensity by the 'Percent Improvement in Overhauled Kiln Energy Intensity' lever, in proportion to the share of the preexisting capacity that has been overhauled.

<!-- TODO: P1 N07: CEIbPaF holds the DOE best-practice dry-kiln thermal energy (3.43 MMBtu/t), which MECS 2022 puts higher; the intensity may rise if the input is revised -->

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, section "Kiln Energy Intensity and Fuel Mix". Suggested filename: industry-cement-KilnEnergy.png -->

### Kiln Fuel Shift

The kiln fuel shift policy ('Fraction of Fossil Kiln Energy Shifted') moves a share of the fossil energy the kilns burn to other fuels. The fossil fuels are coal, natural gas, and the petroleum fuels (which in the data carry petroleum coke); the flag 'Cement Kiln Fossil Fuel Flag' marks them. For each pathway and fossil fuel, the energy shifted away is the lever (at its implementation-schedule value) times the fossil energy per ton. The energy shifted in is the sum over source fuels of the energy shifted away from that source times a table of recipient fractions ('CKFSR Cement Kiln Fuel Shift Recipient Fractions'), which says, for each source fuel, which fuel replaces it. The post-shift intensity ('Cement Energy Intensity by Pathway and Fuel after Kiln Fuel Shift') is the original intensity less energy shifted away plus energy shifted in, and it is floored at zero. In the U.S. data, every fossil fuel goes to the biomass element, which stands for alternative fuels (a thermal substitution rate). Other regions can route fuels differently, for example some natural gas to hydrogen, by editing the table. The post-shift intensity feeds the kiln's costs, its combustion CO<sub>2</sub> and its energy use.

### Link to Industry Fuel Use

The module's fuel use is added to the generic industry 239 fuel use. We add each fuel's energy for energy purposes ('Cement Module Fuel Added to Industry 239 Energy Use by Fuel Type') into the generic equipment energy structure for category 239, spread across process end uses by the cement energy-use process shares ('Cement Energy Use Process Shares'). Feedstock energy (for example petroleum coke that the input data files as feedstock) goes to industrial fuel use for non-energy purposes ('Cement Module Fuel Added to Industry 239 Feedstock Use by Fuel Type'). Industry fuel use then drives fuel costs, fuel taxes, the electricity demand shown on the [Cross-Sector Totals](cross-sector-totals) sheet, and hydrogen demand.

Three exceptions keep the totals consistent:

* We add a fuel to category 239 only if the category's input data contains that fuel ('Boolean Cement Fuel Present in Industry 239 Input Data'). Adding a fuel the data lacks would create energy that was not in the start-year totals. Energy of any fuel the data does not carry stays inside the module, and the diagnostic 'Cement Module Fuel Not Added to Industry 239 Fuel Use This Year' reports it. In the U.S. data, this applies to biomass (alternative fuels).
* Hydrogen is the exception to that rule. The module adds hydrogen kiln fuel in full, because it exists only when the fuel shift policy creates it, so adding it does not disturb the start year, and doing so lets the hydrogen sector see the demand. 'Output Cement Sector Hydrogen Demand' reports industry 239's total hydrogen use, which includes it.
* Natural gas also includes the heat for processing substitute materials ('Cement SCM Production Energy This Year').

<!-- TODO: P2 C4: shifted-in biomass is dropped from industry fuel use, spending and biomass demand where 239's input data has no biomass (about 70 TBtu at a 30% shift in the U.S.) — prose changes if corrected -->

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, section "Adding Cement Fuel Use to Industry 239" (and "Cement Energy Use and Process CO2 Emissions"). Suggested filename: industry-cement-FuelToIndustry239.png -->

## CO<sub>2</sub> from Cement Kilns

### Calcination and Fuel Carbon (Process CO<sub>2</sub>)

Process emissions in cement come from calcination: heating limestone (calcium carbonate) breaks it into lime and CO<sub>2</sub>. Input data ('CCF Calcination CO2 Factor by Pathway') gives the calcination CO<sub>2</sub> per ton of clinker for each pathway. In the U.S. data it is about 0.51 tons CO<sub>2</sub> per ton of clinker for the conventional and electric kilns (EPA's lime content of clinker), about 5 percent of that for the pathways with capture, and zero for alternative chemistry cement.

The module also books some fuel CO<sub>2</sub> with the process emissions, to make carbon pricing and capture treat it correctly. 'Cement Fuel Carbon Booked as Process CO2 per Ton of Clinker by Pathway' is the CO<sub>2</sub> of kiln fuel that the input data classes as feedstock (which in the U.S. is petroleum coke), at industry 239's CO<sub>2</sub> factor for each fuel ('Cement Fuel CO2 Emissions Intensity', the same factors that kiln combustion CO<sub>2</sub> uses), plus two corrections: petroleum coke is emitted at its own emission factor instead of the factor of the generic petroleum fuel element it is filed under, and the fossil share of alternative fuels (80 percent in the U.S. data, from tires, plastics and used oil) is emitted at a waste-fuel factor and booked here because the alternative-fuel energy is not added to industry 239's fuel use.

'Cement Process CO2 Intensity per Ton of Clinker by Pathway' is the calcination factor after raw meal substitution (see below) plus this fuel carbon, net of capture. 'Cement Process CO2 Emissions' multiplies production by the net intensity plus the captured tons, so it is gross process CO<sub>2</sub> before capture. The CCS sector subtracts the captured tons once (see below). The module does not apply the energy-intensity multiplier to the fuel-carbon part of process CO<sub>2</sub>.

<!-- TODO: P2 C3: cement process CO2 lacks the energy-intensity multiplier on its fuel-carbon part (under 1% of cement CO2) — prose changes if corrected -->

### Raw Meal Substitution

Raw meal is the ground rock mixture fed to the kiln, mostly limestone. The lever 'Fraction of Limestone in Raw Meal Replaced by Non Carbonate Materials' sets the share of that limestone replaced by materials that already contain lime but no carbonate, such as steel slag. Less limestone breaks down in the kiln, so calcination CO<sub>2</sub> falls by the same share. The setting (default 0, which is off) is multiplied by its policy implementation schedule value in 'Fraction of Limestone in Raw Meal Replaced by Non Carbonate Materials This Year'. The policy design is described on the [Blended Cement and Raw Meal Substitution](blended-cement-and-raw-meal) page.

'Cement Calcination CO2 Factor after Raw Meal Substitution' is the calcination factor of each pathway times one minus the replaced fraction. It replaces the input factor in three policy-side equations: the process CO<sub>2</sub> intensity per ton of clinker, the same intensity for new builds, and the process CO<sub>2</sub> captured per ton of clinker on the capture pathways. The BAU twins keep the input factor. The capture fraction is a ratio of input factors, so it does not change. The lever acts on every pathway that calcines limestone, including the capture pathways (whose remaining calcination CO<sub>2</sub> and captured process CO<sub>2</sub> both fall), and does nothing for alternative chemistry cement, whose factor is zero. Because capture capital and operating cost are charged per captured ton, fewer captured process tons per ton of clinker also change the capture cost per ton of clinker.

'Limestone Replaced in Raw Meal This Year' is the replaced fraction times clinker production on all pathways except alternative chemistry cement, times the dry kiln's calcination CO<sub>2</sub> per ton of clinker, converted to tons of limestone by the ratio of the molar masses of calcium carbonate and CO<sub>2</sub> (100.09 over 44.01, 'Metric Tons of Limestone per Metric Ton of Calcination CO2'). It counts the limestone as pure calcium carbonate, so the rock replaced is a little more. 'Raw Meal Substitute Net Cost This Year' is this tonnage times the input net cost per ton of limestone replaced ('CRMSC Raw Meal Substitute Net Cost per Ton of Limestone Replaced'), the price of the replacement material less the limestone no longer quarried. It is added to 'Cement Substitute Material Net Cost This Year' and booked like the other substitute material costs. The model credits no kiln fuel saving. The slag used here is a different stream from the ground slag in "Slag and Fly Ash Supply", and the module does not limit it to the region's steel output.

In the U.S. data, the net cost is about 0.76 dollars per metric ton of limestone replaced (2012 dollars): steel slag and air-cooled blast furnace slag sold for about 11 dollars per ton in 2025, against about 10 dollars for limestone from the plant's own quarry, with one ton of slag assumed to replace one ton of limestone. It could be either sign locally (CRMSC About tab).

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, the raw meal block beside process CO2 showing 'Fraction of Limestone in Raw Meal Replaced by Non Carbonate Materials This Year', 'Cement Calcination CO2 Factor after Raw Meal Substitution', 'Limestone Replaced in Raw Meal This Year', 'Raw Meal Substitute Net Cost This Year'. Suggested filename: industry-cement-RawMeal.png -->

### Combustion CO<sub>2</sub>

Kiln combustion CO<sub>2</sub> per ton ('Cement Kiln Combustion CO2 per Ton of Clinker by Pathway') is the sum over fuels of the post-shift energy per ton, times the share that is not feedstock, times the fuel's combustion emission intensity for industry 239. It counts only fuels present in the industry's input data, to match the energy that is added to industry fuel use. Combustion CO<sub>2</sub> for the cement part of the category ('Cement Kiln Combustion CO2 Emissions') is production times the energy multiplier times this intensity. It is energy-related CO<sub>2</sub> and is taxed like any industrial fuel emission.

### How the Module Connects to Process Emissions

Category 239's process CO<sub>2</sub> before capture ('Process Emissions before CCS') is the generic calculation applied to the non-cement residual, plus the module's cement process CO<sub>2</sub>. The residual stays on the exogenous business-as-usual process emissions series for the category ('BPE BAU Process Emissions') less the cement part, and the generic process emissions policies (marginal abatement cost curves, feedstock shifting and production scaling) act only on the residual. The cement part carries the policy-driven change in production through the module's own demand chain.

We define the cement part of the start-year process CO<sub>2</sub> as the module's BAU process CO<sub>2</sub>, capped at the category total ('Cement Carveout Share of Process CO2'). The generic process emissions policy for cement measures does not act on the residual. The cement measures lever is the clinker substitution lever described above, and cement process CO<sub>2</sub> responds to it only through the module.

### CO<sub>2</sub> Intensity Reporting

We report fleet CO<sub>2</sub> per ton of clinker and per ton of cement, 'Cement Fleet Net CO2 Intensity per Ton of Clinker' and '...per Ton of Cement': taxable CO<sub>2</sub> after capture ('Cement Taxable CO2 after Capture', process plus combustion CO<sub>2</sub> less captured tons) divided by clinker production or by domestic cement production. These intensities are in kilograms of CO<sub>2</sub>e per metric ton, and the intensity limits and standard levels use the same unit. We also calculate net intensity for each pathway per ton of clinker and per ton of cement ('Cement Pathway Net CO2 Intensity per Ton of Clinker' and '...per Ton of Cement'). The per-ton-of-cement figure uses last year's clinker ratio, because this year's ratio depends on the procurement choice, which depends on this value through the kiln costs. The intensity standard, procurement and the production credit test kilns and the fleet against these intensities, and the standard's limit is set relative to the start-year fleet value. All are direct emissions: they exclude the upstream emissions of electricity and of substitute materials.

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, sections "CO2 per Ton of Clinker" and "CO2 per Ton of Cement". Suggested filename: industry-cement-CO2Intensity.png -->

## CCS on Cement

Two pathways carry carbon capture. The capture fraction ('Cement Pathway CO2 Capture Fraction') is derived from the calcination factors: it is the gap between the conventional kiln's calcination factor and the capture pathway's, as a share of the conventional factor. In the U.S. data it is 95 percent. We apply the capture fraction to the calcination CO<sub>2</sub>, the fuel carbon booked as process CO<sub>2</sub>, and the kiln combustion CO<sub>2</sub>. The capture plant treats the kiln's whole flue gas as one stream.

* **Dry kiln with CCS** uses the generic industry CCS cost inputs (amine-type capture): capital cost per ton captured, O&M, capture energy, and transport and storage.
* **Electric kiln with CCS** uses direct separation. Electric heating leaves the calcination gas nearly pure CO<sub>2</sub>, so it needs only purification and compression. Input data ('CDSC Direct Separation Capture Unit Capital Cost', '...Operating Cost' and '...Electricity') replaces the generic capital, operating cost and capture energy for these tons.

The module books the capture capital through its own capital cost ('Cement Pathway Equipment Capital Cost'). The CCS sector books everything else: the captured tons are added to category 239's sequestered process and energy-related CO<sub>2</sub> ('Cement Process CO2 Captured by Pathway Capture' and 'Cement Combustion CO2 Captured by Pathway Capture'), so transport and storage costs, per-ton subsidies, O&M, capture energy and the carbon tax rebate on captured CO<sub>2</sub> flow through the same machinery as other industrial CCS and are booked once. Before it sizes new capture equipment spending, the CCS sector subtracts this year's change in the module's captured tons ('Cement Module Change in CO2 Captured by Emissions Type') from the growth in sequestered CO<sub>2</sub>, because the module's capital already pays for that equipment. The stock that growth is measured against ('Last Year Potential Pollutants Sequestered by Industry Sector') grows only by the reduced amount, so the module's tons count as growth in the following year, and the CCS sector books capture equipment for them at the generic cost. <!-- TODO: P2 K3: this second capital charge, one year late, is confirmed from the 9858f25e equations and is not intended, per the variable comments. Delete the sentence if the equation is corrected --> The generic industry CCS fraction applies only to the residual of category 239, so cement kilns are captured only through the CCS pathways. See the [CCS](ccs) page for the generic structure.

Captured process CO<sub>2</sub> earns no carbon tax rebate, because the process carbon tax is charged on emissions after capture. Captured combustion CO<sub>2</sub> earns a rebate at the carbon tax rate on fuel.

The capture subsidy (a per-ton industry CCS subsidy, which in the U.S. EPS represents the 45Q tax credit) pays for a limited number of years. For choices over a long asset life, 'Cement CCS Subsidy Share Earned over Asset Life by Pathway' calculates how much of an every-year payment the term is worth at the pathway's cost of capital, and 'Cement CCS Subsidy Not Earned per Ton of Clinker by Pathway' adds back the part that will not be earned. The BAU twin of this share ('BAU Cement CCS Subsidy Share Earned over Asset Life by Pathway') discounts at the BAU cost of capital for industry 239, so policies that change the cost of capital do not move BAU cement costs.

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, section "Direct-Separation Capture on Electric Kilns". Suggested filename: industry-cement-DirectSeparation.png -->

## Carbonation: CO<sub>2</sub> Uptake by Cement

Concrete and mortar absorb CO<sub>2</sub> from the air over their lives as the lime in cement carbonates. The EPS calculates this uptake from the cement used each year, tracking each year's cement as a cohort (a "vintage"). It always reports the uptake ('Output Cement Carbonation CO2 Uptake'). A control setting, 'BICCUiT Boolean Include Cement Carbonation Uptake in Totals', decides whether the uptake also counts against total emissions. The default is off, because national greenhouse gas inventories do not estimate carbonation uptake and leaving it out keeps EPS totals comparable with them.

We calculate it in four steps.

1. **Carbonatable CO<sub>2</sub> per ton of clinker.** Input data ('CCUP Carbonatable CO2 per Ton of Clinker by Pathway') gives the CO<sub>2</sub> that cement made from a ton of clinker can in principle take back, which equals the calcination CO<sub>2</sub> of the conventional kiln (and zero for alternative chemistry cement). 'Cement Carbonatable CO2 per Ton of Clinker Consumed' averages this over the clinker consumed: the clinker produced in the region (weighted by pathway) for the domestic share of demand, and the conventional-kiln value for the net import share.
2. **Carbonatable CO<sub>2</sub> placed each year.** 'Cement Carbonatable CO2 Placed This Year' is total clinker demand times the carbonatable CO<sub>2</sub> per ton, divided between concrete and mortar by the share of cement used in each (input data 'CCUP Share of Cement by Use', a time series back to 1950).
3. **Cohort stock.** 'Cement Carbonatable CO2 in Place by Vintage' holds this CO<sub>2</sub> by year placed and use. The stock starts from historical clinker consumed by vintage (input data 'HCCbV Historical Clinker Consumed by Vintage'), times the carbonatable CO<sub>2</sub> of the conventional kiln and the use share in the vintage's year. The modeled vintages begin in 1950.
4. **Uptake.** Each cohort has a cumulative uptake fraction that depends on its age: the in-service uptake share for the use (concrete: 16.1 percent; mortar: 75 percent, in the U.S. data) times the square root of age divided by the in-service uptake time, capped at one, plus an end-of-life uptake share once the cohort passes its service life (concrete: 1.5 percent in the U.S. data, after 65 years). The square-root form follows the diffusion of CO<sub>2</sub> into the material; mortar, a thin layer, carbonates in about a year. 'Cement Carbonation CO2 Uptake' sums, over cohorts and uses, the carbonatable CO<sub>2</sub> in place times the increase in the cumulative fraction during the year.

Where it is booked: we subtract the uptake, times the control setting, from CO<sub>2</sub> in the Geoengineering sector's pollutant emissions, next to CO<sub>2</sub> removed by direct air capture and enhanced rock weathering. With the setting on, it therefore appears as carbon dioxide removal in the Geoengineering sector's emissions and in the economy's total emissions, in both the BAU and policy cases. The uptake carries no costs. See the [Geoengineering](geoengineering) page.

<!-- TODO: dealer-mortar share and the mortar share of cement use are the largest uncertainties in the U.S. carbonation inputs (CCUP About tab); confirm wording before publishing -->

<!-- SCREENSHOT NEEDED: View "Geoengineering" in EPS.mdl 5.0.0, the cement carbonation band showing 'Cement Carbonatable CO2 Placed This Year', 'Cement Carbonatable CO2 in Place by Vintage', 'Cement Carbonation Cumulative Uptake Fraction', 'Cement Carbonation CO2 Uptake', 'BICCUiT Boolean Include Cement Carbonation Uptake in Totals'. Suggested filename: industry-cement-Carbonation.png -->

## Cement Cash Flows

The module feeds the generic industry cash flow calculations described on the [Industry & Agriculture Sector (cash flow)](industry-ag-cash) page. Specifically:

* **Fuel and electricity.** Because the module's fuel use is added to industry 239's fuel use, fuel purchases, fuel taxes and electricity expenditures are booked by the generic fuel-cost calculations.
* **Capital.** 'Cement Pathway Equipment Capital Cost' is new capacity times the capital cost including capture equipment, plus overhauled capacity times the overhaul cost, plus capture retrofits times the retrofit cost. The calcined clay plant capital is added to it. The total joins the industry's new equipment capital cost (the capital booking stays gross of any subsidy). We then calculate financing with a loan proxy: the annuity factor for electric equipment at the high-temperature heat end use (a deliberate proxy), times the capital cost, times the share of industry capital that is financed. Repayment cohorts expire after the industry repayment period. A second set of repayments, computed with the business-as-usual financing terms (the unsubsidized rate), is tracked alongside so the generic financing calculation can separate the effect of financing policies.
* **Capital subsidy.** 'Cement Pathway Capital Subsidy Rate' is the BAU subsidy input, plus the policy lever, plus the generic clean industrial heat investment subsidy rate for pathways that qualify (the electric kilns and alternative chemistry cement). 'Cement Pathway Investment Subsidy Amount Paid' is the rate times the gross capital cost of new capacity, plus the same for capture retrofits. The government pays it, and the subsidy lowers the capital the investor weighs in the choice.
* **Production support.** The three support programs pay per ton of clinker produced on the supported capacity, for each program's term. 'Cement Production Support Paid by Program' sums, over pathways, the capacity still within its term (capped at the capacity built during the run), times the share of it that is producing, times the payment per ton. Capacity counts for exactly its program term. Carbon contract for difference payments use the average strike price of the contracts paid this year (the cohorts within their term), because each year's new contracts are signed at that year's strike price. Government pays all of these.
* **Procurement premium.** Low-carbon procurement raises the cost of the cement bought. The government's share ('Share of Low Carbon Cement Premium Paid by Government') of the premium per ton of clinker times the low-carbon clinker volume procured is a government payment. The private share is a transfer among cement buyers and makers inside the nonenergy industries and is not booked.
* **Where these payments go.** The changes in the pathway capital subsidy, the production support and the procurement premium each enter the government's cash flow by cash flow type, the industry sector's change in government subsidy amount paid, and its subsidy payments by ISIC code, alongside the generic industrial clean heat subsidies.
* **Output-based allocation.** The carbon tax rebate from output-based allocation reduces the carbon cost passed through to cement buyers (see the mechanism below).
* **Substitute materials.** The net cost of substitute materials adds to industry 239's miscellaneous expenditures, which feeds its unit-cost price signal, and is booked as revenue to the quarrying industry (ISIC 08) as a simplification.
* **Border fee.** See "Cement Border Fee."

<!-- TODO: P2 M3: border fee revenue and the steel buyer premium are missing from the ISIC expenditure ledger — check whether the cement border fee wording needs a caveat if corrected -->

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, sections "Financing Cement Pathway Equipment (policy, unsubsidized-rate, and BAU lanes)", "Production Support Paid for a Fixed Term" and "Payments for Clean Materials and the Border Fee". Suggested filename: industry-cement-CashFlows.png -->

## Policy Levers and How They Act in the Module

Each lever acts through a mechanism described above. The policy lever pages describe the policy design; here we describe what the lever changes in the model. Most levers have a "This Year" variable that multiplies the lever setting by its policy implementation schedule value; the contract and credit durations, the border fee's full-intensity switch and the marginal carbon price factor are used as set.

* **Cement Clinker Substitution** ('Fraction of Cement Measures Achieved'). A share of the full substitution potential (BAU ratio down to the minimum achievable ratio), capped at the share of that potential available in the year. It lowers the clinker-to-cement ratio (see above), and so clinker demand, calcination CO<sub>2</sub>, kiln fuel and cement electricity. It adds substitute heat, calcined clay plant capital and material cost, and can draw on slag and fly ash up to their supply (see above). See the [Cement Clinker Substitution](cement-clinker-substitution) page.
* **Minimum Blended Cement Share** ('Minimum Blended Cement Share', 0 to 1, default 0) and **Additional Non Clinker Content of Portland Cement** (0 to 0.3, default 0). They set the mix of cement types sold, which gives a clinker content per ton of cement and a clinker substitution fraction (see "Cement Types"). Each follows its own implementation schedule (the blended cement and Portland additions schedules). See the [Blended Cement and Raw Meal Substitution](blended-cement-and-raw-meal) page.
* **Cement Raw Meal Substitution** ('Fraction of Limestone in Raw Meal Replaced by Non Carbonate Materials', 0 to 0.3, default 0). Lowers calcination CO<sub>2</sub> per ton of clinker and books a net material cost (see "Raw Meal Substitution"). It follows its own implementation schedule.
* **Reduce Cement Content of Concrete** ('Percent Reduction in Cement Content of Concrete'). Reduces cement demand directly. It follows the same implementation schedule as clinker substitution. We also pass the cut to the input-output model as a reduction in the inputs that other industries buy from category 239, at the cement share of that category's output.
* **Cement Pathway Capital Subsidy** ('Perc Subsidy for Cement Pathway Capital Cost'), by pathway. Lowers the capital in the levelized cost of the selected pathway; government pays the share.
* **R&D for pathway capital cost** ('RnD Cement Pathway Capital Cost Perc Reduction'), by pathway. Reduces the new-build and overhaul capital of the selected pathway.
* **Cement Pathway Mandate** ('Minimum Share of New Clinker Capacity by Pathway'), by pathway. A floor on the share of new capacity built on that pathway; cost-driven choice applies to the rest. It can assign capacity to a pathway before its shareweight has opened.
* **Cement Carbon Contract for Difference** ('Cement CCfD Strike Price', with 'Cement CCfD Contract Length' and the two-sided share 'CCTS Cement CCfD Two Sided Share'). New kilns, and capture retrofits, on pathways that abate CO<sub>2</sub> relative to the conventional kiln sign a contract that pays the gap between the strike price and the carbon price the kiln already faces, and the per-ton capture credit counted as other support, times the tons abated per ton of clinker, for the contract length. If the carbon price rises above the strike, a two-sided contract pays the excess back (scaled by the two-sided share), and other support is never clawed back. The expected payment lowers the pathway's levelized cost.
* **Low-Carbon Cement Production Tax Credit** ('Low Carbon Cement Production Tax Credit', with its duration). A credit per ton of cement for kilns whose direct CO<sub>2</sub> per ton of cement is at or below a limit ('LCCL Low Carbon Cement Credit CO2 Limit per Ton of Cement'), converted to a credit per ton of clinker with last year's clinker ratio. Expected value counts in the levelized cost; the credit is paid for its duration.
* **Low-Carbon Cement Procurement** ('Fraction of Cement Demand Purchased under Low Carbon Procurement'). Buyers commit to a share of demand as cement at or below a CO<sub>2</sub> limit per ton ('LCPL Low Carbon Procurement CO2 Limit per Ton of Cement'). For each pathway we find the highest clinker ratio at which blended cement meets the limit (counting the CO<sub>2</sub> of the substitute). A pathway that would need less than 50 percent clinker ('Minimum Clinker Ratio of Blended Low Carbon Cement', about the clinker content of LC3-50 cement) is not an option. Pathways that can meet the limit are options; their cost per ton of cement is the clinker at levelized cost (running cost for the conventional kiln, which blends in existing plants), plus the substitute at its full cost (cost and CO<sub>2</sub> per ton of the substitute mix expected by procurement, which moves last year's unmet slag and fly ash to calcined clay). The procured share is split among options by the relative-cost logit, without shareweights. Blending raises the substitution fraction (see above); it competes with the other three drivers and does not add to them. Any clinker that must come from clean kilns raises the required low-carbon share of new capacity, in proportion to the volume not covered by last year's low-carbon production.
* **Cement Carbon-Intensity Standard** ('Cement CO2 Intensity Standard'). Sets a limit on direct CO<sub>2</sub> per ton of cement as a percent below the start-year fleet intensity. The gap between last year's fleet intensity and the limit is first closed by clinker substitution, up to the available potential, and any remaining gap raises the required low-carbon share of new capacity. The standard does not force retirements.
* **Cement Kiln Fuel Shift** ('Fraction of Fossil Kiln Energy Shifted'). See "Kiln Fuel Shift."
* **Cement Kiln Performance Standard** ('Fraction of Below Standard Clinker Capacity Forced to Decide Each Year') and **Cement Overhauled Kiln Efficiency** ('Percent Improvement in Overhauled Kiln Energy Intensity'). The first forces below-standard kilns to face their decision early; the second lowers the energy intensity of preexisting capacity that is overhauled. They have separate implementation schedules (the kiln standard schedule and the overhaul efficiency schedule).
* **Cement Capacity Replacement Rule** ('Additional Clinker Capacity Retired per Unit of New Capacity'). Retires preexisting capacity alongside new capacity.
* **Cement Pollution Border Fee.** See "Cement Border Fee."
* **Output-based allocation and the marginal carbon price.** The generic free allocation share for category 239 ('Free Allocation Share by Industry Category') determines the 'Cement Carbon Price Allocation Fraction'. The module calculates a benchmark value ('Cement Allocation Benchmark Value': the benchmark CO<sub>2</sub> per ton of clinker ('CABI Cement Allocation Benchmark Intensity'), times clinker production, times the carbon tax rate and the share of the industry subject to it). The rebate ('Cement Carbon Tax Rebate from Output Based Allocation') is the allocation fraction times the smaller of this benchmark value and the carbon tax liability on net emissions. It lowers the carbon cost passed through to cement buyers. In the pathway choice, free allocation appears as a per-ton credit based on the benchmark, which does not depend on the kiln's own emissions, so the carbon price at the margin is unchanged. 'Marginal Carbon Price Factor for Cement' scales the carbon price the pathway choice and overhaul decision see (the process emissions tax rate and fuel tax term), without changing the taxes actually paid. It is 1 for a carbon tax and for benchmark-based allocation systems, where every marginal tonne pays the full price.

<!-- TODO: P2 i05#133: when 'Marginal Carbon Price Factor for Cement' is below 1 it discounts the whole carbon price including BAU, so policy minus BAU re-prices BAU carbon (inert in the U.S., where BAU carbon tax is zero) — prose changes if corrected -->

<!-- TODO: web app unit label for 'Low Carbon Cement Production Tax Credit' reads $/metric ton CO2e, while the .mdl units are currency per metric ton of cement; reconcile -->

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, sections "Required Low-Carbon Share of New Kilns", "Carbon Contract for Difference Payments", "Clean Heat and Low-Carbon Production Credits", "Low-Carbon Procurement and Blended Cement", "Cement Carbon-Intensity Standard" and "Output-Based Allocation of the Carbon Price". Suggested filename: industry-cement-PolicyLevers.png -->

## How the Module Connects to the Generic Industry 239 Structure

Category 239 is cement plus lime, gypsum and ceramics. To model cement in detail without double counting, we divide the category's start-year energy, feedstock and process CO<sub>2</sub> into a cement part (computed by the module) and a residual (left on the generic structure).

* **Energy.** For each fuel, 'Cement Carveout Share of Energy by Fuel' is the module's start-year energy (from input data only) divided by the category's start-year energy from the BAU input data, capped at one. It is frozen at the start year: the residual is a fixed set of plants and should not shrink or grow because cement's trajectory changes. We scale the category's process end uses by one minus this share, so that the whole generic equipment structure (output apportionment, equipment stocks, purchases, capital, the fuel choice for new equipment) represents only the residual. Nonprocess end uses keep the full category energy. We also scale the calibrated fuel-choice shareweights for the residual by one minus the share (normalized within each process), so that the residual's equipment turnover does not drift back toward the full category's fuel mix. The module's own fuel use is then added back, as described in "Link to Industry Fuel Use."
* **Feedstock.** The same split applies to category 239's feedstock use ('Cement Carveout Share of Feedstock by Fuel'). The residual feedstock ('BAU Cement Residual Feedstock Use') scales with the category's production change; the module's feedstock (petroleum coke) is added on top.
* **Process CO<sub>2</sub>.** See "How the Module Connects to Process Emissions."
* **Production and trade.** The generic production-change calculations for category 239 apply to the residual; the module computes cement demand and trade itself, then reports the blended import shift back for the input-output model.
* **Capture.** Generic industry CCS applies to the residual; the module's own capture is added to the CCS sector's sequestered tons.
* **Policies that act only on the residual.** Because the module's fuel is added after the generic equipment structure, generic industry policies on fuel shifting, electrification, efficiency standards, feedstock shifting and early retirement for category 239 act on the residual (lime, gypsum, ceramics), not on the cement kilns. The levers described above are how policy reaches the kilns. The carbon tax acts on both.

<!-- TODO: G44: the module's kiln fuel joins industry 239 energy use before the generic measure steps ('Industrial Equipment Energy Use by Fuel Type and Process before Waste Heat Recovery'), so 'WHR Measure Energy Use Multiplier' and 'Efficiency Measure Energy Use Multiplier' for 239 also scale kiln fuel, on top of the module's own efficiency lever (confirmed from the 9858f25e equations; small, a design question) -->
* **Cost of capital.** The module uses the industry's cost of capital directly. In the pathway choice, the generic clean industrial equipment cost-of-capital policy reaches the module only for pathways that qualify for clean equipment financing. The financing repayments, however, use the generic annuity factor for electric equipment at the high-temperature heat end use as a proxy (see "Cement Cash Flows"), and that factor carries the same policy, so it lowers the financing cost of all cement pathway capital, including conventional kilns, when electricity is eligible.

<!-- SCREENSHOT NEEDED: View "Industry - Cement" in EPS.mdl 5.0.0, sections "Carving Cement Out of Industry 239 Input Data" and "Cement Content Lever Hand-off to the Input-Output Model". Suggested filename: industry-cement-Carveout.png -->

## Input Data

The inputs for the module are in `InputData/indst/_cement`. Each workbook's About tab lists its sources. In the U.S. EPS they are:

| Input | Description | U.S. source |
| --- | --- | --- |
| BCD | BAU cement demand (apparent consumption), 2021-2025 history and growth index | USGS *Mineral Commodity Summaries 2026: Cement*; EIA *Annual Energy Outlook 2026*, Table 23 (growth index) |
| BCtCR | BAU clinker-to-cement ratio | USGS *Mineral Commodity Summaries 2026: Cement* |
| MACtCR, CSPAbY | Minimum achievable clinker-to-cement ratio; share of substitution potential available by year | EI judgment, anchored on Portland Cement Association, *Roadmap to Carbon Neutrality* (January 2024 update) and GCCA *Concrete Future* roadmap (2021) |
| BFoCDMbNI | BAU share of clinker demand met by net imports | USGS *Mineral Commodity Summaries 2026: Cement* |
| CSoIO | Cement share of industry 239 output | USGS *Mineral Commodity Summaries 2024: Cement*; BLS CPI-U for deflation; EPS internal output data |
| SYCPbP, SYCCU | Start-year clinker production by pathway; start-year capacity utilization | USGS *Mineral Commodity Summaries 2026: Cement* |
| CULB, CUUB | Utilization lower and upper bounds | USGS *Minerals Yearbook*, Cement chapter, Table 5 |
| CRBWvT | Replacement blend weight versus tightness | Calibrated to start-year utilization (SYCCU, CULB, CUUB); see About tab |
| CPPL | Campaign length (investment cycle) | IEA, *Achieving Net Zero Heavy Industry Sectors in G7 Members* (2022); ECRA and CSI technology papers (2017) |
| CPAL | Asset life for capital recovery | DOE NETL, *Analysis of Carbon Capture Retrofits for Cement Plants* (DOE/NETL-2023/3856) |
| CPRS | Preexisting capacity decision schedule | Princeton Net-Zero America, Annex K (2021) |
| CRSW | Overhaul shareweight (calibrated to a 2026-2050 dry kiln overhaul share of 0.485; 0.092973) | Princeton Net-Zero America Annex K; USGS *Minerals Yearbook*; calibration to fleet age |
| CPSW | Pathway commercial-readiness shareweights | DOE *Pathways to Commercial Liftoff: Low-Carbon Cement* (2025); World Economic Forum *Net-Zero Industry Tracker 2024: Cement* |
| CPCaOC | New-build and overhaul capital cost per unit annual capacity | ECRA *Technical Report TR-042/2009* and IEA *Cement Technology Roadmap* (dry kilns); Vattenfall and Cementa, *CemZero* (2018) (electric kiln); DOE *Pathways to Commercial Liftoff: Low-Carbon Cement* (2025) (alternative chemistry); overhaul cost built up from component costs (see About tab) |
| CNBEIR, CEIbPaF | New-build energy intensity ratio; kiln energy by pathway and fuel | DOE Advanced Manufacturing Office, *Bandwidth Study on Energy Use and Potential Energy Savings Opportunities in U.S. Cement Manufacturing* (2017); PCA 2023 Labor-Energy Input Survey; Vattenfall and Cementa, *CemZero* (2018); EPS BIFU input file |
| CCF | Calcination CO<sub>2</sub> factor by pathway | EPA *Inventory of U.S. Greenhouse Gas Emissions and Sinks*, Cement Production chapter; DOE NETL (capture rate) |
| CDSC | Direct separation capture capital, operating cost and electricity | Cementa and Vattenfall *CemZero* (2018); Calix LEILAC techno-economic summary (2021) |
| CTI | Clinker content of Portland and blended cement; BAU blended share by year | USGS *Mineral Industry Surveys: Cement* (2026); PCA industry-average environmental product declarations (2019 data, revised 2026); EI judgment for BAU shares after 2025 and for the clinker content of slag, fly ash and pozzolan blends |
| CSMI | Substitute material share of the mix by year, heat per ton, non-energy cost per ton by material; avoided clinker non-fuel cost | RMI *The Business Case for LC3* (2024); USGS *Mineral Commodity Summaries 2026* (clays, crushed stone, iron and steel slag, pumice); DOE *Pathways to Commercial Liftoff: Low-Carbon Cement* (2025); UN Comtrade (granulated slag); RILEM TC 282-CCL (2022); CEMCAP D4.6 and IEAGHG 2013/19 |
| CSCC | Calcined clay plant capital cost | LeadIT calcined clay analysis (2026); Cementos Argos Rio Claro line (Global Cement) |
| CBSS | Slag and fly ash ground into cement per ton of cement; additional slag and fly ash supply by year | USGS *2019 Minerals Yearbook: Cement*; USGS *Mineral Commodity Summaries 2026: Iron and Steel Slag*; American Coal Ash Association 2023 production and use survey news release; UN Comtrade (check only) |
| CRMSC | Net cost per ton of limestone replaced in raw meal | USGS *Mineral Commodity Summaries 2026: Iron and Steel Slag*; DOE *Pathways to Commercial Liftoff: Low-Carbon Cement* (2025); BLS CPI-U |
| CKFSR | Kiln fuel shift recipient fractions | GCCA *Concrete Future* roadmap (2021); ECRA and CSI technology papers (2017) |
| CSBS | Share of start-year capacity below the performance standard | PCA *Environmental Product Declaration* (2023); LBNL *Energy Efficiency Improvement and Cost Saving Opportunities for Cement Making* |
| BCPCS | BAU pathway capital subsidy | Canary Media on DOE award terminations (2025) |
| CCTS | Share of CCfDs that are two-sided | German BMWK funding guideline for climate protection contracts (2024); Netherlands RVO SDE++ (2024) |
| LCPL, LCCL | CO<sub>2</sub> limits for procurement and the production credit | U.S. GSA low embodied carbon material requirements (2023); PCA industry EPD; EPA cement carbon intensities (2019); New Mexico House Bill 153 (2026) |
| CABI | Allocation benchmark intensity | EPA *U.S. Cement Industry Carbon Intensities (2019)*; EU Implementing Regulation 2026/1412 |
| CIBP | Import CO<sub>2</sub> intensity, delivered price, elasticity, adjustment time, reachable share | USGS *Mineral Commodity Summaries 2026*; EC Joint Research Centre (2023); BLS CPI-U |
| CCUP, HCCbV | Carbonation parameters; historical clinker consumed by vintage | Xi et al., *Nature Geoscience* 9 (2016); USGS Data Series 140; EPA GHG inventory; KIT critical review of carbonation uptake (2021) |
| BICCUiT | Control setting: include carbonation uptake in totals | EPS control setting (default off) |
| IELC | Industrial equipment logit coefficient (shared with other industry choices) | See the IELC About tab |

The CRSW overhaul shareweight is a calibration setting: it is chosen so that the BAU overhaul share of dry kiln capacity matches a target, and must be re-solved when the cost inputs it multiplies change. The tight U.S. calibration of several inputs (tightness weight, overhaul shareweight, kiln fuel intensity) means a new region needs those inputs recalibrated, not just replaced. The CRBWvT workbook has a region selector, but the non-U.S. rows hold uncalibrated placeholders.

<!-- TODO: P1 N09: CRBW's k does not give its stated target (0.8091 rather than 0.7964) and SYCCU/SYCPbP follow the 2025 estimate not the 2024 convention (both still true on 9858f25e); CRSW was re-solved on current inputs and must be re-solved again whenever the capital cost, campaign length or choice inputs change — prose changes if the inputs are revised -->

<!-- TODO: P1 N25: the U.S. allocation benchmark is the EU grey clinker value (0.693, then 0.656); the U.S. median is 0.838 — design call for staff -->

<!-- TODO: P1 N08: the BAU clinker ratio path (0.829 in 2025 to about 0.809 in 2050) is an EI judgment; AEO holds it near 0.90 — About-tab wording -->

---
*This page was last updated in version 5.0.0.*
