---
title: Industry - Financing and Cost of Capital
---
## General Notes

This page explains how the Energy Policy Simulator (EPS) treats the money side of industrial equipment purchases: how much of each purchase is borrowed, how the loans are repaid, what return the industry demands, and how government support changes those numbers. It covers three connected pieces:

* **Cost of capital and the hurdle premium.** These set how heavily the model weighs an equipment's purchase price against its future fuel costs when industries choose between technologies (the decision side).
* **Loans and repayments.** A share of each equipment purchase is financed. The loan payments, not the purchase price, are what the borrowing industry pays over the following years (the cash side).
* **Government support.** Three families of policy act here: lower financing costs for clean equipment, a tax credit on the purchase of clean heat equipment (an investment credit), and a credit on the clean heat the equipment produces (a production credit). The page also explains how the government's cost reaches the cash flow accounts.

The structure is the same in every EPS region. The size of the financed share, the repayment period, each industry's cost of capital and which fuels qualify for support are input data, and the U.S. EPS values are described in the Input Data section at the end of this page. The structures live in the 'Industry - Main' view (decision side) and the 'Industry - Cash Flow' view (loans, support and ledgers). Related pages: the choice among fuels is described in [Industry - Fuel Choice](industry-fuel-choice), the overall industry cash flow structure in [Industry and Agriculture - Cash Flow](industry-ag-cash), and thermal battery equipment, which uses the same financing structure, in [Industry - Thermal Batteries](industry-thermal-batteries).

### Two Uses of the Cost of Capital

The model uses an industry's cost of capital for two different jobs, and the two jobs use different rates on purpose.

| | Decision side | Cash side |
| --- | --- | --- |
| Question it answers | Which equipment (fuel) does the industry choose for a new purchase? | What does the industry actually pay the lender, year by year? |
| Rate | 'BCoISC Weighted Average Cost of Capital by Industry' (a weighted average of the cost of equity and the cost of debt) | 'BCoISC Financing Interest Rate by Industry' (the cost of debt only) |
| Applies to | Purchase price, spread over the repayment period | The financed share of the purchase only |
| Extra hurdle premium | Added to the discount rate for future savings only | None |

The unfinanced share of each purchase is paid up front and carries no financing charge in the cash flow accounts at all, so the model never charges the cost of equity as a cash payment.

### Pretax Basis

Both rates are pretax and real (inflation removed). The debt rate is pretax because lenders receive pretax interest, and the model books loan repayments as revenue to the financial sector. The weighted average cost of capital is pretax because the equipment choice discounts pretax cash flows: the model does not apply a corporate income tax to fuel, carbon tax or capital in this choice.

<!-- SCREENSHOT NEEDED: View "Industry - Cash Flow" in EPS.mdl 5.0.0, showing 'BCoISC Weighted Average Cost of Capital by Industry', 'BCoISC Financing Interest Rate by Industry', 'Cost of Capital by Industry Fuel and Process', 'Financing Interest Rate by Industry', 'Capital Recovery Factor by Industry Fuel and Process' and 'Annuity Factor by Industry Fuel and Process' with the BAU twins. Suggested filename: industry-financing-CostOfCapital.png -->

## Cost of Capital

### Industry Rates

We read two input files, each with one value per industry category: the weighted average cost of capital ('BCoISC Weighted Average Cost of Capital by Industry') and the interest rate on debt ('BCoISC Financing Interest Rate by Industry'). Inflation is removed before the values are stored, using rreal = (1 + rnom) / (1 + i) - 1, because the EPS works in constant dollars.

In the U.S. EPS, both files are built from the sector cost of capital tables published by Aswath Damodaran of the NYU Stern School of Business ("Cost of equity and capital (updateable)", https://people.stern.nyu.edu/adamodar/New_Home_Page/datafile/wacc.html, 2026 update). The debt rate is the pretax cost of debt column. The weighted average cost of capital is rebuilt on a pretax basis in the input workbook (the equity share times the cost of equity, plus the debt share times the pretax cost of debt), using the average of four annual vintages of each sector's equity beta, because a single year's beta swings widely for some sectors. Other regions replace these two files with their own sector data. The workbook's About tab explains the sources and the steps.

### Rates by Fuel and Process

The two industry rates are then expanded into versions that also depend on the fuel and the process, because the cost-of-capital policy lever can lower the rate for some purchases and not others.

'Cost of Capital by Industry Fuel and Process' = 'BCoISC Weighted Average Cost of Capital by Industry' x (1 - 'Perc Decrease in Cost of Capital for Clean Industrial Equipment This Year' x 'Industrial Fuel Eligibility for Clean Heat Loans').

'Financing Interest Rate by Industry' (which has the fuel and process subscripts, unlike the 'BCoISC' input of the same name) is built the same way from 'BCoISC Financing Interest Rate by Industry'.

The lever has a value for each industrial process and industry category. 'Industrial Fuel Eligibility for Clean Heat Loans' is 1 for fuels that qualify for the lower rate and 0 otherwise. It comes from the input data 'IFTQfS Industrial Fuel Types Qualifying for Loans', with one exception: hydrogen's value is the larger of its input flag and 'Clean Share of Industry Hydrogen Demand', so hydrogen qualifies in proportion to how clean the hydrogen supply is. In the U.S. EPS, only electricity is flagged as qualifying.

The BAU case uses the unreduced 'BCoISC' rates directly ('BAU Capital Recovery Factor by Industry Fuel and Process' and 'BAU Annuity Factor by Industry Fuel and Process' are computed once, at the start of the run).

## Choosing Equipment: Capital Recovery and the Hurdle Premium

When the model decides which fuel an industry's new equipment will use ([Industry - Fuel Choice](industry-fuel-choice)), it compares the present value of the cost per unit of energy service for each option. Two financing variables shape that comparison.

### Capital Cost

We take the equipment purchase price per unit of energy, 'Industrial Equipment Capital Cost per Unit Energy Before Clean Heat Subsidy'. For heating processes, we subtract the investment credit per unit of energy ('Clean Industrial Heat Investment Subsidy Rate', described below) but never below zero. This gives 'Industrial Equipment Capital Cost per Unit Annual Energy Use'.

We then convert the price into a yearly cost by multiplying by 'Capital Recovery Factor by Industry Fuel and Process'. This is the standard loan payment factor,

rate x (1 + rate)^n / ((1 + rate)^n - 1),

where the rate is 'Cost of Capital by Industry Fuel and Process' and n is the repayment period 'RPfFISCC Repayment Period for Financed Industry Sector Capital Costs' for that process. The result is 'Industrial Equipment Annualized Capital Costs per Unit Energy'. To compare it with fuel costs that arrive in future years, we take its present value over the repayment window using 'Industrial Equipment Capital Annuity Factor', which discounts at the weighted average cost of capital only. Because the factor and the annuity use the same rate and the same period, the present value of the capital cost is close to the purchase price itself, which is the intent: the purchase price enters the choice at roughly its sticker price. A policy that lowers the rate in the recovery factor lowers this present value, and so makes the affected equipment more attractive.

<!-- TODO: P2 S3: the capital recovery formulas are written with ZIDZ, so they return 0 rather than 1/n if a rate were ever exactly zero (not reachable from the web app) -->

### Hurdle Premium

Future costs (fuel, fuel taxes, the carbon tax and the clean heat production credit) are discounted differently. 'Present Value Discount and Lifetime Window Denominator' uses a discount rate equal to 'BCoISC Weighted Average Cost of Capital by Industry' plus 'HRPfIEP Hurdle Rate Premium for Industrial Equipment Purchases', counted only over the equipment's average lifetime ('IESD Average Age at Which Equipment Retires'). A matching unmasked version ('Present Value Unmasked Decision Discount Factor') is used for the length-limited production credit.

The premium represents a well-documented pattern: industrial buyers undervalue future energy savings compared with an upfront price (the "energy efficiency gap"), and require payback far faster than a financial calculation would justify. A premium on future savings, but not on the purchase price, captures that asymmetry. Putting the premium on the purchase price as well would scale all fuels' costs by nearly the same factor and cancel out of the relative-cost choice. The premium is a decision parameter only. Actual loan payments never include it.

In the U.S. EPS, the premium is set so that the average decision discount rate across the 25 industries is a 20 percent real hurdle rate: 'HRPfIEP Hurdle Rate Premium for Industrial Equipment Purchases' = 0.20 minus the simple average of the 25 values of the weighted average cost of capital. The About tab of the input workbook anchors the 20 percent target on industry-specific evidence: the U.S. Energy Information Administration NEMS industrial payback acceptance curve, Warfel 1998, the 20 percent rate in the NEMS residential module, and EU model practice (flagged there as unverified). It treats the NEMS commercial premiums as an upper bound. It also lists the plant audit studies of Anderson and Newell 2004 and Qiu, Wang and Wang 2015, but uses them for a separate payback acceptance input, not for this premium. **Because of this link, any edit to the cost of capital file requires recomputing the premium, or the target silently drifts.** Other regions would set their own target and recompute the premium the same way.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'HRPfIEP Hurdle Rate Premium for Industrial Equipment Purchases', 'Industrial Equipment Annualized Capital Costs per Unit Energy', 'Present Value of Industrial Equipment Annualized Capital Costs', 'Industrial Equipment Capital Annuity Factor' and the present value variables for fuel, tax and clean heat credits. Suggested filename: industry-financing-HurdlePremium.png -->

## Loans and Repayments

### How Much Is Financed

The input data 'SoICETAF Share of Industry Capital Expenditures That Are Financed' gives the share of each industry's equipment spending that is borrowed. In the U.S. EPS it is 50 percent for most industries and 80 percent for agriculture and for construction, where mobile equipment dominates spending (the 50 percent follows an ACEEE assumption, and the Equipment Leasing & Finance Foundation 2024 Horizon Report, Table A8, is cited on the About tab). The same share is applied to every kind of industrial equipment purchase: fuel-using equipment, thermal batteries, chemicals abatement equipment, carbon capture equipment, efficiency and waste heat measure equipment, and cement and steel pathway equipment. The sector pages ([Industry - Steel](industry-steel), [Industry - Cement](industry-cement), [Industry - Chemicals](industry-chemicals), [Industry - Efficiency Measures](industry-efficiency-measures), [CCS](ccs)) describe where each of those purchases is calculated. This page describes the general fuel-using equipment ladder, and the others follow the same pattern.

### Repayment Ladders

Each year's new purchases are repaid in equal annual payments over a fixed period. For new fuel-using equipment, 'Annual Financing Repayment for Newly Purchased Industrial Equipment' (by industry category and process) is:

* the purchase price per unit of energy ('Industrial Equipment Capital Cost per Unit Energy Before Clean Heat Subsidy'), times the potential energy use of new equipment ('New Industrial Equipment Potential Energy Use by Fuel Type and Process'), times 'Annuity Factor by Industry Fuel and Process', summed over fuels;
* plus, for heating processes, the thermal battery purchase ('TBCC Thermal Battery Capital Cost per Unit Annual Energy Served' times 'Thermal Battery New Energy Service'), financed at the electric equipment's annuity factor;
* plus the capital for chemicals abatement options ('Chemicals Abatement Capital Cost by Industry and Process');
* all multiplied by the financed share.

The annuity factor has the same formula as the capital recovery factor above but uses the cost of debt: 'Annuity Factor by Industry Fuel and Process' is computed from 'Financing Interest Rate by Industry' and the repayment period for the process. The payment is calculated on the purchase price before any clean heat investment credit, because the credit is paid separately (see Clean Heat Credits below).

Each year's payments continue for exactly 'RPfFISCC Repayment Period for Financed Industry Sector Capital Costs' years (10 for every process in the U.S. EPS), then end. We track this with a level and two flows:

* 'Annual Industrial Equipment Financing Repayments Expiring After Repayment Period' is the annual payment from that many years ago (a fixed delay equal to the repayment period).
* 'Last Year Financing Repayments for Industrial Equipment' is a stock that adds each year's new payment and removes the expiring one.
* 'This Year Financing Repayments for Industrial Equipment' (by industry category) is last year's total, plus this year's new payments, minus the expiring payments, summed over processes. The cement and steel branches add their own pathway equipment ladders.

'BAU This Year Financing Repayments for Industrial Equipment' is the same calculation for the BAU case, using BAU purchases, the unreduced BAU annuity factor and the BAU price before any subsidy ('BAU Industrial Equipment Capital Cost per Unit Energy Before Subsidy'), the same basis as the policy case.  For heat processes, the BAU price buyers see when they choose equipment ('BAU Industrial Equipment Capital Cost per Unit Energy After Subsidy') is that price less the BAU clean heat investment subsidy. 'Change in Financing Repayments for Industrial Equipment' is the policy value minus the BAU value.

<!-- SCREENSHOT NEEDED: View "Industry - Cash Flow" in EPS.mdl 5.0.0, showing the repayment ladder: 'Annual Financing Repayment for Newly Purchased Industrial Equipment', 'Annual Industrial Equipment Financing Repayments Expiring After Repayment Period', 'Last Year Financing Repayments for Industrial Equipment', 'This Year Financing Repayments for Industrial Equipment' and the BAU twins. Suggested filename: industry-financing-RepaymentLadder.png -->

## Cash Flows From Financing

Equipment purchases and loan payments reach the cash flow accounts as follows. The accounts are described in [Industry and Agriculture - Cash Flow](industry-ag-cash), and the same pattern holds for the other financed equipment types.

**Upfront capital cost.** The change in new equipment spending ('Change in Upfront Capital Expenditures on New Industrial Equipment', policy minus BAU) is revenue for the industries that make and install the equipment. It is assigned to those industries' ISIC codes in the 'Industry Sector Change in Capital and OM Spending by Recipient ISIC Code' calculation. The spending is measured before any clean heat investment credit, so the credit does not shrink the revenue that reaches equipment makers.

**The financed share.** We split the upfront spending in two using the financed share: 'Change in Upfront Capital Expenditures by Industry for Financed Equipment' and 'Change in Upfront Capital Expenditures by Industry for Non Financed Equipment'.

* *Unfinanced spending* is paid by the buying industry in the year of purchase. In the accounts by cash flow entity, coal suppliers, the oil, gas and refined fuel industries and all other industries each pay their own.
* *Financed spending* is advanced by the lender. The model books it as spending by the nonenergy industries entity for every industry category (the lender is ISIC 64T66, financial and insurance activities, which is a nonenergy industry), and in the ISIC expenditure accounts it is assigned to ISIC 64T66. The borrower then pays only its loan payments over time.

**Loan payments.** 'Change in Financing Repayments for Industrial Equipment' is added to 'Change in Miscellaneous Expenditures by Industry' (together with the repayments for efficiency measure and carbon capture equipment). It is revenue to the nonenergy industries entity, and to ISIC 64T66 in the ISIC revenue accounts. So the spending that a government support policy changes is the loan payments, and the money flows to the financial sector.

**Passthrough.** The expenditures that industries pass through to buyers in higher prices ('Direct Change in Expenditures by Industry Without Most Production Effects') include the loan payments and the unfinanced upfront spending. They do not include financed upfront spending, because only the payments are the borrower's cost.

<!-- TODO: P2 x09#75: the ISIC 64T66 revenue from financing repayments is taxed by the VAT calculation ('VoSTR VAT or Sales Tax Rate'), which the P2 review estimated at $0.1-0.5B per year in the U.S. EPS; the equations are unchanged on 9858f25e -->

## Government Support for Clean Equipment

### Lower Financing Costs

The lever 'Perc Decrease in Cost of Capital for Clean Industrial Equipment' lowers the borrowing rate for clean equipment by a percent, separately for each industrial process and industry category. A setting of 25 percent turns a 6 percent rate into 4.5 percent. The lever acts on both rates described above: the decision side ('Cost of Capital by Industry Fuel and Process', which lowers the annualized capital cost and so raises the share of clean equipment) and the cash side ('Financing Interest Rate by Industry', which lowers the loan payments). It only applies to fuels flagged as eligible in 'Industrial Fuel Eligibility for Clean Heat Loans'. Because it acts only on eligible fuels, it lowers the rate for clean equipment relative to others; it cannot raise the rate on fossil equipment.

The lever sets the size of the rate cut, and therefore how much clean equipment is adopted. It does not say who pays for the cut. That depends on how the support is delivered. The control setting 'SoFSbI Share of Financing Support by Instrument' splits the support across four instruments, with shares that should sum to 1:

| Instrument | Who bears the cost | How the model books it |
| --- | --- | --- |
| interest buydown | Government pays the interest spread on qualifying loans each year; lenders are made whole | Government pays 'Government Interest Spread Payments for Industrial Equipment' |
| green bank | A public lender offers below-market rates; the concessional spread is the annual cost | Same cost as an interest buydown |
| credit guarantee | Government guarantees qualifying loans | One-time cost at origination, 'Government Credit Guarantee Subsidy Cost for Industrial Equipment' |
| pure derisking | Standardization, offtake certainty, information programs and stable regulation lower rates without any government spending | No government cost; lenders absorb the lower revenue |

The default is 100 percent pure derisking, which gives no government cost at any lever setting. A scenario author opts into fiscal costs by changing the shares.

**Interest spread cost.** To find the cost of the rate cut without mixing in changes in the volume of lending, we compute a second set of repayment ladders at the unsubsidized rate, using the policy case's own purchases. 'Annual Financing Repayment for Newly Purchased Industrial Equipment at Unsubsidized Rate' uses 'BAU Annuity Factor by Industry Fuel and Process' (the unreduced rate) with the same policy-case purchases and prices. Its stock and expiring flows, 'Last Year Financing Repayments for Industrial Equipment at Unsubsidized Rate' and 'This Year Financing Repayments for Industrial Equipment at Unsubsidized Rate', mirror the main ladder. 'Interest Rate Subsidy Value for Industrial Equipment' (by industry category) is then the larger of zero and the unsubsidized payments minus the actual payments. 'Government Interest Spread Payments for Industrial Equipment' is the sum of that value over industries times the combined buydown and green bank shares.

**Credit guarantee cost.** 'Government Credit Guarantee Subsidy Cost for Industrial Equipment' is the guarantee share, times 'CGSCR Credit Guarantee Subsidy Cost Rate', times the sum of 'New Qualifying Financed Industrial Capital Expenditures'. That last variable is the financed purchase price of new fuel-using equipment for fuels flagged as eligible for loans. The cost rate is a one-time fraction of the guaranteed principal, scored on the U.S. Federal Credit Reform Act budget basis (the expected cost of defaults net of fees), not an annual interest rate. The U.S. value of 0.025 sits between the Congressional Budget Office's 2026 estimates for commercial loan programs (1.9 percent) and Department of Energy credit programs (5.7 percent); the source is *Estimates of the Cost of Federal Credit Programs in 2026* (Congressional Budget Office, January 2026, https://www.cbo.gov/system/files/2026-01/61645-Federal-Credit-Programs.pdf), as cited in the input workbook. Other regions replace the value with their own credit program's expected loss rate.

<!-- TODO: P2 V7 / P3 G6 (confirmed in the 5.0 equations): 'New Qualifying Financed Industrial Capital Expenditures' is not scaled by the lever, not limited to the processes and industries where the lever is set, and not netted against BAU, so any credit guarantee share above zero books a cost on all eligible financed purchases even when 'Perc Decrease in Cost of Capital for Clean Industrial Equipment' is zero. It also leaves out thermal battery, chemicals abatement, and cement and steel pathway capital, which the interest spread cost does include. Inert at the default 'SoFSbI' setting (100 percent pure derisking). Prose changes if the model is fixed -->

**Total cost and where it goes.** 'Government Cost of Industrial Financing Support' is the sum of the spread payments and the guarantee cost.

* It is a government expenditure (included in 'Industry Sector Change in Nonenergy Expenditures by Entity') and a cash flow of the type 'indst financing support' in 'Change in Government Cash Flow by Cash Flow Type'.
* The matching revenue goes to lenders: 'Government Financing Support Payments to Lenders' (equal to the total cost) is added to revenue for the nonenergy industries entity and to ISIC 64T66. Under the guarantee, lenders keep the revenue lost to the lower rate but receive this payment as compensation for expected losses.
* These payments are not treated as a transfer at the input-output handoff (see Government Revenue Accounting below). They replace the production revenue lenders give up for the same lending service.

The input workbook notes two limits of this structure. First, the model has no credit rationing, so the main real-world effect of a guarantee (more access to credit) is not represented, and nothing limits the rate cut to the size of the risk premium a guarantee could remove. Second, the model does not track the outstanding loan balance (only the flow of payments), so a revolving fund for a green bank cannot be represented; the green bank share is treated the same as an interest buydown.

<!-- SCREENSHOT NEEDED: View "Industry - Cash Flow" in EPS.mdl 5.0.0, showing 'SoFSbI Share of Financing Support by Instrument', the unsubsidized-rate repayment ladders, 'Interest Rate Subsidy Value for Industrial Equipment', 'Government Interest Spread Payments for Industrial Equipment', 'Government Credit Guarantee Subsidy Cost for Industrial Equipment', 'Government Cost of Industrial Financing Support' and 'Government Financing Support Payments to Lenders'. Suggested filename: industry-financing-GovtSupport.png -->

### Clean Heat Credits

Two further subsidies apply to industrial heating (the five heat temperature bands of 'industrial heating process': below 100 C, 100 to 200 C, 200 to 500 C, 500 to 1000 C, and above 1000 C) when the heat comes from a qualifying fuel.

**Investment credit.** 'Clean Industrial Heat Investment Subsidy Rate' (by industry category, heating process and fuel) is the purchase price per unit of energy times the sum of two shares: the baseline credit 'BCHSR BAU Clean Heat Investment Subsidy Rate' and the policy lever 'Perc Subsidy for Clean Industrial Heat Equipment This Year', with the lever multiplied by 'Industry Eligibility for Clean Heat Credits'. The product is multiplied by 'Industrial Fuel Eligibility for Clean Heat Investment Subsidy', which comes from 'IFTQfS Industrial Fuel Types Qualifying for Clean Heat Investment Subsidy' (hydrogen again qualifies in proportion to its clean share). The credit lowers the price used in the equipment choice, as described above, and the government pays 'Clean Industrial Heat Investment Subsidy Amount Paid' = the rate times the potential energy use of new equipment. The amount paid does not reduce equipment spending or the loan: borrowing and spending are measured on the pre-credit price.

**Production credit.** The credit pays per unit of energy that qualifying fuels deliver to heating equipment. The rate by fuel type, 'Clean Industrial Heat Subsidy Rate by Fuel Type', is the lever 'Subsidy for Clean Industrial Heat Production This Year' divided by 'BpTPEU BTU per Medium Primary Energy Unit' plus the baseline 'BCHSR BAU Clean Heat Production Subsidy Rate', times 'Industrial Fuel Eligibility for Clean Heat Production Subsidy' (from 'IFTQfS Industrial Fuel Types Qualifying for Clean Heat Production Subsidy'). The lever is entered in the region's output currency per medium primary energy unit, the energy unit the web app displays (a million BTU in the U.S. EPS). It is converted to dollars, and the division by 'BpTPEU BTU per Medium Primary Energy Unit' converts it to dollars per BTU. A region that changes its medium display unit changes the meaning of the lever setting along with it.

The rate is locked to each year's equipment, the way a real tax credit is tied to the placed-in-service date. 'Clean Industrial Heat Production Subsidy Rate by Equipment Vintage' sets the rate in the year of installation, holds it, and ends it after 'BCHPD BAU Clean Heat PTC Duration' years. 'Industrial Clean Heat Production Subsidy Amount Paid' then multiplies the vintage rate by the energy each vintage uses from each fuel (the vintage's output, its fuel shares at installation, its energy intensity, and the waste heat recovery and efficiency measure multipliers), plus this year's new equipment at the current rate. Equipment that existed at the start of the run earns no credit. The iron and steel industry is excluded from this generic calculation (its value is zero), because the [steel pathway module](industry-steel) pays its own production credit using the same lever.

In the equipment choice, the production credit enters as a present value: the rate times 'Clean Industrial Heat Subsidy Annuity Factor', which counts only the years of the credit's duration and discounts at the decision rate (including the hurdle premium). 'Present Value of Industrial Equipment Costs per Unit Energy including Clean Heat Subsidy' subtracts that value from the present value of fuel and tax costs for heating processes.

The same lever rate also sets the credit that clean hydrogen buyers earn on hydrogen used for industrial heating ('Clean Industrial Heat Production Credit Rate before Eligibility', used by 'Clean Hydrogen Buyer Credit by Sector'; see [Hydrogen Supply](hydrogen-supply)).

**Who can claim.** The control setting 'Industry Eligibility for Clean Heat Credits' (by industry category, default 1) decides whether an industry can claim the policy credits. A value of 1 gives the full lever. A value of 0 means the industry gets only the baseline credits already in the input data. A fraction scales the policy credits. The same setting applies to the thermal battery credits and to the cement and steel pathway heat credits. The clean hydrogen buyer credit is averaged over all industry and does not follow this setting.

**Baseline credits.** The baseline rates and the qualifying fuel lists are input data. In the U.S. EPS, the baseline credit rates are zero for every heat band and year (the About tab notes that there are no federal clean industrial heat subsidies in the U.S.), and only electricity qualifies for the credits and the loan support: each of the three qualifying fuel files flags electricity as 1 and all other fuels, including biomass, as 0. The production credit duration, 'BCHPD BAU Clean Heat PTC Duration', is 10 years in the U.S. EPS. Despite its name, this one input sets the duration of both the baseline and the policy production credits.

<!-- SCREENSHOT NEEDED: View "Industry - Main" in EPS.mdl 5.0.0, showing 'Clean Industrial Heat Investment Subsidy Rate', 'Clean Industrial Heat Subsidy Rate by Fuel Type', 'Clean Industrial Heat Subsidy Annuity Factor', 'Present Value of Clean Industrial Heat Subsidy', and the eligibility variables. Suggested filename: industry-financing-CleanHeatCredits.png -->

<!-- SCREENSHOT NEEDED: View "Industry - Cash Flow" in EPS.mdl 5.0.0, showing 'Clean Industrial Heat Production Subsidy Rate by Equipment Vintage', 'Industrial Clean Heat Production Subsidy Amount Paid', 'Clean Industrial Heat Investment Subsidy Amount Paid' and the 'Change in Industrial Clean Heat ... Subsidies Paid' variables. Suggested filename: industry-financing-CleanHeatPaid.png -->

### Cash Flows From the Credits

The government's payments are 'Change in Industrial Clean Heat Investment Subsidies Paid' and 'Change in Industrial Clean Heat Production Subsidies Paid' (each is the policy case minus the BAU case). They enter the cash flow accounts as follows:

* They are part of 'Industry Sector Change in Government Subsidy Amount Paid' (with the other industry subsidies), which is a government expenditure and revenue for the nonenergy industries entity ('Industry Sector Change in Government Subsidy Payments by Entity').
* In the ISIC revenue accounts ('Industry Sector Change in Government Subsidy Payments by ISIC Code'), production credits go to the receiving industry's own ISIC code, and investment credits go to ISIC 64T66, the financial sector.
* Subsidies reduce the expenditures an industry passes through to buyers (they are subtracted in 'Direct Change in Expenditures by Industry Without Most Production Effects').
* They are part of the government cash flow type 'indst clean heat subsidy', along with the thermal battery credits and the cement and steel pathway heat credits.

## Government Revenue Accounting and the Input-Output Handoff

Every change in government spending has to be paid for somehow. The control settings 'GRA for Industry Financing Support' and 'GRA for Industry Clean Heat Subsidies' set how the government makes up the cost of the two cash flow types 'indst financing support' and 'indst clean heat subsidy', as weights across five mechanisms (regular spending, deficit spending, household taxes, payroll taxes, corporate taxes). In the U.S. EPS, both assign all their weight to deficit spending. The 'This Year' versions in the Policy Implementation Schedule view apply the selected implementation schedule. See [Input-Output Model](io-model) for how the mechanisms work.

The input-output model should respond to production, not to transfers of money that have no production behind them. At the handoff to the input-output model, 'Change in Government Transfer Payments Included in Nonenergy Industry Revenue by ISIC Code' subtracts government subsidy payments to industry and carbon tax rebates from industry revenue ('Industry Contribution to Change in Global Output by ISIC Code before Passthrough Costs'). The cash flow accounts by entity keep the transfers, so the accounting checks still balance. The government's financing support payments to lenders are deliberately not removed: they replace the revenue lenders would otherwise earn for the same lending service, so they count as output.

## Policy Levers

| Lever (Policy Control Center) | What it does |
| --- | --- |
| 'Perc Decrease in Cost of Capital for Clean Industrial Equipment' (by process and industry) | Lowers the weighted average cost of capital and the loan interest rate for eligible fuels. The control setting 'SoFSbI Share of Financing Support by Instrument' decides who pays |
| 'Perc Subsidy for Clean Industrial Heat Equipment' (by heat band) | Investment credit: a share of the purchase price for eligible fuel heating equipment |
| 'Subsidy for Clean Industrial Heat Production' (by heat band) | Production credit: currency per medium primary energy unit (a million BTU in the U.S. EPS) of energy from eligible fuels, for the credit duration |

See the Policy Design Guide pages [Industrial Financing Support](industrial-financing-support) and [Clean Industrial Heat Subsidies](clean-industrial-heat-subsidies). The thermal battery levers are on [Thermal Battery Subsidies](thermal-battery-subsidies).

## Input Data

| Input | What it holds | U.S. EPS source |
| --- | --- | --- |
| BCoISC (two files: WACCbI and FIRbI) | Weighted average cost of capital and cost of debt by industry (real, pretax) | Damodaran, NYU Stern, sector cost of capital data (wacc.html, 2026), with the pretax rebuild documented on the workbook's About tab |
| HRPfIEP | Hurdle rate premium | Target 20 percent decision rate minus the mean of the 25 WACC values; target anchored on EIA NEMS industrial payback acceptance, Warfel (1998), the NEMS residential module and EU model practice, listed on the About tab (some secondhand values are flagged unverified there) |
| SoICETAF | Share of equipment spending that is financed | ACEEE assumption of 50 percent (80 percent for agriculture and construction); Equipment Leasing & Finance Foundation, 2024 Horizon Report, Table A8 |
| RPfFISCC | Repayment period by process | No external source (10 years) |
| IFTQfS (three files: loans, investment, production) | Which fuels qualify for the loan support, investment credit and production credit | No source needed (Boolean choice; electricity only) |
| BCHSR (two files: investment, production) | Baseline clean heat credit rates by heat band and year | No source needed (zero: no federal clean industrial heat subsidies in the U.S.) |
| BCHPD | Duration of the production credit | Assumption of 10 years |
| CGSCR | One-time budget cost of guaranteeing a dollar of loans | Congressional Budget Office, *Estimates of the Cost of Federal Credit Programs in 2026* (January 2026) |
| SoFSbI (control setting) | Share of financing support by instrument | Scenario assumption (default: 100 percent pure derisking) |
| GRA (files 'GRA-indstfinancing' and 'GRA-indstcleanheat') | Government revenue accounting weights | No source needed |

<!-- TODO: verify (narrowed): the Damodaran page (https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/wacc.html, data as of January 2026, cost of capital by industry with beta, cost of debt and WACC columns) was read and matches the table. The CBO report returned HTTP 403, and the EIA NEMS documentation, Warfel (1998) and the ELFF Horizon Report were not checked -->

---
*This page was last updated in version 5.0.0.*
