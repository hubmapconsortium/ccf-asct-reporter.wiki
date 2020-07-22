## Introduction

The CCF ASCT+B Reporter is a visualization tool for displaying anatomical structures, cell types, and biomarker (ASCT+B) tables for different human organs. We use the manually (M) generated ASCT+B tables as gold standard and compare it to data-driven (DD) approaches for generating info on what Biomarkers (B) are most indicative for what Cell Types (CT) in which Anatomical Structures (AS). Experts then need to approve those red AS, CT, B.

DD = Data Driven ASCT+B table (as opposed to manually compiled). And example of a DD can be found [here](https://docs.google.com/spreadsheets/d/1ZWEpKDvoTvKSAd_4iFirsp5RaxHKainrI_GaM2TFlJw/edit#gid=0).

Flattened expert generated tables are [here](https://docs.google.com/spreadsheets/d/1j_SLhFipRWUcRZrCDfNH15OWoiLf7cJks7NVppe3htI/edit#gid=1199090884).

**Goal:** DD table is a proper subset of M table. Make changes to the existing visualization by reading additional data to highlight paths and nodes that are present in both the tables, DD and M.

Below are the programmer tasks and pre-requisites.

## Prerequisites:

- Must be familiar with Angular, Javascript/Typescript.
- Vega is being used for the visualizations, so knowledge of the library is important.

## Before you start:

- Follow the installation guides on the GitHub README to get the reporter on your system.

## Tasks

1. Give user the ability to input the link for the DD sheet.
   - **Steps:**
      - Create an additional icon on the navigation toolbar at the top.
      - On clicking the button, a modal should open up. (Angular Modal)
      - The inputs that need to be taken by user:
	      - The link to the google sheet.
	      - The headers that need to be considered. These fields will be used by [`makeAS()`](https://github.com/hubmapconsortium/ccf-asct-reporter/blob/bba1086715361ddc7ac56176f74f36ff948c0658/src/app/services/sheet.service.ts#L292), [`makeCellTypes()`](https://github.com/hubmapconsortium/ccf-asct-reporter/blob/master/src/app/services/sheet.service.ts#L327) and [`makeBioMarkers()`](https://github.com/hubmapconsortium/ccf-asct-reporter/blob/master/src/app/services/sheet.service.ts#L353) to compute the data. The fields to input are,

			      cell_col (number): The column number in which the cell types are present.
			      marker_col (number): The column number in which the biomarkers are present.
			      report_cols (array): The column numbers of AS, CT and B.
			      uberon_col (number): Set it to 0.
   - **Files:**
	   - Navbar component
	   - Navbar HTML
	   - App Component
	   - App HTML
	   - SheetConfig Service
2. Create a new function in the Tree Service to accept the data from the above step. 
	- **Steps:**
	   - In Tree Service, create a function called `makeDD()` that takes in the data from the step above.
	   - Call [`getDataFromURL()`](https://github.com/hubmapconsortium/ccf-asct-reporter/blob/bba1086715361ddc7ac56176f74f36ff948c0658/src/app/services/sheet.service.ts#L74) to get the data.
	   - Use the functions `makeAS()`, `makeCellTypes()` and `makeBioMarkers()` (linked above) to build the AS, CT and B from the sheet data. (Use any data structure for this. Simplest will be an array of strings. This array will be used to find an intersection between this data (dd) and the nodes of the tree).
	   - Return this Array.
	- **Files:**
	   - Tree Component
	   - SheetConfig Service
5. In the Vega specification, make an additional data field to accept the DD data.
	- **Steps:**
		- Add another field in the "data" field of the Vega spec in makeVegaSpec() to accept the DD data.
		- Add a transformation such that this data field contains only the intersection between the "nodes" data and the "dd" data. This will be used to highlight the paths.
	- **Files:**
		- Tree Component
6. Update the "paths" in the Vega specification.
	- **Steps:**
		- Use the data in "dd" to highlight the paths to GREEN.
	- **Files:**
		- Tree Component
7. Use the Vega View API to insert the new data. 
	- **Steps:**
		- Make a function similar to the [`makeBimodalGraph()`](https://github.com/hubmapconsortium/ccf-asct-reporter/blob/bba1086715361ddc7ac56176f74f36ff948c0658/src/app/tree/tree.component.ts#L576) function in the Tree Component.
		- This function should set the "dd" data in the vega spec to the data that was created from steps 2.
	- **Files:**
		- Tree Component
8. Add additional fields to the report to display the DD data.
	- **Steps:**
		- In the report service, get the DD data. Find the intersection between the DD data and the nodes data. 
		- Add another field to the report - _Common CT and B_ and show its number.
		- Add this to the downloadable report by making changes to [`downloadData()`](https://github.com/hubmapconsortium/ccf-asct-reporter/blob/bba1086715361ddc7ac56176f74f36ff948c0658/src/app/report/report.component.ts#L49).
	- **Files:**
		- Report Component
		- Report HTML
		- Report Service

## Links
1. Repository: https://github.com/hubmapconsortium/ccf-asct-reporter
2. Working Demo: https://hubmapconsortium.github.io/ccf-asct-reporter/
3. Vega docs for Data: https://vega.github.io/vega/docs/data/
4. Vega Docs for path: https://vega.github.io/vega/docs/marks/path/
5. Vega View API Docs: https://vega.github.io/vega/docs/api/view/
