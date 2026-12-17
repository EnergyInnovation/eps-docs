---
title: Low-Carbon Production Tax Credit
---
A production tax credit pays a producer a fixed amount for each unit of output that meets a clean-production test. For basic materials, the test is usually a limit on the CO<sub>2</sub> emitted per ton of product. Because the payment is tied to output, not to the cost of the equipment, it rewards plants that actually run and produce clean material. It also narrows the gap between the cost of clean and conventional production, which helps a new plant compete.

Several design choices matter. The credit can be paid for a limited period. The U.S. section 45V hydrogen credit, for example, is paid for ten years and varies in tiers with lifecycle emissions (26 U.S.C. 45V(a) and (b)(2), https://www.law.cornell.edu/uscode/text/26/45V). A flat dollar amount per ton of product is simple to administer, but it pays the same for a plant just under the limit as for a plant far below it. Nonrefundable credits cannot be used by firms without enough taxable income, and rebates or cash grants reach a wider range of manufacturers (*Designing Climate Solutions*, [industrial energy efficiency chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-energy-efficiency/)).

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-process-emissions-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design. The chapter does not cover production credits.*

## How the EPS Models It

The EPS has a production tax credit for steel and for cement. For chemicals there is no credit lever, but a flat payment per ton of CO<sub>2</sub> avoided plays the same role. All three work in any region. In the module pages, the credit lowers the cost of a pathway in the choice for new capacity, and then it is paid out in the cash flows.

### Steel

* 'Low Carbon Steel Production Tax Credit' (0 to 200 in the region's output currency per metric ton of steel, default 0) is the credit per ton of steel produced. The module reads 'Low Carbon Steel Production Tax Credit This Year', which converts the setting to dollars.
* 'Low Carbon Steel Credit Duration' (5 to 20 years, default 10) is how long capacity is paid. It has no "This Year" twin.

Capacity placed in service while the credit is above zero receives the credit for the duration. The payment uses each year's current credit value, so the rate is not locked in when the capacity is built, and the payments stop if the lever is later set to zero. A pathway qualifies if its direct CO<sub>2</sub> per ton of steel is at or below a threshold that slides with the pathway's scrap share (1 for the scrap-based route, 0 for the others) between two input values, one for no scrap and one for all scrap. The scrap-based route, which has low direct emissions anyway, therefore faces a stricter limit (in the U.S. input data, 0.05 metric tons of CO<sub>2</sub> per ton for all scrap, against 0.4 for no scrap). The credit also counts, discounted over its duration, against the pathway's cost in the choice for new capacity. See [Industry - Steel](industry-steel#low-carbon-production-tax-credit).

### Cement

* 'Low Carbon Cement Production Tax Credit' (0 to 100 in the region's output currency per metric ton of cement, default 0) is the credit per ton of cement. The module reads the "This Year" variable, which converts the setting to dollars.
* 'Low Carbon Cement Credit Duration' (1 to 20 years, default 10) is how long kilns are paid. It has no "This Year" twin.

A kiln qualifies if its direct CO<sub>2</sub> per ton of cement is at or below a limit that is an input ('LCCL Low Carbon Cement Credit CO2 Limit per Ton of Cement'). The credit per ton of cement is converted to a credit per ton of clinker using last year's clinker-to-cement ratio. The expected value counts in the pathway's cost, and the credit is paid for its duration. See [Industry - Cement](industry-cement#policy-levers-and-how-they-act-in-the-module).

### Chemicals

The chemicals module has no production credit. 'Chemicals Abatement Payment per Ton CO2' pays a flat amount for each ton of process CO<sub>2</sub> avoided by each abatement option, with 'Chemicals Abatement Payment Is Contract for Difference' set to 0. It is paid on every converted ton each year, with no fixed duration, and its implementation schedule scales it. See [Clean Materials Contracts for Difference](clean-materials-contracts-for-difference) for its settings.

### Comparing the materials

The steel credit is per ton of steel and the cement credit is per ton of cement, whereas the chemicals payment is per ton of CO<sub>2</sub> avoided. A credit of the same number of dollars is therefore not equivalent across materials. Government payments are recorded under the government cash flow type 'indst clean materials support' and are funded according to 'GRA for Industry Clean Materials Support' (see [Clean Materials Purchase Commitments](clean-materials-purchase-commitments)).

The generic clean industrial heat production credit ('Subsidy for Clean Industrial Heat Production') also reaches steel and cement through their pathway costs. It is separate from the credits above. See [Clean Industrial Heat Subsidies](clean-industrial-heat-subsidies).

<!-- TODO: web app unit label for 'Low Carbon Cement Production Tax Credit' reads $/metric ton CO2e, while the .mdl units are currency per metric ton of cement; reconcile (also flagged on industry-cement.md) -->
<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing the steel and cement production tax credit and credit duration levers. Suggested filename: low-carbon-production-tax-credit-Levers.png -->

---
*This page was last updated in version 5.0.0.*
