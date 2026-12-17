---
title: CO2 Intensity Standards for Materials
---
A CO<sub>2</sub> intensity standard limits the emissions per ton of a material produced, such as cement, steel or chemicals. Unlike a cap on total emissions, it does not limit how much material is made, only how clean each ton must be. The limit can be a fixed number, or a percentage reduction from a reference year, tightened on a published schedule. Plants can comply by changing their processes or fuels, by blending in lower-carbon inputs, or, where the rules allow, by trading credits with plants that beat the standard.

An intensity standard specifies which emissions count (for example, process emissions as well as fuel emissions), the schedule over which the limit tightens, and how compliance is measured and enforced. A standard acts mainly on new or rebuilt plants, because existing plants change slowly, so it is often paired with rules on retirement, carbon pricing or support for clean plants. California's Senate Bill 596 (2021) is a related example. It sets a goal of cutting the greenhouse gas intensity of cement used in California to 40 percent below the 2019 average by December 31, 2035, and directs the California Air Resources Board to develop a strategy to reach net zero emissions from cement used in the state no later than December 31, 2045. It is a state goal and strategy requirement, not a plant-level intensity standard. *(Source: California Legislature, SB 596 (Becker), Chapter 246, Statutes of 2021, Health and Safety Code section 38561.2, bill text as chaptered, https://static.votesmart.org/static/billtext/83020.pdf (a copy of the chaptered text); and CARB's SB 596 page, https://ww2.arb.ca.gov/2021-senate-bill-596-becker-josh-greenhouse-gases-cement-sector-net-zero-emissions-strategy.)*

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-process-emissions-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design. The chapter covers performance standards for process emission sources and a clinker-share limit for cement; the points above on intensity standards for steel and chemicals extend that discussion and are not drawn from the chapter.*

## How the EPS Models It

The EPS has an intensity standard for steel, cement and chemicals. All three work in any region, but they are not defined in the same way, so read the units before setting a value.

### Steel

* 'Steel CO2 Intensity Standard' (0 to 2 metric tons of CO<sub>2</sub> per metric ton of steel, default 0, which is off) is an absolute limit on the direct CO<sub>2</sub> (process plus combustion) per ton of steel. The module reads 'Steel CO2 Intensity Standard This Year', which moves from the start-year fleet intensity ('Start Year Steel Fleet CO2 Intensity') to the standard following the implementation schedule.

A pathway qualifies if its direct intensity is below the standard. The share of new capacity that must go to the cheapest qualifying pathway is the amount needed so that last year's fleet, combined with this year's builds, meets the standard. The rule acts on new capacity only, one year at a time, so with slow fleet turnover a steep standard may not be reached. See [Industry - Steel](industry-steel#pathway-mandate-and-carbon-intensity-standard).

<!-- TODO: P2 item 29 (steel levers): the intensity standard assigns its whole floor to the single cheapest qualifying pathway, which can crowd out other qualifying clean routes — not changed on 9858f25e; prose changes if the design is revised -->

### Cement

* 'Cement CO2 Intensity Standard' (0 to 1, default 0) is a fraction below the start-year fleet's direct CO<sub>2</sub> per ton of cement ('Cement Start Year Fleet CO2 Intensity per Ton of Cement'). A value of 0.4 asks for a 40 percent cut. The module reads the "This Year" variable.

The gap between last year's fleet intensity and the limit is closed in cost order. First the module increases clinker substitution, up to the available potential, which lowers the clinker per ton of cement. Any remaining gap raises the share of new kilns that must be low-carbon, split among qualifying kiln types by cost. The standard does not force retirements. See [Industry - Cement](industry-cement#policy-levers-and-how-they-act-in-the-module) and [Cement Clinker Substitution](cement-clinker-substitution).

### Chemicals

* 'Chemicals CO2e Intensity Standard' (0 to 0.9, default 0) is a fraction below the chemicals industry's direct CO<sub>2</sub>e per dollar of output in the first model year. The module reads the "This Year" variable.
* 'Chemicals Intensity Standard Price Ceiling' (0 to 1000 in the region's output currency per metric ton of CO<sub>2</sub>e, default 0, which means no ceiling) caps the compliance price. It has no "This Year" twin. The module reads 'Chemicals Intensity Standard Price Ceiling in Dollars'.

The standard is represented as a tradable performance standard. The model keeps an implied compliance price for chemicals that rises while the industry's intensity is above the target and falls once it is below. The price acts like an extra carbon price on chemicals, reaching fuel and equipment choice, capture and the abatement options. An output-based rebate returns the price on emissions up to the target intensity, so the industry pays only for emissions above the standard. The price is an implied cost, not a market price. The control settings 'CISPAR Chemicals Intensity Standard Price Adjustment Rate', 'CISPDB Chemicals Intensity Standard Price Deadband' and 'CISPDF Chemicals Intensity Standard Price Downward Adjustment Fraction' set how fast the price moves. See [Industry - Chemicals](industry-chemicals#policy-levers) and [Chemicals Abatement Options](chemicals-abatement-options).

### Comparing the materials

Steel's standard is an absolute number of tons of CO<sub>2</sub> per ton of steel, cement's is a fraction below the start-year fleet per ton of cement, and chemicals' is a fraction below the first-year intensity per dollar of output (because the EPS has no chemical products). Steel and cement standards work by requiring new low-carbon capacity, whereas the chemicals standard works through a compliance price. A related lever for steel and cement sets how much of the carbon price the pathway choice sees:

* 'Marginal Carbon Price Factor for Steel' (0 to 1, default 1) and 'Marginal Carbon Price Factor for Cement' (0 to 1, default 1) scale the carbon price used by the pathway choice, in the policy case only, without changing the taxes actually paid. For steel, the scaled price is also the carbon price subtracted from the strike in the steel CCfD payment, so where a carbon price exists, a factor below 1 can raise steel CCfD payments. The cement CCfD payment uses the unscaled carbon price. A value of 1 represents a carbon tax or a trading system with output-based allocation, where every marginal ton pays the full price. A smaller value represents rules that weaken the marginal price, such as China's national emissions trading system, which adjusts a plant's allocation in proportion to its intensity. These two levers have no "This Year" twins.

<!-- TODO: P2 i05#133: when 'Marginal Carbon Price Factor for Cement' is below 1 it discounts the whole carbon price including BAU, so policy minus BAU re-prices BAU carbon (inert in the U.S., where the BAU carbon tax is zero) — not changed on 9858f25e; prose changes if the design is revised. The steel factor has the same issue: 'Steel Pathway Operating Cost per Ton' and 'Steel Carbon Price Faced by Pathways' scale the full 'Carbon Tax Rate' (which includes the BAU rate), while 'BAU Steel Pathway Operating Cost per Ton' is unscaled (V4, 2026-11-27). -->
<!-- TODO: verify: the China national ETS description in the lever comments (about 15 percent of the allowance price reaching the intensity margin) was not checked against a primary source -->
<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing the three intensity standard levers, the chemicals price ceiling and the two marginal carbon price factors. Suggested filename: co2-intensity-standards-for-materials-Levers.png -->

---
*This page was last updated in version 5.0.0.*
