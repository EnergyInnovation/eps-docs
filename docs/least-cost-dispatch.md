---
title: Least Cost Dispatch
---

In regions with electricity markets, power plants are dispatched to generate electricity based on each plant's cost to generate. The higher a power plant's costs to generate, the lower the chances it will be dispatched to generate electricity in any given hour. During each hour, plants are dispatched in order of cost in order to meet the level of demand required during that hour. The process of determining which plants are dispatched is referred to as a "dispatch order" or "dispatch policy."

In other regions, governments may guarantee some power plants the right to run for a set number of hours per year or to produce and feed into the electric grid a certain amount of power per year.  They may do this in order to ensure that specific power plants, such as coal or nuclear plants, can recover their full costs, even if cheaper sources of power are available.  In some cases this can lead to these cheaper sources of power being "curtailed," or turned off even when they are providing cheaper (often free) power. This can lead to more pollution and higher electricity prices for consumers.

Under a "least cost dispatch" mechanism, the power plants with the lowest generation costs are allowed to dispatch power to the grid before plants with higher marginal costs, as in the case of electricity markets.  This minimizes costs to electricity buyers.  In cases where renewables are curtailed to allow other plant types to fulfill their guaranteed dispatch amounts, least cost dispatch also has the effect of lowering pollution.  Least cost dispatch benefits both the environment and the economy, but it may face political resistance from fossil fuel producers or utilities whose assets may become less profitable.

## How the EPS Models It

In the EPS, dispatch happens in three steps for every hour of every electricity timeslice. First, resources with guaranteed dispatch (set in input data, and by the guaranteed dispatch policy setting) run. Second, power plants that qualify for a renewable portfolio or clean electricity standard are dispatched as needed to comply. Third, the demand that remains is met by least cost dispatch. See [Electricity Dispatch](electricity-sector-main#electricity-dispatch) for the full sequence.

In least cost dispatch, each power plant type bids as a normal distribution rather than as a single price, because individual plants of the same type have different costs. The center of the distribution is the plant type's dispatch cost (fuel and variable operating costs, plus carbon transport and storage costs for plants with carbon capture, less subsidies). Its width is the dispatch cost before subsidies times a normalized standard deviation from input data, and it can never be narrower than a shared minimum (`Minimum Normal Dispatch Width`, $0.05 per MWh). The minimum keeps the width positive when a plant's cost before subsidies is zero; it matters for plant types whose cost before subsidies is zero or very small, such as wind and solar (subsidies lower the center of the distribution but not its width). At a given price, the share of a plant type's remaining available capacity that is dispatched is the share of its distribution at or below that price. The model solves for the price in each hour at which the supply from all plant types equals the remaining demand, and in hours with least cost dispatch that price becomes the hour's marginal dispatch cost.

The model runs least cost dispatch twice, once with each year's dispatch costs and once with five-year average costs. The five-year average run is used to estimate future revenues when deciding whether to build new plants, which avoids a single year of unusual prices setting the investment signal. See [Least Cost Dispatch](electricity-sector-main#least-cost-dispatch) on the electricity sector page for the details.

---
*This page was last updated in version 5.0.0.*
