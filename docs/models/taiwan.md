---
title: "Taiwan Energy Policy Simulator"
---

The Taiwan Energy Policy Simulator (EPS) is a free and open-source computer model created by [Energy Innovation LLC (EI)](https://energyinnovation.org/) and the [National Taipei University of Technology (NTUT)](https://www-en.ntut.edu.tw/). It is adapted from software originally created by EI. Model documentation in Chinese is available at [this link](https://energyinnovation-my.sharepoint.com/:f:/g/personal/minshu_energyinnovation_org/IgAUzBmP22AdS5hv11fTDtwDAaMa5BLUIRPJXPTnoyjmkyc?e=lrV8hA).

<p><a href="https://energypolicy.solutions/simulator/taiwan/en" class="btn">Run the simulator in your browser</a></p>

## Acknowledgement of Contributors and Reviewers
We would like to acknowledge the following people who helped adapt the Energy Policy Simulator for Taiwan. Individuals are listed alphabetically by last name.

* Syarif Daniel Budiman, National Taipei University of Technology
* Minshu Deng, Energy Innovation LLC
* Todd Finncannon, Energy Innovation LLC
* Xiaoxue Hou, Energy Innovation LLC
* Hsin-Wei Hsu, National Taipei University of Technology
* Ming-Hsuan Lee, National Taipei University of Technology
* Chao-Hui Liao, National Taipei University of Technology
* XiaoJin Nah, National Taipei University of Technology
* Robbie Orvis, Energy Innovation LLC
* Chu-Chuan Yang, National Taipei University of Technology 

# Version History

### **3.4.9 - December 18, 2026**

* Data updates
  * Extends historical data coverage using Taiwan's 2026 National Greenhouse Gas Inventory Report, covering emissions through 2024, and Energy Balance Sheets and electricity statistics through 2025.
  * Updates Taiwan-specific fuel price data and calculations.
  * Updates and recalibrates electricity sector inputs, including:
    * Recalibrating equipment load factors used to estimate peak electricity demand, addressing the overestimation of historical peak demand.
    * Updating start-year electricity generation capacities, capacity factors, planned capacity additions, and retirement schedules using statistics and planning documents from Taiwan's Energy Administration.
    * Recalibrating power plant heat rates, particularly for coal-fired and natural gas-fired power plants, against historical fuel consumption and electricity generation statistics.
    * Revising the classification and representation of natural gas peaking and non-peaking power plants, including installed capacities, dispatch priorities, guaranteed dispatch percentages, and assumptions governing new capacity additions.
    * Updating baseline renewable portfolio standard assumptions and recalibrating electricity generation dispatch against Taiwan's historical generation mix and electricity development plans.
    * Revising power plant retirement assumptions to reflect scheduled and policy-driven retirements rather than automatic cost-driven retirements.
    * Revising electricity transmission and distribution loss inputs to incorporate power plant own-use electricity consumption and net pumped-storage losses not previously represented in these inputs.
  * Updates pollutant emissions intensities and historical process emissions, including revised mappings of fuel types, industrial subsectors, and emissions categories between Taiwan's official statistics and the EPS.
  * Updates baseline industrial and building energy consumption using Taiwan's Energy Balance Sheets, including revised classifications of industrial energy and non-energy fuel use and updated energy demand projections derived from external energy models.
  * Updates and recalibrates transportation sector inputs using statistics and vehicle-use surveys from Taiwan's Ministry of Transportation and Communications, vehicle fuel economy data, and Energy Balance Sheets. These updates include:
    * Recalibrating transportation service demand, annual vehicle distances traveled, passenger occupancy, and freight loading.
    * Revising vehicle fleet composition and technology classifications, including conventional hybrid vehicles, plug-in hybrid vehicles, diesel-electric locomotives, and the classification of kerosene-fueled aircraft.
    * Updating transportation fuel shares based on historical energy consumption by transportation mode and fuel type.
    * Recalibrating start-year fleet-average fuel economy, new-vehicle fuel economy, and historical vehicle efficiency assumptions.
    * Revising non-road vehicle allocation, aircraft lifetimes, and fleet replacement assumptions for railway, maritime, and aviation fleets.
  * Refines historical calibration at both aggregate and disaggregated levels by reconciling sectoral energy consumption, fuel use, greenhouse gas emissions, peak electricity demand, electricity generation, and installed generation capacity against corresponding Taiwanese statistics.
  * Updates the NDC 3.0 and NDC 3.0 + 2050 reference scenarios, including revised policy implementation schedules, coal retirement assumptions, and synchronization with the updated business-as-usual trajectory through 2026.
  * Updates electricity capacity construction schedules in the reference scenarios based on Taiwan's annual electricity supply and demand report published in June 2026. Represents renewable electricity deployment primarily through planned capacity additions through 2035, followed by additional scenario-specific renewable portfolio standard requirements from 2036.

### **3.4.9 - January 30, 2026**

* Initial release

## Software License

The Energy Policy Simulator (EPS) is released under the GNU General Public License version 3 (GPLv3) or any later version and is free and open-source software. Refer to the [Software License](../software-license) page for full details.

## Image Credits
Social life of the Formosan macaques. Multiple families gather together to socialize, with baby monkeys nursing from their mothers – a heartwarming and happy scene.<br/>
He, Ming-Kun<br/>
[https://media.taiwan.net.tw/zh-tw/portal/media/collection/23056_ph_20091129](https://media.taiwan.net.tw/zh-tw/portal/media/collection/23056_ph_20091129)<br/>
License: Exclusive Perpetual License<br/>
Changes: Image has been cropped, flipped horizontally, and a fade has been applied to the left side.<br/>