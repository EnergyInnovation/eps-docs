---
title: Geoengineering
---

## Defining Geoengineering and Direct Air Capture

According to the IPCC, the term "geoengineering" encompasses two core strategies: carbon dioxide removal and solar radiation management ([AR5 Summary for Policymakers](https://www.ipcc.ch/site/assets/uploads/2018/02/WG1AR5_SPM_FINAL.pdf), p. 29).

Carbon dioxide removal involves capturing CO<sub>2</sub> molecules from the atmosphere, as opposed to capturing them from a smokestack or other concentrated exhaust stream.  In the Energy Policy Simulator (EPS), this technique can take two forms. The first is **Direct Air Capture (DAC)**.  DAC refers specifically to using artificial means, such as machines or chemical processes, to remove CO<sub>2</sub> from the air.  DAC does not include afforestation or reforestation, which the EPS handles in the [Land Use, Land Use Change, and Forestry](lulucf) sector. Similarly, DAC does not include growing biomass, burning it, and capturing the resulting emissions from the exhaust stream, since the step of capturing CO<sub>2</sub> from the atmosphere is done by trees, not by technology, and the capture from the exhaust stream is handled by the [Carbon Capture and Sequestration](ccs) module within the EPS.

The second carbon dioxide removal option in the EPS is enhanced rock weathering, which involves finely crushing silicate rocks such as basalt and distributing them over the land surface. These reactive particles combine with CO<sub>2</sub> to form carbonate rock, sequestering the CO<sub>2</sub> from the atmosphere.

Solar radiation management includes techniques to reduce incoming light and heat without reducing carbon dioxide concentrations, such as injecting reflective particles into the stratosphere or placing objects to block or deflect light in space .  The EPS does not cover it.

At present, DAC and enhanced rock weathering are the only geoengineering strategies implemented in the EPS.  This is for several reasons:

- The EPS models emissions of greenhouse gases (GHGs), not planetary temperatures or radiative forcing.  DAC and enhanced rock weathering can be represented as negative emissions, which can be graphed with and compared against emissions sources.  There is no satisfactory way to represent solar radiation management without introducing calculations of global concentrations and warming to the EPS, which might be a poor fit with the EPS's usual national or sub-national scope.

- Solar radiation management is unlikely to be technologically ready or commercially mature on the timeframe modeled by the EPS.  It might be possible for DAC and enhanced rock weathering to be ready to begin deployment at scale before the end of the EPS model run.

- DAC and enhanced rock weathering are less likely than solar radiation management to have unexpected, negative environmental consequences, since they simply remove excess CO<sub>2</sub> that humans added to the atmosphere, instead of introducing a new dynamic that aims to counter the warming effects of the CO<sub>2</sub>.

## Technology Modeled

A number of technological pathways have been proposed for DAC.  The EPS input data assumes the use of hydroxide sorbent-based technology, because this is the most mature technology.  It is primarily suitable for large-scale plants and has a high input temperature requirement (>800 C).  Other proposed technologies, such as those based on amines, could potentially be made more modular and require much lower temperatures (able to be supplied by waste heat), but they are unlikely to be deployed meaningfully prior to the end of the EPS model run timeframe.

All data associated with DAC can be edited in `geoeng/DACD` to allow the user to represent different technology options.

<!-- TODO: P1 (Q-sweep): the U.S. DAC cost of 300 dollars per ton in `geoeng/DACD` has no currency-year conversion; the review asks the team to confirm the currency year — U.S. data note changes if corrected -->

The input data on enhanced rock weathering effectiveness and cost is flexible but is set up to represent basalt by default.

## Model Structure

The Geoengineering sector has a BAU structure that mirrors the policy case (for example, 'BAU CO2 Captured via DAC' beside 'CO2 Captured via DAC'). Most of the equations are identical in the two cases, and the cash-flow results are reported as the policy case minus the BAU case. The EPS input data for the BAU case assume that no direct air capture and no enhanced rock weathering occur (in the U.S. input data, 'BFoDACPA BAU Fraction of Direct Air Capture Potential Achieved' and 'BFoERWPA BAU Fraction of Enhanced Rock Weathering Potential Achieved' are zero in every year), so with those data the BAU structure carries only the cement carbonation uptake, when it is included in totals (described below). A region can enter a nonzero BAU share of either technology.

The technical potential for each technology, in mass of carbon captured from the atmosphere per year, is taken in as time-series input data.  The BAU share of that potential comes from the input data variables named above. Policy levers specify what share of the *remaining* potential of each technology is realized, so the quantity captured is the potential times the BAU share plus the unrealized remainder times the lever setting ('CO2 Captured via DAC' and 'CO2 Captured via Enhanced Rock Weathering'). With a BAU share of zero, the lever setting is simply the share of the technical potential realized.

<!-- TODO: screenshot may need replacement — the Geoengineering view now also holds BAU twins of the capture, energy use, cost and fuel variables, and the policy-case capture equations include the BAU share, so the energy, cost and fuel screenshots below may also be out of date -->
![CO2 captured via geoengineering](/img/geoengineering-Potential.png)

The energy used in each DAC process is calculated by multiplying input data on energy intensity per unit CO<sub>2</sub> captured by the quantity of CO<sub>2</sub> captured in each year. DAC is much more energy intensive than enhanced rock weathering, though the rock weathering process does require electricity for grinding the rock. Electricity demand for both options is separated out and is summed with other sectors' electricity demand on the [Cross-Sector Totals](cross-sector-totals) sheet. The BAU twin ('BAU Geoengineering Sector Electricity Demand') is added to the BAU total electricity demand in the same way.

The CO<sub>2</sub> captured by direct air capture also counts toward the CO<sub>2</sub> injected into geologic storage ('This Year CO2 Injected into Storage' on the [CCS](ccs#cost-rising-as-injection-nears-capacity) sheet), together with the CO<sub>2</sub> captured at power plants, industry and hydrogen plants. When the total nears the region's yearly injection capacity, the transportation and storage cost of the point-source capture rises. The cost per ton of direct air capture itself is the lumped figure described below. The model adds no transportation and storage cost to it, so it does not rise. Enhanced rock weathering does not need injection and is not counted.

![geoengineering energy use](/img/geoengineering-EnergyUse.png)

The pollutant emissions associated with the energy used for geoengineering are calculated using industrial emissions intensities.

![geoengineering pollutant emissions](/img/geoengineering-PollutantEmissions.png)

The CO<sub>2</sub> removed from the atmosphere is subtracted from the emissions caused by energy use in the geoengineering sector to find the final, net emissions from the sector. These emissions will be negative for CO<sub>2</sub> but positive for other pollutants (unless only emissions-free fuels are used).

![geoengineering net emissions](/img/geoengineering-NetEmissions.png)

We also account for CO<sub>2</sub> taken up by cement and concrete through carbonation. The cement module (see [Industry - Cement](industry-cement)) calculates this uptake from the cement in place, tracked by the year it was put in place and by use, as each year's cement takes up CO<sub>2</sub> gradually over its service life and again at end of life. When the control setting 'BICCUiT Boolean Include Cement Carbonation Uptake in Totals' is 1, we subtract the uptake from the sector's CO<sub>2</sub> emissions, in both the BAU and policy cases, so it appears as carbon dioxide removal alongside direct air capture and enhanced rock weathering. The setting is 0 by default, so that totals stay comparable with national greenhouse gas inventories, which do not estimate carbonation uptake. The uptake is always reported as an output, whatever the setting. Carbonation carries no capital, operating or fuel costs in the EPS.

<!-- SCREENSHOT NEEDED: View "Geoengineering" in EPS.mdl 5.0.0, the cement carbonation band. Suggested filename: geoengineering-CementCarbonation.png -->

Capital, operations, and maintenance costs (not including energy costs) are calculated using a single, lumped figure in currency units per mass of captured CO<sub>2</sub>, for both the BAU and policy cases. We take the difference ('Change in Geoengineering CapEx and OM Spending This Year'). This figure amortizes the capital cost of DAC equipment over the life of that equipment, providing for an even flow of expenses and allowing for a simpler structure that does not need to track specific quantities or vintages of equipment.

![geoengineering capital and OM costs](/img/geoengineering-Costs.png)

Fuel costs are calculated by multiplying fuel use by the cost per unit energy. Taxes on those fuels are calculated by multiplying the amount of tax per unit fuel by the quantity of fuel used. The tax per unit fuel is the fuel tax or subsidy set for the geoengineering sector ('Geoengineering Fuel Total Tax or Subsidy Amount per Unit Energy'); it contains no carbon tax term, so the fuel costs and taxes paid by the sector do not include a carbon tax.  We do this for both the BAU and policy cases and take the differences ('Change in Amount Spent on Geoengineering Fuels' and 'Change in Taxes Paid on Geoengineering Fuels'). The change in the amount spent on fuels minus the change in taxes paid represents the change in cash flows to the fuel suppliers.

![geoengineering fuel costs](/img/geoengineering-FuelCosts.png)

We assume all geoengineering is funded by government, since geoengineering on the required scale would produce far more CO<sub>2</sub> than there is any commercial market for, and we are assuming this CO<sub>2</sub> is securely stored for the long-term, preventing its use in most products. Accordingly, we assign all expenditures to the "government" cash flow entity.

![geoengineering expenditure assignment](/img/geoengineering-ExpenditureAssignment.png)

<!-- TODO: P2 X2: on develop, 'Geoengineering Sector Carbon Tax Revenue' (geoengineering energy use times the cement industry's carbon tax per unit energy) is added to 'Total Carbon Tax Revenue', but no carbon tax is charged in 'Geoengineering Fuel Total Tax or Subsidy Amount per Unit Energy', so the carbon tax revenue is booked but never paid; the government revenue accounting remainder absorbs the difference. Prose on fuel taxes changes if the fix merges -->

<!-- TODO: on develop, 'Geoengineering Sector Other Fuel Tax Revenue' multiplies geoengineering energy use by the industry sector's fuel tax rate, while 'Taxes Paid on Geoengineering Fuels' uses the geoengineering sector's rate; the two agree only when the rates are equal -->


All revenues from the capital and operational expenditures are assigned to the non-energy industries, and all are assigned to ISIC 28 (Machinery and equipment not otherwise classified).  Portions of this payment going to labor and taxes are separated out on the [Cross-Sector Totals](cross-sector-totals) sheet. Energy expenditures are assigned to the appropriate energy-supplying industries, and tax revenues are assigned to the government.

![geoengineering revenue assignment](/img/geoengineering-RevenueAssignment.png)

---
*This page was last updated in version 5.0.0.*
