---
title: Clean Materials Contracts for Difference
---
A carbon contract for difference (CCfD) is an agreement between a government and a producer. The producer receives a fixed payment for every ton of CO<sub>2</sub> it avoids compared with a reference technology. The payment is the "strike price" set in the contract, less the carbon price the producer already pays. If a carbon price exists and rises, the payment shrinks. In a two-sided contract, the producer pays the difference back to the government when the carbon price exceeds the strike price. The contract runs for a fixed number of years, which gives investors a predictable revenue stream for a new plant.

CCfDs address a main obstacle to building first-of-a-kind low-carbon plants: uncertainty about whether a carbon price will be high enough, for long enough, to repay the extra cost. They suit technologies that cost much more than the conventional route today. Germany's climate protection contracts work in this way: the contract term is 15 years, and payments are made per tonne of CO<sub>2</sub> saved relative to a reference system, with the amount depending on energy prices and the CO<sub>2</sub> price. *(Source: Federal Ministry for Economic Affairs and Energy, funding programme for carbon contracts for difference (Richtlinie zur Foerderung von CO2-armen Produktionsverfahren in der Industrie durch CO2-Differenzvertraege, 4 May 2026), as listed on https://www.foerderdatenbank.de/FDB/Content/DE/Foerderprogramm/Bund/BMWi/co2-differenzvertraege-konsortien.html. The Dutch SDE++ program was removed from this sentence because the RVO page read does not describe it as a carbon contract for difference.)* Richstein and Neuhoff (2022) summarize the design of such contracts.

*Reference: Richstein, J.C. and K. Neuhoff. 2022. Carbon contracts-for-difference: how to de-risk innovative investments for a low-carbon industry transition. iScience 25(8). (Taken from the web app help text for the steel contract; not re-read for this draft.)* <!-- TODO: source needed (narrowed): the Richstein and Neuhoff (2022) article could not be fetched (HTTP 403 from the publisher site), so the description of one-sided and two-sided contracts above is not checked against it -->

## How the EPS Models It

The EPS has a CCfD for steel and for cement, and a chemicals abatement payment that can be switched into a CCfD. All three work in any region. The module pages explain how each payment enters the pathway choice and the cash flows.

### Steel

* 'Steel CCfD Strike Price' (0 to 300 in the region's output currency per metric ton of CO<sub>2</sub>e, default 0) is the strike price. A value of 0 turns the program off. The module reads 'Steel CCfD Strike Price This Year', which converts the setting to dollars.
* 'Steel CCfD Contract Length' (5 to 25 years, default 15) is how long new capacity is paid. It has no "This Year" twin.
* 'Boolean Steel CCfD Is Two Sided' (0 or 1, default 0) makes the contract two-sided when set to 1. It has no "This Year" twin.

The payment per ton of steel is the CO<sub>2</sub> avoided per ton (the traditional blast furnace route's direct intensity less the pathway's, for pathways flagged as qualifying) times the strike price less the carbon price the pathway faces. New capacity enters a contract in the year it is built. Investors count the discounted payments against the cost of the new plant, so the contract shifts the choice of pathway for new capacity. The payment on capacity already under contract uses this year's strike price, not the strike in force when the contract began. See [Industry - Steel](industry-steel#carbon-contract-for-difference).

### Cement

* 'Cement CCfD Strike Price' (0 to 300 in the region's output currency per metric ton of CO<sub>2</sub>e, default 0) is the strike price. The module reads the "This Year" variable, which converts the setting to dollars.
* 'Cement CCfD Contract Length' (5 to 20 years, default 15) is the contract term. It has no "This Year" twin.

New kilns, and capture retrofits, on pathways that emit less than the conventional kiln sign a contract. The payment is the strike price less the carbon price the kiln already pays and less any per-ton capture credit it already receives, times the CO<sub>2</sub> abated per ton of clinker. This one-sided part is never negative. Whether contracts are two-sided is an input, not a lever: 'CCTS Cement CCfD Two Sided Share' gives the share of contracts that pay back when the carbon price exceeds the strike, so the total payment can be negative. In the U.S. input data this share is 1 (fully two-sided). The capture credit can reduce the one-sided payment to zero, but it never causes a payback. Because each year's contracts are signed at that year's strike price, the module tracks the average strike of the active contracts. See [Industry - Cement](industry-cement#policy-levers-and-how-they-act-in-the-module).

### Chemicals

* 'Chemicals Abatement Payment per Ton CO2' (0 to 300 in the region's output currency per metric ton of CO<sub>2</sub>e, default 0) is set separately for each of the four chemicals abatement options (hydrogen injection, electrified heat, bio feedstock and recycled feedstock). The module reads 'Chemicals Abatement Payment per Ton CO2 in Dollars' or, with the contract switch off, 'Chemicals Abatement Payment per Ton CO2 This Year'.
* 'Chemicals Abatement Payment Is Contract for Difference' (0 or 1, default 0) selects the form. At 0, the payment is a flat amount per ton avoided, like a production credit, paid on every converted ton every year and scaled by its implementation schedule. At 1, the setting is a strike price and the payment is a fixed-term contract. This lever has no "This Year" twin.
* 'Chemicals CCfD Contract Length' (5 to 25 years, default 15) is the contract term. It has no "This Year" twin.

With the switch at 1, each year's newly converted fraction of each option signs a contract at that year's strike, as long as the strike is above the carbon price the plant faces. The policy implementation schedule sets the share of newly converted plants that sign. It does not scale the strike. Two stocks per option, the fraction under contract and the contracted strike value, let each contract keep the strike it signed at until the term ends. The payment per contracted ton is the average contracted strike less the carbon price, never below zero. When the carbon price exceeds the strike, the plant instead pays back 'CCTSS Chemicals CCfD Two Sided Share' times the excess. In the U.S. input data this share is 1 (fully two-sided), so a payment turns negative when the carbon price passes the strike. A plant that chooses an option counts the expected value of the contract against its cost, discounted over the contract term at the industry financing interest rate. It counts only the one-sided part, so a possible payback does not enter the choice. The carbon price the plant faces includes the compliance price of the chemicals intensity standard if one is active. See [Industry - Chemicals](industry-chemicals#abatement-payment-as-a-contract-for-difference) and [Chemicals Abatement Options](chemicals-abatement-options).

### Comparing the three materials

* The reference differs: traditional blast furnace steel for steel, the conventional dry kiln with precalciner for cement, and, for chemicals, the process CO<sub>2</sub> that each abatement option avoids. The same strike price therefore pays for different amounts of abatement. Steel, cement and chemicals strike prices are all entered in the region's output currency and converted to dollars.
* Steel, cement and chemicals contracts are tied to a contract term and to the capacity or converted fraction that signed. Cement and chemicals track the strike each cohort signed at and average it over the contracts paid this year. Steel uses this year's strike for all contracted capacity. The implementation schedule scales the strike price for steel and cement, while for chemicals it sets the share of newly converted plants that sign. Without the chemicals contract switch, chemicals payments follow the converted tons each year.
* Government payments from all three programs are recorded under the government cash flow type 'indst clean materials support' and are funded according to the control setting 'GRA for Industry Clean Materials Support' (see [Clean Materials Purchase Commitments](clean-materials-purchase-commitments)).
* The Policy Control Center also holds a separate 'Hydrogen CfD Strike Price' for hydrogen production. It belongs to the hydrogen policies and is described on [Hydrogen Contracts for Difference](hydrogen-contracts-for-difference).

<!-- TODO: gaps G34: the steel CCfD payment uses this year's strike price for all contracted capacity, while cement and chemicals use the average strike the contracts signed at (2030 steel contracts were paid 2.7 times the signing strike on average in a November run on 360b19d6). Not fixed on 9858f25e — prose changes if the steel payment is changed to follow the signing strike -->
<!-- SCREENSHOT NEEDED: View "Policy Control Center" in EPS.mdl 5.0.0, showing the steel and cement CCfD levers and the chemicals abatement payment levers. Suggested filename: clean-materials-contracts-for-difference-Levers.png -->

---
*This page was last updated in version 5.0.0.*
