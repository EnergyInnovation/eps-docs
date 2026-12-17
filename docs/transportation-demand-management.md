---
title: Transportation Demand Management
---
Transportation Demand Management (TDM) refers to a broad set of policies that reduce vehicle use by either increasing the cost of driving or by making other lower-emitting forms of transportation—like walking, biking, buses, and light rail—more attractive.  TDM can be a cost-effective way to address GHG emissions and local pollution, and is particularly important in urban areas where congestion and pollution are especially prevalent.

TDM can include policies to reduce the use of inefficient forms of transit, such as congestion pricing or driving restrictions aimed at private cars.  The effectiveness of these policies depends in part on how easily they can be circumvented.  TDM also includes policies to make more efficient forms of transit more attractive, such as developing efficient public transit, building bike lanes, and promoting walking through better urban design.  Policy and investment in transportation demand management should be targeted at the most densely populated regions of the country, where the benefits from reduced congestion and local air pollution will be the largest.

The TDM policy can also be applied to freight transport to represent improved freight logistics that decrease the number of trips by freight trucks. 

*For a more detailed discussion, see [the applicable chapter](https://docs.energypolicy.solutions/dcs/policies/urban-mobility-policies/) of Designing Climate Solutions, our book on smart energy and climate policy design.*

## How the EPS Models It

The TDM lever, 'Percent of Travel Demand Shifted to Other Modes or Eliminated', sets the share of cargo distance (passenger-miles or ton-miles) that is removed from a vehicle type, separately by cargo type. The share phases in on the policy's implementation schedule. An input ('RTMF Recipient Transportation Mode Fractions') says where the removed travel goes: for example, from passenger LDVs to buses and rail, or out of the model as walking, biking and eliminated trips. See the [TDM section](transportation-sector-main#tdm) of the transportation page.

A change in travel is met partly by a change in the number of vehicles and partly by a change in how much each vehicle is used. For mode shifting, the input 'EoFSwMS Elasticity of Fleet Size wrt Mode Shifting' sets the split. (Macroeconomic changes use 'EoFSwTD', or the household vehicle-ownership curve for vehicle types whose fleet follows household ownership, such as passenger cars in the U.S. data.) People who shift some trips to transit mostly keep their cars, so in the U.S. input data the mode-shifting elasticity for passenger cars is low (0.3). Vehicles are not sold back. If travel falls, the fleet shrinks only as vehicles retire by age, and fewer new vehicles are bought. For vehicle types flagged as absorbing extra travel as fuller vehicles (buses, passenger rail and passenger aircraft in the U.S. data), the part of the change not met by the fleet fills seats on trips that already run instead of adding miles per vehicle. Once vehicles are full, further riders are met by more vehicles. See [Splitting Travel Changes between Fleet Size, Use per Vehicle and Loading](transportation-sector-main#vehicle-loading).

The [Vehicle Loading](vehicle-loading) policy is separate from TDM. TDM changes how much cargo distance is demanded of each mode. Vehicle loading changes how many passengers or tons each vehicle carries for the same cargo distance. The vehicle loading lever follows the TDM lever's implementation schedule.

<!-- TODO: elasticity values (EoFSwTD, EoFSwMS) are judgments within ranges set from the literature listed on the About tab of trans/EoFSwTD; the workbook itself marks most as judgments. Cite only after staff review of that evidence. -->

---
*This page was last updated in version 5.0.0.*
