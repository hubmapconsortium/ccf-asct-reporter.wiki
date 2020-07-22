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
      - The modal inputs the link to the google sheet, and header numbers that need to be used from the sheet.
   - **Files:**
	   - Navbar component
	   - Navbar HTML
	   - App Component
	   - App HTML
	   - SheetConfig Service
2. Extract the data from the sheet
	- **Steps:**
		- Use the function getDataFromURL() to get the data form the sheet.
	- **Files:**
		- SheetConfig Service
4. In the Vega specification, make an additional data field to accept the DD data.
	- **Steps:**
		- Add another field in the "data" field of the Vega spec in makeVegaSpec() to accept the DD data.
		- Add a transformation such that this data field contains only the intersection between the "nodes" data and the "dd" data. This will be used to highlight the paths.
	- **Files:**
		- Tree Component
5. Update the "paths" in the Vega specification.
	- **Steps:**
		- Use the data in "dd" to highlight the paths to GREEN.
	- **Files:**
		- Tree Component
6. Use the Vega View API to insert the new data. 
	- **Steps:**
		- Make a function similar to the makeBimodalGraph() function in the Tree Component.
		- This function should set the "dd" data in the vega spec to the data that you parsed from steps 2 and 3.
	- **Files:**
		- Tree Component
7. Add additional fields to the report to display the DD data.
	- **Steps:**
		- In the report service, get the DD data. Find the intersection between the DD data and the nodes data. 
		- Add another field to the report - _Common CT and B_ and show its number.
		- Add this to the downloadable report by making changes to `downloadData()`.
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
