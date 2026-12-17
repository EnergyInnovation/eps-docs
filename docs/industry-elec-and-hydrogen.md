---
title: Industrial Electrification and Hydrogen
---
In order to decarbonize the industry sector, it will be necessary for industry to transiton to energy sources that do not emit greenhouse gases (GHGs).  The majority of industrial processes can be electrified, but this is difficult for other processes, such as the creation of new steel from iron ore, which requires both high heat and a chemical reducing agent.  Hydrogen offers a way to meet industrial energy needs that are not amenable to electrification.

Policies promoting fuel conversion can be mandatory (e.g., banning the use of coal or natural gas in certain industrial facilities), or market-based (e.g., taxing the use of coal or natural gas, or offering tax credits or incentives to use zero-carbon fuels). Policies that price carbon emissions also create an incentive for facilities to switch away from combusting fossil fuels.

Though industrial facilities would generally need new equipment to burn hydrogen, it is possible to transform hydrogen into other high-energy molecules that are compatible with existing industrial equipment (such as ammonia or methane) with modest energy losses.  This could allow for a gradual transition to hydrogen, avoiding early equipment retirements or write-offs.  Working in harmony with industry's equipment replacement cycles and minimizing factory downtime will be important for facilitating roll-out of this new technology.

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies-for-a-post-2050-world/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models Electrification and Shifting to Other Fuels

The EPS represents these policies as requirements on the fuel of newly bought equipment.  There are two levers, each set by industry and by industrial process (for example, process heat below 100 degrees C, or machine drive):

* **Shift to Electricity** ('Fraction of Eligible Industrial Energy Use Shifted to Electricity'): the fraction of the new equipment that would have used an eligible fuel that uses electricity instead.
* **Shift to an Alternate Fuel** ('Fraction of Eligible Industrial Energy Use Shifted to Alternate Fuel'): the fraction of new equipment that moves from each fuel to the fuel that a shifting matrix names for it.  In the U.S. input data, every fossil fuel and biomass shifts to hydrogen, so the lever works as a shift to hydrogen combustion.  The region's matrix ('NIEAFSM New Industrial Equipment Alternative Fuel Shifting Matrix') can name other target fuels, for example a shift from coal to natural gas.

Each lever is a fraction between 0 and 1.  A setting of 0.5 for a process in an industry means that, among the equipment bought for that process, half of the energy that would have come from the eligible fuels comes from the target fuel.  The policy implementation schedule phases each lever in over time.

### What Is Eligible

* Only fuel used for energy is affected, not fuel used as a chemical feedstock.
* The input 'IFStE Industrial Fuels Subject to Electrification' marks the fuels that the shift to electricity moves away from.  In the U.S. input data, these are coal, natural gas, petroleum diesel, crude oil, heavy or residual fuel oil, and LPG.  Biomass and purchased heat are not eligible, and electricity and hydrogen must never be marked.  A region can change the marks.
* The alternate fuel lever moves every fuel that the matrix assigns a different target.  In the U.S. matrix, electricity and purchased heat stay as they are.  The electrification lever acts first, so the alternate fuel lever should not normally be used to shift toward electricity.

### When the Shift Happens

The levers apply to equipment bought while they are in effect.  They do not change equipment already installed, which keeps its fuel until it retires, so the effect on fuel use builds as the stock turns over.  Users who want a faster change can combine the levers with the [early retirement policy](early-retirement-of-industrial-facilities), which pulls forward the purchase of new equipment.

The levers move shares after the model has worked out how buyers would choose on cost alone, so they act whatever the costs say.  Policies that change costs, such as a carbon price or subsidies for clean heat, work through the cost-based choice instead.  The new equipment bought under a lever carries its own capital cost, which appears in the cash flows.  See [Industry - Fuel Choice and Equipment Costs](industry-fuel-choice) for the full description.

### Efficiency Effects

Electric equipment needs less energy than fuel-burning equipment for the same service, so the shift to electricity lowers total energy use.  The size of the drop depends on the process: a heat pump gives much more heat per unit of energy than a gas boiler.  The EPS takes the difference from an input by industry and process.  Hydrogen equipment is treated like other fuel-burning equipment and needs more energy than electric equipment for the same service.

### Using the Levers

* The electrification lever is most useful for low and medium temperature heat, where heat pumps, electric boilers, and other electric equipment are available, and for machine drive and other processes that electricity already serves.
* The alternate fuel lever is most useful for high temperature heat, where electrification is harder.  Hydrogen demand created by this lever is added to the demand for hydrogen on the [Hydrogen Supply](hydrogen-supply) sheet.  The cost of the hydrogen, and how clean it must be, are set by the hydrogen policies described there.

<!-- TODO: P2 lever-sign (undiagnosed): in a P2 test run, setting the alternate fuel lever raised 2050 emissions by about 11 Mt; the cause is not diagnosed -->

<!-- TODO: staff to confirm: in the U.S. web app, the alternate fuel lever is currently set not to appear in the interface; the lever text there describes it as a shift to hydrogen combustion -->

### Lowering the Electricity Price for Industry

A related lever, 'Percent Reduction in Industrial Electricity Price by Industry' (by industry, from 0 to 1), represents a government-funded cut in the electricity price an industry pays, as a share of the pretax industrial electricity price.  It applies to all of the industry's purchased electricity, not only new load, and the cost falls on government, not on other electricity customers.  It stacks with the industry entry of the fuel tax or subsidy lever, and it is capped so that the price never goes below zero.  The policy implementation schedule phases it in.

<!-- TODO: staff to confirm: the lever lowers the industry's electricity cost in the cash flows and in the fuel costs used by the cement, steel, and chemicals modules, but the equipment fuel choice reads future fuel taxes and subsidies from a variable that does not include it, so it does not change which fuel new generic equipment uses; the web app text says it "lowers the cost of electrified equipment and processes" -->

---
*This page was last updated in version 5.0.0.*
