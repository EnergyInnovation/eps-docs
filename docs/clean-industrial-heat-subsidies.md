---
title: Clean Industrial Heat Subsidies
---
Industrial process heat is hard to clean up in part because clean options, such as electric heat pumps, electric boilers and thermal batteries, cost more to buy or more to run than a fossil-fuel boiler. Governments can narrow that gap in two main ways.

* An **investment credit** pays a share of the equipment's purchase price. It lowers the up-front cost. It does not depend on how much the equipment is used.
* A **production credit** pays a fixed amount for each unit of clean heat produced. It rewards equipment that runs, and it is often paid for a limited period. The U.S. section 45V hydrogen production credit, for example, is paid for ten years (26 U.S.C. 45V(a), https://www.law.cornell.edu/uscode/text/26/45V).

The credit should apply only to the clean option, so that it is not a subsidy for fossil heat. Which fuels count as clean is a design choice, and so is whether a credit can be claimed by every firm, or only by firms that owe the relevant taxes. Nonrefundable tax credits cannot be used by firms without enough taxable income, and rebates, cash grants and low-interest loans reach a wider range of manufacturers (*Designing Climate Solutions*, [the industrial energy efficiency chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-energy-efficiency/)). The two credit types can be combined.



## How the EPS Models It

### The Levers

Two levers are set separately for each of the five industrial heat bands (below 100 C, 100 to 200 C, 200 to 500 C, 500 to 1000 C and above 1000 C):

* **Investment credit** ('Perc Subsidy for Clean Industrial Heat Equipment'): the share of the equipment purchase price that the government pays, between 0 and 100 percent.
* **Production credit** ('Subsidy for Clean Industrial Heat Production'): a payment per unit of energy that eligible fuels supply to new heating equipment. The setting is in the region's output currency per medium primary energy unit, the energy unit the web app displays (a million BTU in the U.S. EPS). The model pays each year's equipment the rate in effect when it was installed (it does not change if the lever changes later), for a fixed duration of years. The U.S. input data set the duration to 10 years.

The credits apply to new equipment bought while the lever is on. Equipment that was in place at the start of the model run does not earn the production credit.

### Which Fuels Qualify

The input data lists the fuels that qualify for each credit. In the U.S. input data, only electricity qualifies, and biomass is excluded. The list is separate for the investment credit, the production credit and the loan support described on [Industrial Financing Support](industrial-financing-support). Hydrogen qualifies in proportion to the clean share of the hydrogen supply, so hydrogen heat gets the credit only as the hydrogen becomes clean. Regions can change the lists.

### Who Can Claim

The control setting 'Industry Eligibility for Clean Heat Credits' (by industry category) decides which industries receive the policy credits. The default is 1, so every industry can claim. Setting it to 0 means an industry gets none of the credit the levers set. A fraction scales the credits. The setting also applies to the thermal battery credits ([Thermal Battery Subsidies](thermal-battery-subsidies)). It does not change any baseline credits already in the input data (zero in the U.S. input data, where there are no federal clean industrial heat subsidies according to the input workbook).

### Effects on Equipment Choice and Costs

The investment credit lowers the purchase price that industries use when they compare fuel options for new heating equipment. The production credit enters as a stream of payments for the credit's duration, valued at the discount rate industries use for future savings. Both make eligible equipment more attractive relative to fossil options, and so shift new purchases toward clean heat. The [Industry - Fuel Choice](industry-fuel-choice) page describes the choice.

The government pays the credits in the model's cash flow accounts. Spending and borrowing on the equipment are measured on the price before the investment credit. The government's payments are part of the cash flow type 'indst clean heat subsidy'; the control setting 'GRA for Industry Clean Heat Subsidies' decides how the government pays for them (by default, deficit spending). The input-output model treats the payments as transfers, not as production. See [Industry - Financing and Cost of Capital](industry-financing#clean-heat-credits) for the full description.

The steel and cement modules use the production credit lever in their own pathway calculations (see [Industry - Steel](industry-steel) and [Industry - Cement](industry-cement)), and clean hydrogen buyers earn the same credit rate on hydrogen used for industrial heat ([Hydrogen Supply](hydrogen-supply)). The iron and steel industry is excluded from the generic production credit payments because the steel module pays its own. A credit based on the carbon intensity of production is a different policy, described on [Low-Carbon Production Tax Credit](low-carbon-production-tax-credit).

---
*This page was last updated in version 5.0.0.*
