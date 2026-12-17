---
title: Production Pathway Capital Support
---
New low-carbon production routes for basic materials, such as hydrogen-based steelmaking or cement kilns with carbon capture, need much more capital per ton of capacity than the conventional plants they replace. Government support for that capital can take three main forms. A capital subsidy pays a share of the investment cost. Cheaper finance, through loans, loan guarantees, green banks or public equity, lowers the cost of capital the investor must earn. Public research, development and demonstration (R&D) lowers the capital cost of the technology itself over time.

Public support for research and development is most useful where other funding is missing, in the gap between laboratory research and full-scale demonstration (*Designing Climate Solutions*, [research and development chapter](https://docs.energypolicy.solutions/dcs/policies/research-and-development-policies/)). Capital support does not reward actual production or emissions performance, so it can be combined with a production credit, a contract for difference or a carbon price that does.

*For a more detailed discussion, see [the chapter on industrial process emissions policies](https://docs.energypolicy.solutions/dcs/policies/industrial-process-emissions-policies/) and [the chapter on research and development](https://docs.energypolicy.solutions/dcs/policies/research-and-development-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models It

The EPS has pathway-specific capital levers for steel and cement. They apply in any region and are set separately for each production pathway. The chemicals module has no pathway capital lever of its own. The module pages explain how each lever enters the choice of pathway for new capacity and the cash flows.

### Capital subsidy

* 'Perc Subsidy for Steel Pathway Capital Cost' (0 to 1, default 0 for every pathway) is the share of capital cost the government pays, by steel production pathway.
* 'Perc Subsidy for Cement Pathway Capital Cost' (0 to 1, default 0 for every pathway) is the same for cement production pathways.

Each lever has a "This Year" variable that multiplies the setting by the implementation schedule. The pathway's subsidy rate is the sum of the lever, a BAU subsidy input and the generic clean industrial heat investment credit for pathways that qualify, capped at 1. The subsidy lowers the capital cost that the investor weighs when choosing a pathway, but the capital booked in the cash flows stays gross, and the government pays the subsidy separately. For steel, the subsidy applies to new capacity, not to relines of existing furnaces. For cement, it applies to new kilns and to capture retrofits. See [Industry - Steel](industry-steel#capital-subsidy-cost-of-capital-and-rd) and [Industry - Cement](industry-cement#cement-cash-flows).

### Cost of capital

* 'Perc Decrease in Cost of Capital for Clean Steel Pathway Capital' (0 to 1, default 0) lowers the weighted average cost of capital and the financing interest rate for steel pathways that qualify. The module reads the "This Year" variable. In the model's default flags, every pathway except traditional blast furnace steel and natural gas direct reduced iron qualifies.

Cement has no cement-specific cost-of-capital lever. The generic lever 'Perc Decrease in Cost of Capital for Clean Industrial Equipment' reaches cement through its entry for the cement industry and the highest-temperature heat process. In the pathway choice, only kiln pathways flagged as qualifying for clean equipment financing (all except the conventional dry kiln with precalciner) get the lower rate. The loan payments for cement pathway equipment, however, are calculated for all pathways with the cement industry's electric equipment loan rate for the highest-temperature heat band, so the lever lowers the loan payments on every cement pathway's equipment, including the conventional kiln. <!-- TODO: G33 (model lead V4): the cement loan payment ladder is not gated by the pathway qualification flag and uses the 239 electric-equipment annuity factor for the highest-temperature heat band; confirm intended behaviour --> The cost-of-capital levers also change how a time-limited payment, such as a production credit or contract for difference, is discounted in the pathway choice.

### R&D for capital cost

* 'RnD Steel Pathway Capital Cost Perc Reduction' and 'RnD Cement Pathway Capital Cost Perc Reduction' (0 to 0.4, default 0 for every pathway) lower the capital cost per ton of capacity of the pathway. For steel, the cut applies to greenfield and reline capital, not to capture equipment capital. The web app lists these levers under Research and Development, with the other capital cost reductions. See [Research and Development](research-and-development).

### Funding

Pathway capital subsidies are paid by the government, but they are not recorded under the cash flow type 'indst clean materials support', which holds the payments of the purchase commitments, contracts for difference and production credits (see [Clean Materials Purchase Commitments](clean-materials-purchase-commitments)). The steel and cement pathway capital subsidies are recorded under the cash flow type 'indst clean heat subsidy', together with the clean industrial heat credits and thermal battery subsidies, and they are funded according to the control setting 'GRA for Industry Clean Heat Subsidies' (all weight on deficit spending in the U.S. EPS input file).

The generic levers are described on [Industrial Financing Support](industrial-financing-support) and [Clean Industrial Heat Subsidies](clean-industrial-heat-subsidies).

<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing the steel and cement pathway capital subsidy, cost-of-capital and R&D levers. Suggested filename: production-pathway-capital-support-Levers.png -->

---
*This page was last updated in version 5.0.0.*
