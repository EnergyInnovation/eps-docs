---
title: The Included Input Data Set
---

The Energy Policy Simulator (EPS) is distributed with a set of input data representing the modeled country or region.  For instance, the U.S. EPS contains a dataset representing the United States.  The same core model code (in the `EPS.mdl` and `EPS.vpmx` files) is compatible with multiple different regions - the way the EPS is adapted to different geographies is by updating the input data (and the file `WebAppData.xlsx`) to reflect the new region.

There are differences in input data needs (e.g. which variables exist, or how they are subscripted) between different versions of the core model code (such as EPS 4.0.4 and EPS 3.0.0), but two geographic regions using the same core EPS version contain the same set of input data variables.

This page describes the format and organization of the input data.  It also provides guidance that will be useful for a user seeking to swap a single input data value (for example, to provide an updated U.S. value) or to swap most or all of the input data (for example, to cause the model to represent a different country).

## Input Data is Separate from the Model File

The EPS has been designed to read all of its input data from comma-separated values (`.csv`) text files every time the model is run.  Separating the input data from the model itself allows the input data to be viewed and edited using a spreadsheet program.  This has two key advantages:

* Input data can be edited without the need to own a paid version of Vensim, the program used to develop the Energy Policy Simulator.  Vensim Model Reader, which cannot edit the model file, is satisfactory for users who want to examine the model, run the model, and even edit its input data.

* Input data sets may be developed that represent different countries.  They can all be compatible with the same, country-neutral version of the model executable (`.mdl` or `.vpmx` files).  This means that bug fixes and new features can be implemented in a single place, and they will be available to all country-specific versions of the model that are subsequently built or that are updated to the latest core model platform.

## Input Data Organization

### Folders

Inside the downloadable model distribution, there is an "InputData" folder.  The contents of the InputData folder will be similar to that shown in the following screenshot:

![InputData folder contents](/img/input-data-RootFolder.png)

Most input data are organized into folders, each of which corresponds to one or more sheets of the Vensim model.  For example, the "add-outputs" folder contains input data for variables that are used on the "Additional Outputs" sheet in Vensim, and the "bldgs" folder contains input data for variables that are used on any of the "Buildings - Main," "Buildings - BAU," or "Buildings - Cash Flow" sheets in Vensim.  (The location of a variable in Vensim refers not to the location of any references to that variable, called "shadow variables" in Vensim, but to the primary (non-shadow) instance of the variable.  All input data variables in the EPS only have one such non-shadow instance.)

Inside each folder that corresponds to one or more sheets in Vensim are folders for particular variables, or in some cases, a handful of variables that rely on the same data sources as each other.  These folders are named via acronyms for the variables' full names or, in the case of multi-variable folders, acronyms for a term that encompasses the variables contained in that folder.  For example, here is a screenshot of the contents of the "bldgs" folder:

![bldgs folder contents](/img/input-data-BldgsFolder.png)

The use of acronyms is necessary because of limitations in the Windows OS on file path lengths.

If a user is looking at a variable with the EPS open in Vensim, it is possible to quickly locate this variable in the InputData folder because every input data variable in Vensim has a name that begins with the acronym used to name its folder inside the InputData folder.  So, if a user is looking at a variable in Vensim, they can simply navigate to the folder that corresponds to the sheet they are viewing (for example, "bldgs" for the "Buildings - Main" sheet), and then open the folder whose name is the acronym that prefixes the variable they are examining in Vensim (for example, the "CL" folder for the "CL Component Lifetime" variable).

There also exist several files at the root of the InputData folder:

* `acronym-key.xlsx` contains a listing of all of the acronyms used to name the folders for each data variable.  In cases when a data folder contains more than one variable, the acronym key also lists all of the variables contained within that folder.  The key may be helpful in locating a particular variable of interest within the InputData folder.  As noted above, it is not necessary to use the acronym key if one is already viewing a variable in Vensim.  The key provides an alternative way to locate variables and might be particularly useful for users who want to find a variable without opening the model in Vensim.  `acronym-key.xlsx` includes suggested guidance on which variables are of high or low priority to update if creating a version of the EPS for a new country or region.

* `cpi.xlsx` refers to "consumer price index."  This file provides source information and data used to convert the currency year of the dollars used in various input files to 2012 dollars.  It is located in the root of the InputData folder because many input data variables required conversion of their currency years, and it is more efficient to include CPI source information and data in one place, rather than to include copies of it inside the folder for each variable that required currency year conversion.

* `CSV Export Tool.xlsm` is an Excel spreadsheet containing Visual Basic scripts.  It allows you to efficiently generate or re-generate the Vensim-readable `.csv` files from the Excel data files for any or all of the input variables.

* `version.txt` contains the core version number of the EPS release.  This information is also displayed inside the model itself (`EPS.mdl` and `EPS.vpmx` on the "Structural Overview" sheet.)

Some industry inputs are grouped in a subfolder of `indst` whose name begins with an underscore, such as `indst/_steel`, `indst/_cement` and `indst/_chemicals`.  Each of these holds all of the inputs for one industry module (see the [Industry - Steel](industry-steel), [Industry - Cement](industry-cement) and [Industry - Chemicals](industry-chemicals) pages), with one acronym folder per variable.  They follow the same rules as other input folders: each variable has its own subfolder with an Excel workbook (whose About tab lists the sources) and the exported `.csv` file the model reads.  A region must supply every file in a module's folder for the module to run.  The cement carbonation inputs are in `indst/_cement/CCUP` and `indst/_cement/HCCbV`, and the control setting that decides whether carbonation uptake counts in totals is in `ctrl-settings/BICCUiT`.  The cement module also reads inputs by cement type and by substitute material: `_cement/CTI` (clinker content of Portland and blended cement and the BAU blended share), `_cement/CBSS` (slag and fly ash content of cement, and the additional supply cement could draw on), `_cement/CRMSC` (net cost of replacing limestone in raw meal) and `_cement/CSMI` (cost, heat and share by substitute material, and the clinker cost avoided).  The chemicals credit settings that say how far bio feedstock lowers the CO2 a region's inventory reports are in `indst/_chemicals/BFI` (`BFDCCS`, `BFSCCS`, `BFICApU`), and the share of chemicals carbon contracts for difference that are two-sided (plants pay back the excess when the carbon price passes the strike price) is in `indst/_chemicals/CCTSS`.  Steel converter scrap inputs are in `indst/_steel/SCS`, and the start-year scrap share comes from the scrap charge in `indst/_steel/SIFIbP`.

Industrial combined heat and power inputs are in `indst/ICHP` (start-year CHP fuel use, generation and useful heat, eligible processes, grid sales, technical potential, standby charges, and new CHP cost and performance), with the district heat CHP plant types in `dist-heat/BESSDHC` (see [Industrial Combined Heat and Power](industry-chp)).  `indst/SoSBGS` holds the share of surplus by-product gas that each industry sells, and `indst/REM` holds the remanufacturing inputs (technical potential, price discount and imported share by industry, the displacement ratio, remanufacturers' material inputs per dollar of sales, and the share of steel recovered from scrapped products; see [Remanufacturing](remanufacturing)).

The `ccs` folder holds the carbon capture inputs: the share already captured and the retrofit cost curve and deployment pace by industry, capture capital cost, operating and maintenance cost and energy use per ton, transportation and storage costs and subsidies, per-ton subsidies and their duration, and capture potentials.  `ccs/BCSIC` holds the BAU CO2 storage injection capacity by year, and `ccs/CSCbU` holds how the storage cost rises with utilization (the cost multiplier, the backstop cost and the price adjustment time).

The `ctrl-settings` folder holds the control settings, including the vintage selections that decide which vintages of electricity and industry equipment the model tracks (`MV` and `MRV`, which reduce run time), and 'FYIbFP' (first year impacted by future policies), the first year in which future policy affects investment decisions.  The vintage and future-year subscript lists are in `ctrl-settings` and `plcy-schd` (`V`, `FY`).  'BELMO' (Boolean Enable Labor Market Offset) switches the labor market offset in the input-output model; the inputs the offset reads are in `io-model` (`BUR`, the BAU unemployment rate; `LMPR`, the pay, employer and workforce responses; `LMAT`, the adjustment time).  Material efficiency scope and design-work inputs are in `io-model` (`MESWbIC`, `MEICSoGS`, `MEISSbIC`).  The electricity pollutant emissions intensity improvement rates in `fuels/PEIIR` have one file per pollutant, each a yearly series by power plant type; the rates for transportation, buildings and industry are one value for all years.

Several inputs for trade and border measures need regional attention.  'EMSbIC' (export market share), 'FCIoI' and 'DCIoO' (foreign and domestic emissions intensities), and 'BDCSoCaESoPbIC' (domestic content and export shares) are built from OECD data, and their workbooks have a region selector or a documented way to change the region.  'FoDCCMbTP', 'FBCR', 'SoESFBC', 'FASbIC', 'BFASbIC', and 'FABaSoSYI' are scenario or program settings, not data series: a region must enter values that match its own trade partners and free allocation rules.  A value of zero in 'EMSbIC', 'FCIoI', 'FoDCCMbTP', 'FBCR', or 'SoESFBC' means no data or no effect, and the model handles it safely.

Process emissions inputs ('BPE' and 'PERAC', in `indst`) have a country selector in their workbooks, and the U.S.-specific tabs must be replaced with local inventory data for another region.  The carbon tax coverage inputs ('BPTbCP' and 'PTbCP', in `fuels`) are Boolean tables that say which pollutants the carbon price covers in each sector and subsector.  Each folder has six files, one each for buildings (by building type), district heat, electricity (by power plant type), hydrogen, industry (by industry category) and transportation (by vehicle type).

### Excel and .csv Files

Most acronym folders correspond to a single variable.  These folders will usually contain one Microsoft Excel file and one or more `.csv` format files.  For example, here is a screenshot of the contents of the "CL" folder (inside the "bldgs" folder):

![CL folder contents](/img/input-data-CLFolder.png)

The Excel file serves several functions: it provides source information for this variable, shows any calculations that were performed to obtain the values required by the model based on the information in the sources, and formats the data correctly for input to the model.  One or more of the tabs in each Excel file is designed to be exported in `.csv` format to generate the accompanying `.csv` file(s) in that variable's folder.  When seeking to change the input data for the model, one should always change the Excel file and re-export the relevant tab(s) to `.csv` format.  One should never edit the `.csv` file directly, as it is too easy to make a mistake or misunderstand what is involved in a given variable without looking at the actual data source(s) and calculations(s) used to create the `.csv` file in the first place.

The first tab of the Excel file for each variable is generally named "About" and provides bibliographic information about the source(s) used to populate that variable.  Sometimes, there are also notes on the "About" tab that explain assumptions, categorization choices, or calculation procedures used on other tabs of the spreadsheet.  The actual data and calculations appear on gray-colored tabs that follow the "About" tab.  Tabs with final data that have been formatted to be exported in `.csv` format are colored dark blue (with white lettering) and have the same name as the `.csv` file they are designed to generate, minus the file extension.  (This is the filename that the Vensim model expects when looking for input data at runtime.)  For example, here is a screenshot showing the first tab of the `Component Lifetime.xlsx` spreadsheet, which includes bibliographic info, a clarificatory note, and the other tabs below:

![CL spreadsheet About tab](/img/input-data-CLSpreadsheet.png)

Frequently, a folder will include one Excel file and multiple `.csv` files.  Each `.csv` file normally corresponds to a subscript or combination of subscripts.  Multiple `.csv` files are needed whenever all of the necessary input data cannot be accommodated in a single, two-dimensional table.  This most frequently happens for time-series data, where time occupies one axis of each table, values of one subscript occupy the second axis, and values of a second subscript define the different `.csv` files.  For example, the `BASoBC` (BAU Amount Spent on Building Components) folder contains `.csv` files where one axis is time, one axis is the type of component (heating, cooling and ventilation, etc.), and files are defined by building type (commercial, rural residential, and urban residential).  Tables defined by values of a subscript begin with the variable's acronym followed by a hyphen and then that table's subscript value.  Here is a screenshot of the contents of the BASoBC folder:

![BASoBC folder contents](/img/input-data-BASoBCFolder.png)

Sometimes an acronym folder will contain more than one variable from the EPS model.  This typically is done when more than one variable in the EPS relies on the same data source (usually a data table), while differing in the necessary calculations and use of other data sources.  Creating copies of a data table that is used by multiple EPS variables would make the model harder to update, because if the source data for that table were to change, it would need to be updated in several different Excel spreadsheets in the InputData folder.  A better solution is to allow multiple variables to be contained within a single Excel file and draw from the same data table, but to produce different `.csv` files for use in the model.  In this case, the acronym for the folder is a term that encompasses the different variables the folder contains, rather than the first initials of a particular variable.  As an example, here is a screenshot of the contents of the `PEI` (Pollutant Emissions Intensities) folder, inside the `fuels` folder:

![PEI folder contents](/img/input-data-PEIFolder.png)

In this case, .csv files begin with the acronym for the enclosing folder (`PEI`), followed by the acronym for the particular variable for which they supply data (`BFPEI`, `EFPEI`, `IFPEI`, or `TFPEI`).  For variables with different `.csv` files for different subscripts, this is followed by the values of the subscript that define each table (`rail`, `ships`, etc.).  Hyphens are used as separators.

A few variables use calculated outputs or intermediate calculation steps from other variables as their inputs, but are not produced by the same Excel file, usually to limit the amount of complexity in any single Excel file.  These instances are noted in the `acronym-key.xlsx` file, in the "Relies on variable" column.  For example, in the Transportation sector, `SYVSbV` (Start Year Vehicle Share by Vintage) relies on `VWLbV`, `VWSbV` and `VWSPbV` (the Weibull survival parameters), and `VWSbV` relies on `AVL` (Average Vehicle Lifetime).

Some `.csv` files define a list of subscript elements instead of holding data.  For example, `PEaWHRP-WM.csv` and `PEaWHRP-PM.csv` in the `indst/PEaWHRP` folder define the waste heat and process efficiency measure slots, and the data files `PEaWHRP-WMD.csv` and `PEaWHRP-PMD.csv` hold one row per industry and slot.

## Working Units and Output Units

The units used by the EPS when outputting results can be customized using the conversion factors in the variables inside the `web-app` folder.  For example, financial results could be output in 2024 U.S. dollars, 2022 Chinese yuan, or any other currency.  The same is true for other types of outputs, such as units of energy or mass of pollutants.

Internally, the EPS standardizes on specific "working units" that are used throughout its calculations.  Input data from various reports or databases needs to be adjusted to use the working units on the blue tabs that are exported to `.csv` format.

For more information on working units and output units, see the [Notes on Unit Conversion](unit-conversion) section of the documentation.

## Input Data Contents

Due to the wide range of sectors covered by the EPS, a great diversity of different data sources are required.  However, some generalizations can be made:

* All source data are carefully cited.  Citations appear on the "About" tab of each input variable's Excel file.  Author, year, title, URL, and a specific page/table/paragraph reference are provided whenever they are available.  The aim is to make it easy to understand where the data were obtained, so users can decide if the data are suitable for their particular purposes, and they can more easily replace the data if desired.

* The model only utilizes publicly available data.

* The vast majority of the data are from sources that do not cost money to access, such as government statistical publications, open-access academic journals, and reports published by NGOs or other organizations.  A few variables rely on data from published articles in paid-access academic journals.  In these cases, the journal publisher charges a small fee to access the article.  (This fee can sometimes be avoided by using a public or university library that has a subscription to the relevant journal.)

* For time-series input data, values for each year of the model run are used.  Sometimes interpolation or extrapolation is necessary, if the source does not provide annual values for all of these years.  For time-invariant input data, we use whichever source is most reliable or best suited to the model's needs, often preferring studies that were conducted more recently.

## Input Data Sources

Due to the large number of data sources (often several for a single variable), there is no centralized list of all data sources used in the model.  All data sources are carefully documented in the Excel files for their associated variables, as described above.  However, for the U.S. version, some of the major sources include:

* The U.S. Energy Information Administration, particularly for BAU fuel use, fuel prices and fuel taxes in many sectors (Annual Energy Outlook 2026, with the Short Term Energy Outlook for the first years)
* The U.S. Environmental Protection Agency, especially pertaining to industrial process emissions (including the 2025 Global Non-CO2 Projections) and vehicle fuel economy history
* The U.S. Bureau of Transportation Statistics and the Federal Transit Administration's National Transit Database, for data pertaining to travel demand and vehicle properties
* The OECD, for input-output tables and related macroeconomic variables
* The U.S. Bureau of Economic Analysis and Bureau of Labor Statistics, for industry output, value added, employment, compensation and projections used in the input-output model
* The U.S. Geological Survey, for materials production data used by the steel, cement and chemicals modules
* The Global Energy Monitor, for plant-level data used to build site-specific retirement schedules for iron and steel
* The National Energy Technology Laboratory, for carbon capture and hydrogen plant capital cost and energy use
* The National Renewable Energy Laboratory, for hourly electricity load shapes (End-Use Load Profiles for buildings, the Electrification Futures Study for vehicles) and for hourly wind, solar and load data used to define the electricity timeslices and capacity factors
* Oak Ridge National Laboratory and Lawrence Berkeley National Laboratory, for hourly industrial load shapes
* The California Independent System Operator and the Brattle Group, for demand response capacity, potential and performance
* Kermeli et al. (2022) and related technical studies, for the potential, cost and lifetime of industrial waste heat recovery and process efficiency measures
* Aswath Damodaran (NYU Stern), for industry cost of capital and cost of debt, and the Congressional Budget Office, for credit program subsidy costs
<!-- TODO: add publisher, year and URL where the page should cite them. V13 keyword-checked each source above against the workbook About tabs (each appears in at least one, e.g. Global Energy Monitor in indst/BIISRP, Kermeli in indst/PEaWHRP, Damodaran in indst/BCoISC, CBO in indst/CGSCR, CAISO and Brattle in elec/DRC, ORNL and LBNL in elec/SHELF, NTD in trans/AVLo, NETL in ccs/CC); the descriptions of what each source supplies were not checked row by row. -->

### Data Vintage, Calibration, and Start Year

The `version.txt` file in the InputData folder holds the core version number that the data set matches (5.0.0 for this release).  The first simulated year is read from `plcy-schd/IT` (2025 in the U.S. data).  Inputs whose names begin with "Start Year" describe the starting conditions of the run.  For example, 'SYObIC Start Year Output by ISIC Code' gives the output of every industry (ISIC code) at the start of the run, and both the BAU and policy cases begin from it.

In the U.S. EPS, the BAU projections of fuel use, fuel prices and fuel taxes are drawn from the Energy Information Administration's Annual Energy Outlook 2026, Alternative Electricity and Transportation case, with the October Short Term Energy Outlook used for the first years (2025 to 2027).  Industry fuel use is calibrated to the same outlook, including the iron and steel module, with the Miscellaneous Finished Goods group split by 2018 Manufacturing Energy Consumption Survey fuel shares.  Planned power plant retirements come from the EIA Electric Power Monthly (Table 6.6, November 2026 release) combined with EPA's NEEDS database (EIA only for nuclear), the start-year grid battery stock from the end-2024 EIA-860 operable inventory, and start-year distributed solar is matched to the EIA Short Term Energy Outlook's end-2024 values.  The business-as-usual unemployment rate comes from AEO 2026 (Table 20).  Industrial CHP start-year data come from EIA-923 (2024) and MECS (2022).  Other regions have their own data vintages, which are stated on the About tabs of their workbooks.

---
*This page was last updated in version 5.0.0.*
