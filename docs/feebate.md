---
title: Feebate
---
Feebates are a series of fees or taxes on inefficient vehicles, which generate revenue used for rebates or subsidies for fuel-efficient vehicles.  Generally, a neutral fuel efficiency level is selected at which there is no tax or rebate.  Vehicles that are less efficient than this neutral level are taxed in proportion to how much less efficient they are relative to the neutral level.  Similarly, vehicles that are more efficient receive increasingly greater rebates or subsidies proportional to how much more efficient they are relative to the neutral level.

Feebates can reduce GHG emissions by incenting customers to purchase more efficient vehicles and improving the fuel-efficiency of the new vehicle fleet.  A feebate can be designed to achieve effects similar to those caused by a [fuel-economy standard](fuel-economy-standard), but feebates allow vehicle manufacturers more flexibility to sell less efficient vehicles at a higher cost while providing more of an incentive for manufacturers to push forward with the most efficient designs that will earn them subsidies.  This policy design sets clear goals and lets the market work out the best solution.  Similarly, when the neutral fuel efficiency level (i.e., when the feebate is equal to zero) is based on the average fuel economy of the fleet, feebates can provide an incentive for continuous improvement at every incremental increase in fuel-economy.

## How the EPS Models It

The feebate lever sets the feebate as a fraction of a best-practice feebate rate. The model multiplies that fraction by an input for the effect of the best-practice feebate on new vehicle fuel economy ('EoFoNVFE Effect of Feebate on New Veh Fuel Economy') to get a percentage improvement in new vehicle fuel economy. The improvement phases in on the policy's implementation schedule. It applies to new passenger LDVs of every technology except battery electric vehicles, and it is applied before the fuel economy standard. See the [feebate section](transportation-sector-main#feebate) of the transportation page.

The improvement raises the fuel economy of newly sold vehicles in each year's vintage. Fleet average fuel economy improves only as vehicles from earlier vintages retire (see [Tracking Fleet Average Fuel Economy](transportation-sector-main#tracking-fleet-average-fuel-economy)). The model does not represent the fees and rebates as money flows between buyers and the government.

The effect input comes from Greene, Patterson, Singh and Li (2005), "Feebates, rebates and gas-guzzler taxes: a study of incentives for increased fuel economy," *Energy Policy* 33(6), and the best-practice rate from German and Meszler (ICCT, 2010), "Best Practices for Feebate Program Design and Implementation" (both as cited on the About tab of the input workbook).

<!-- TODO: verify: no feebate fee or rebate variable exists; the feebate variables feed only the new vehicle fuel economy chain (checked from the consumer lists), though the fuel economy gain does raise new vehicle price through the price-fuel economy elasticity -->
<!-- TODO: P1 N33: the unit of the feebate response input (trans/EoFoNVFE, 0.479 in the CSV, labelled dimensionless) is questioned: the earlier workbook value was 0.16 labelled percent but used as a fraction, which would make the effect 100 times smaller if it is a percent. Prose on the size of the effect changes if P1 edits it -->

---
*This page was last updated in version 5.0.0.*
