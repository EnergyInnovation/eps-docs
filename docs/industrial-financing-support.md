---
title: Industrial Financing Support
---
Clean industrial equipment often costs more to buy than the equipment it replaces, and it pays back through lower fuel costs over many years. Lenders may charge more for equipment they have little experience with. Governments can lower the cost of borrowing for clean equipment in several ways:

* **Interest rate buydowns and concessional loans.** Government pays part of the interest on qualifying loans, or a public lender, such as a green bank, offers loans at below-market rates.
* **Loan guarantees.** Government promises to repay part of a qualifying loan if the borrower defaults. Lenders then charge less, and some lend who would not otherwise.
* **Derisking policies.** Standardized contracts, certainty about offtake or demand, information programs and stable regulation lower the risk lenders see, and so lower rates, without government spending.

The industrial energy efficiency chapter of *Designing Climate Solutions* describes a "cascade" in which public money is used only as far as needed, moving from commercial financing to risk-sharing to direct incentives. It lists low-interest loans among the financing options.

*For a more detailed discussion, see [the chapter on industrial process emissions policies](https://docs.energypolicy.solutions/dcs/policies/industrial-process-emissions-policies/), which lists grants, low-interest loans, loan guarantees, revolving funds and green banks, and [the industrial energy efficiency chapter](https://docs.energypolicy.solutions/dcs/policies/industrial-energy-efficiency/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models It

### The Lever

The lever 'Perc Decrease in Cost of Capital for Clean Industrial Equipment' sets the percent decrease in borrowing costs for clean equipment. It is set separately for each industrial process (heat in five temperature bands, cooling, machine drive, other processes and the facility end uses) and each industry category. A setting of 25 percent turns a 6 percent rate into a 4.5 percent rate.

The cut applies only to the fuels flagged as eligible in the input data for loan support ('IFTQfS Industrial Fuel Types Qualifying for Loans'). Hydrogen qualifies in proportion to the clean share of the hydrogen supply. In the U.S. input data, only electricity qualifies. The cut applies to the interest rate on the loans that finance the equipment and to the cost of capital that industries use when they compare equipment options. A lower cost of capital lowers the annual cost of a purchase relative to fuel costs, which raises the share of eligible equipment bought. The lever cannot raise the cost of capital for fossil equipment.

The same lever also lowers the loan payments the borrowers make, so they spend less on loan payments and the financial sector earns less. The [Industry - Financing and Cost of Capital](industry-financing) page explains how the loan payments are calculated.

### Who Pays: The Instrument Setting

The lever sets the size of the rate cut and so how much equipment is adopted. A separate control setting, 'SoFSbI Share of Financing Support by Instrument', sets how the cut is delivered and who bears the cost. It splits the support across four instruments:

| Instrument | What it represents | Cost to government in the EPS |
| --- | --- | --- |
| interest buydown | Government subsidizes the rate on private loans | The gap between loan payments at the original rate and at the lowered rate, every year |
| green bank | A public lender offers below-market rates | The same as an interest buydown |
| credit guarantee | Government guarantees qualifying loans | A one-time expected-loss cost on qualifying financed purchases, scored the way the U.S. Federal Credit Reform Act scores loan programs |
| pure derisking | Market, regulatory or information changes lower rates | None. Lenders absorb the lower revenue |

The default is 100 percent pure derisking, so using the lever alone costs the government nothing. Users who want to represent a funded program can shift the shares to the other instruments. The shares must add to 1, which the model does not enforce. The shares do not change how much clean equipment is adopted, only who pays.

In the U.S. input data, the guarantee cost rate is 2.5 percent of the guaranteed loan. This sits between the Congressional Budget Office's 2026 estimates for commercial loan programs (1.9 percent) and Department of Energy credit programs (5.7 percent) (Congressional Budget Office, *Estimates of the Cost of Federal Credit Programs in 2026*, January 2026, https://www.cbo.gov/system/files/2026-01/61645-Federal-Credit-Programs.pdf, as cited in the input workbook). Other regions would use the expected loss rate of their own credit programs.

The government's spending enters the model's cash flow accounts as 'indst financing support'. The control setting 'GRA for Industry Financing Support' decides how the government pays for it (by default, deficit spending). Payments to lenders count as revenue to the financial sector. See [Input-Output Model](io-model).

### What the Model Does Not Represent

* The EPS has no credit rationing. The main real-world effect of a loan guarantee, more access to credit for borrowers who would otherwise not get a loan, is not modeled. The guarantee share is an accounting statement of cost, not a model of the guarantee's effect on lending.
* Nothing limits the rate cut to the size of the risk premium a guarantee or derisking program could actually remove.
* The model does not track outstanding loan balances, so it cannot represent a revolving green bank fund with limited lending capacity.
* A penalty on fossil equipment (a higher rate for fossil loans) cannot be represented.

<!-- TODO: P2 V7 / P3 G6 (confirmed in the 5.0 equations; see industry-financing page): the credit guarantee cost is computed on all eligible financed purchases and is not scaled by the lever, so a guarantee share above zero books a cost even when the lever is zero. Prose changes if the model is fixed -->

Steel has its own cost of capital lever for production pathways, described on [Production Pathway Capital Support](production-pathway-capital-support). Cement has no separate lever: cement pathways use this lever's entry for the cement industry and the highest-temperature heat band. The lever on this page also reaches the generic equipment in both industries.

---
*This page was last updated in version 5.0.0.*
