---
title: Demand Response
---
Demand response (DR) operates by calling on utility customers—typically large commercial or industrial users—to temporarily reduce loads, thus reducing peak system demand.  Demand response can also be used to provide “up-regulation,” which means that loads can be called into action during times of excess electricity supply.  Typically, utilities will contract with large customers using interruptible load rates coupled with payments for load curtailment.  During a peak load event, utilities can either call DR customers and ask them to reduce load, or alternatively, can remotely disable systems that will reduce demand.  Spread across multiple large customers—or many smaller customers—DR can reduce peak demand, mitigate the need for new capacity, and build a more flexible power system.  Because the cost of paying utility customers to curtail load in certain hours is significantly less than the marginal cost of building and operating a new plant, DR can often meet demand requirements at much lower cost than expanding capacity.

DR is part of a larger portfolio of resources called demand-side management (DSM) programs. Supply planning should also include DSM programs as an option to meet capacity at lower cost than building new generation sources.  DSM programs include end-use energy efficiency, demand response, load management programs, and tariffs to reduce or shift peak demand and make the load profile more flexible.

## How the EPS Models It

The policy lever, 'Fraction of Additional Demand Response Potential Achieved', sets how much of an input estimate of additional demand response (DR) potential is reached, from 0 to 100%. The potential is added to the existing DR capacity in the BAU case, and the result is the DR capacity that the electricity sector uses to reduce demand in the hours when the grid is tightest. The model does not add DR capacity on its own; it changes only through this lever and the input data. See [Demand Response](electricity-sector-main#dr) in the electricity sector documentation for how the capacity is used, and [Demand Response Costs](electricity-sector-cash#demand-response-costs) for the cash flows.

**Nameplate and available capacity.** The model's DR capacity is *available* capacity: the capacity that actually performs when called. The input data take nameplate capacity and reduce it by a performance factor, because DR resources do not always deliver everything they are scheduled for. In the U.S. input data, the factor is 70%, taken from the California Independent System Operator's finding that about 70% of the DR capacity it dispatched on high-demand summer days performed as scheduled. The factor is applied once to each quantity. When setting the lever, keep the two measures apart:

* The BAU case has 59 GW of nameplate DR capacity, which enters the model as 41 GW of available capacity.
* A setting of 100% adds 392 GW of nameplate capacity in 2050, which enters the model as 274 GW of available capacity. The potential grows in a straight line from the 2019 starting point, so a 100% setting adds a smaller amount in earlier years (for example, 97 GW of available capacity in 2030).

The 2050 value is a straight-line extension of the 2019 capacity and the 2030 projection in the Brattle Group's *The National Potential for Load Flexibility* (2019); it is not a separate projection. <!-- TODO: P1 38: Brattle's 2019 and 2030 points are extended linearly to 2050 (about 4.6x the 2019 total); P1 recommends holding the potential at the 2030 level — prose changes if adopted -->

**What DR does in the model.** DR in the EPS is load shedding: demand falls in the worst hours and is not added back in other hours. The model multiplies the DR capacity by the number of hours per day that DR can be called (4 hours in the U.S. input data) to get the amount of load DR can remove in a day, and uses it only on the two net peak days. Because DR lowers net demand in the net peak hours, it also reduces the capacity the reliability mechanism has to add, with its contribution reduced by an effective load carrying capability that DR shares with batteries and pumped hydro. Grid-connected hydrogen electrolyzers add their spare capacity to the total.

**Cost.** Utilities pay for DR by the megawatt of capacity. The model multiplies the DR capacity by an annual cost per megawatt for each type of provider and counts the payments as an electricity supplier cost recovered in rates. In the U.S. input data, 72.4% of DR is provided by nonenergy industries (which include commercial buildings and industry) and 27.6% by consumers; the cost per megawatt is from [EIA Form 861](https://www.eia.gov/electricity/data/eia861/) data for 2018. <!-- TODO: verify that the Form 861 cost per MW, which is based on potential peak savings, is on the same basis as the model's available (70%) capacity on which it is charged -->

Sources: Brattle Group, [*The National Potential for Load Flexibility*](https://brattlefiles.blob.core.windows.net/files/16639_national_potential_for_load_flexibility_-_final.pdf); California ISO, [*Demand Response Issues and Performance, 2024*](https://www.caiso.com/documents/demand-response-issues-and-performance-2024-mar-14-2025.pdf); and the About tab of the `InputData/elec/DRC` workbook.

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/complementary-electricity-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

---
*This page was last updated in version 5.0.0.*
