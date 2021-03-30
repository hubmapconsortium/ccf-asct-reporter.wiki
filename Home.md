
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://github.com/hubmapconsortium/ccf-asct-reporter)
[![license](https://img.shields.io/github/license/hrishikeshpaul/portfolio-template?style=flat&logo=appveyor)](https://github.com/hubmapconsortium/ccf-asct-reporter/blob/master/LICENSE) 


<br>


## Introduction
---

Anatomical Structures, Cell Types, plus Biomarkers (ASCT+B) Master tables aim to capture the nested part_of structure of anatomical human body organ systems from gross anatomical structure scale to subcellular biomarker scale.  Functional tissue units (FTUs) for an organ system should be identified as well as the typology of cells and biomarkers used to uniquely identify cell types within that organ system and FTUs (e.g., gene, protein, proteoforms,  lipid or metabolic markers). Ontology terms and unique identifiers are matched to AS, CT, and B wherever possible for semantic search capability within MC-IU products: Registration User Interface (RUI), Exploration User Interface (EUI), ASCT+B Reporter. The tables are authored and reviewed by an international team of anatomists, pathologists, physicians, and other experts.


The [CCF ASCT+B Reporter](https://hubmapconsortium.github.io/ccf-asct-reporter/) is a visualization tool for displaying anatomical structures, cell types, and biomarker (ASCT+B) authored by domain experts for different human organs. The tables are used to develop a common coordinate framework (CCF) of the healthy human body, see also Hubmap Consortium website. The Reporter includes a partonomy tree that presents relationships between various anatomical structures and substructures, that is combined with their respective cell types and biomarkers via a bimodal network. The reporter also presents an indented list tree for a more traditional look. Along with visualizing, the reporter has a report generator that enlists various meta data for the visualized ASCT table, which is downloadable. There is also an in-house debug logger that lists any issues related to the data provided in the table. The Reporter is also accompanied by a backend server, ASCT+B Data Miner, to retrieve the data from Google Sheets and convert it to a machine readble format.

<br>

#### Snapshots

<br>

|  |  |
|-------|-------|
| <img src="assets/docs/intro/one.png" class="intro-img p-2" /> | <img src="assets/docs/intro/two.png" class="intro-img p-2" /> |
| <img src="assets/docs/intro/three.png" class="intro-img p-2" /> |  |


<br>

##### Production and Development

This is the production or the main version of the Reporter. It can be found [here](https://hubmapconsortium.github.io/ccf-asct-reporter/). This will contain the latest official releases and will be updated twice a month with minor patch updates.

The staging version of the Reporter can be found [here](https://ccf-asct-reporter.netlify.app/) which is built off the develop branch. This application is mainly for staging, where power users and developers can see the results on a production environment.

<br>


##### Contributing

If you'd like to contribute, follow the steps below,
```shell
$ git clone https://github.com/hubmapconsortium/ccf-asct-reporter
$ cd ccf-asct-reporter
$ git checkout -b <new_branch_name>
```

Commit the changes to the new feature branch and make a pull request!

<br>

##### License
[MIT](https://choosealicense.com/licenses/mit/)


## About
---

The ASCT+B Reporter includes a partonomy tree to display the relationships between various anatomical stuctures and their substructures - which is clumped with a bimodal network that depicts the relationships between these anatomical structures, their cell types and associated biomarkers. The interactive visualization empowers you to click on a particulat node, and single out their relationships to closely view how each entity is related. The nodes in the visualization can also be sorted/sized based on their connections to further gain insights on their relationships. Along with the visualization, the Reporter is packed with many useful features like calculating statistics, comparing, searching and even temporarily uploading your own data into the visualization.

<br>

#### Technologies

- [Angular 11](https://angular.io/) - Main frontend component library
- [NGXS](https://www.ngxs.io/) - State management system
- [Angular Material](https://material.angular.io/) - UI component library
- [Bootstrap](https://getbootstrap.com/) - Open source styling toolkit
- [NodeJs](https://nodejs.org/) - Backend scripting tool
- [Jexcel](https://bossanova.uk/jspreadsheet/v4/) - Table viewing library
- Google Analytics

<br>

#### Architecture

The ASCT+B Reporter is built using Angular 11 accompanied by a powerful state management system called NGXS that helps to maintain a predictable state container that makes it easier to understand how the data flow works in the application. It makes the application modular, and helps in debugging and testing. Below shows all the components of the ASCT+B Reporter and how they're interlinked to create a powerful visualization tool.

<div> 
  <img src="assets/docs/about/arch.png" class="intro-img p-2 w-75">
</div>

<br>

#### Details

Below are a list of ASCT+B tables supported by the Reporter

- [Bone Marrow & Blood](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=1852470103)
- [Brain](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=345174398)
- [Heart](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=1240281363)
- [Intestine, Large](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=1687995716)
- [Kidney](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=1760639962)
- [Lung](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=925712902)
- [Lymph Nodes](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=272157091)
- [Skin](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=104836770)
- [Spleen](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=22580074)
- [Thymus](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=314238819)
- [Vasculature](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=1896956438)


## Data Format
---

Existing ontologies (Uberon, FMA, CL, HGNC, etc.) have thousands of terms and form a complex knowledge graph. They were designed for different purposes and frequently cover developmental and disease terms. For developing a reference atlas of the healthy human adult body within HuBMAP, we need a unified view of human anatomical structures (AS), cell types (CT), and biomarkers (B). In close collaboration with other consortia, we agreed to focus on part_of relationships so that the network graph can be simplified to a hierarchy. This makes it easier to develop user interfaces that enable investigators to quickly drill down, in an intuitive way, from whole-body, to organ, to organ parts, to cell types, and eventually to specific biomarkers assays associated with those cells. Plus, the ASCT+B tables capture the located_in relationships of CTs and AS and the characterizes relationships between Bs and CTs. The ASCT+B tables are not creating new ontologies. Rather, they help construct a uniform and simplified view of AS, CT, and Bs and their interlinkages relevant for the design of a healthy Human Reference Atlas with cross-walks to multiple existing ontologies that are revised and extended in the process.

*The template for the ASCT+B Tables can be found [here](https://docs.google.com/spreadsheets/d/1F7D0y7pNPVIR3W4LjjtIMGg7rKTOxwyjVKzS-iiffz4/edit#gid=2034682742).*

<br>

#### “About Table” Information (first 10 rows)

The first 10 rows describes the following content,

- Name of the organ
- Author information name and ORCID (lead author first, co-authors following) on row 3
- Reviewer name(s) on row 4
- Date Started
- Date Last Modified
- Version Number
- List of Major Publications
- Coverage of Table organ

<br>

#### Header Information (11th row)

The data is formatted in a specific way to keep it standardized across all organs and make it easier to convert the data in to a machine readable format. The 11th row is the most important row where each column has to have text in the following pattern(s) 
<div class="text-center bg-light py-3">
  <h6 class="m-0">ENTITY/NUMBER/DATA_TYPE</h6>
</div>

<br>

- **ENTITY** values: `AS`, `CT`, `BP`, `BG`, `REF` (required)
- **NUMBER** can be non-negative numbers starting from 1 (required)
- **DATA_TYPE** values: `ID`, `LABEL`, `DOI` (optional)

<br>

###### Note

- For the data to be visualized, the data **must** conform to this structure. 
- There should be only one item per cell. Multiple items in a single cell separated by commas or any delimiter will be considered and visualized as a single entity. 
- Headers must be on row 11. The positioning of the columns do not matter (i.e `AS/1/LABEL` does have to be beside `AS/1`. It can be anywhere on the table as long as the column header is on row 11).

<div class="text-center"> 
  <img src="assets/docs/data-format/table.png" class="intro-img p-2 w-100">
  <small>Screenshot of the ASCT+B Table Template</small>
</div>


## Visualization
---

This section goes over what the visualization comprises of, how it works and how the user the navigate through it.

<br>

##### Getting Started

1. Go to the ASCT+B Reporter via [this](https://ccf-asct-reporter.netlify.app/v2/) link.

2. Click on the **Go to Visualization** button and select the organ sheet that you would like to view.

<img src="assets/docs/visualization/gotovis.png" class="intro-img p-2 w-25">

<br>
<br>
<br>


The visualization in the ASCT+B Reporter consists of a tree structure that respresents the relationships between **Anatomical Structures** (AS) and its substructures (colored in red). This tree is clumped with a bimodal network that represents the relationships between these AS and their **Cell Types** (CT, colored in blue) and their **Biomarkers** (B, colored in green).

<div class="text-center"> 
  <img src="assets/docs/visualization/vis1.png" class="intro-img p-2 w-100">
  <small>ASCT+B Reporter Visualization</small>
</div>

<br>

#### Partonomy Tree

<img src="assets/docs/visualization/partonomy.png" class="intro-img p-2 w-25 ml-5" align="right">

The partonomy tree visualizes anatomical structures (AS) and substructures. They are color coded in red. It makes use of [Vega's Tree Layout](https://vega.github.io/vega/examples/tree-layout/) to visualize relationships between anatomical structures and its substructures. The tree consists for a root node called `Body`. This node is a pseudo node, and is added to keep the visualization error free. Since it is a tree structure, having multiple parents for a node violated the algorithm. Therefore, to prevent any errors why [comparing](https://github.com/hubmapconsortium/ccf-asct-reporter/wiki/Compare) or linking your own sheet, the Body node acts as a singular parent.

On hovering over any AS nodes which is not on the last layer (leaf nodes) will reveal a tooltip that will show the structure's ontology link. Please note that this part of the visualization is not interactive. This part of the visualization can also not be sorted.

<br>


##### Defining Uniqueness of Nodes

To create a error free visualization while also trying to capture the requirements of the data, the Reporter takes a few steps to define unique nodes. The algorithm uses a combination of,
1. name of the structure
2. ontology link of the structure
3. rdfs label of the structure
4. a custom comparator value that keeps tract of the current node's parent(s).

The comparator is needed because there are many instances where the node has the same name, ontology link and rdfs label, but have different parents. So if the comparator was not present, such nodes would get merged and would be show linked to the parent node that appears first in the visualization creating process. 

<br>

##### Peculiar Behavior

<img src="assets/docs/visualization/peculiar-table.png" class="intro-img p-2 w-25" align="right">

Sometimes, the anatomical structures count can be lesser than the **absolute** count. This is due to the fact that this algorithm is a tree, and having multiple parent nodes is not allowed. So such nodes are clubbed together, if they occur. For example consider a table like the one given on the right,

<br>

Below is how the table would be visualized as,

<img src="assets/docs/visualization/peculiar-vis.png" class="intro-img p-2 w-25">

<br>
<br>

Here, A3’s parent is A2 (in row 13), so even though there’s no structure after A2 in row 12, the A3 in row 2 will be added to A2. Which is why the number of connections are lesser as a lot of the nodes are getting matched together, giving a lower number. The reason it is this way is because the visualization is a *tree* and a node cannot have multiple parents. Therefore, the A2 in row 12 and A2 in row 13 cannot appear as 2 different nodes (unless they’re different with diff uberon or label) because then A3 would have 2 parents – which is not allowed by the visualization (Vega).

<br>

##### Last Layer of the Partonomy Tree

The nodes in the last layer of the partonomy tree are technically not a part of the tree. These nodes behave differently than all the other AS nodes. This is due to the fact that the bimodal network is overlapped with the last layer of the tree, so that this behavior can be moved forward to create the other layers of the bimodal network. The `x` and `y` coordinates are used to build the first level of the bimodal network, that is then placed on top of the layer layer of the partonomy tree. This is a perfect overlap because the coordinates for all the nodes are the same. By being placed in a custom built visualization, it follows the algorithm that makes it interactive. Hovering and clicking on these nodes will highlight the respective CT and B nodes that the node is connected to.

<br>

#### Bimodal Network

The bimodal network links the anatomical structures to the cell types, and then the cell types to the biomarkers. This section will be describing how that is done.

<br>

##### Cell Type Layer (CT nodes)

These nodes are colored in blue. They are built by using 2 configuration variables `bimodal_distance_x` (which is the horizontal distance between the last layer of the AS nodes and the CT nodes) and `bimodal_distance_y` (which is the vertical distance between each CT node). These both can be configured on the fly (please see [Graph Controls](https://github.com/hubmapconsortium/ccf-asct-reporter/wiki/Visualization/_edit#graph-controls)). Hovering and clicking on these nodes will highlight the respective AS and B nodes that the node is connected to. These connections are made by using the last layer of the anatomical structures from the main data. These nodes are case sensitive. Uniqueness of these nodes are defines by the combination of the name, ontology link and the rdfs label.

<br>

##### Biomarker Layer (B nodes)

These nodes are colored in green. They are built by using 2 configuration variables `bimodal_distance_x`(which is the horizontal distance between the CT nodes and the B nodes) and `bimodal_distance_y` (which is the vertical distance between each B node). These both can be configured on the fly (please see [Graph Controls](https://github.com/hubmapconsortium/ccf-asct-reporter/wiki/Visualization/_edit#graph-controls)). Hovering and clicking on these nodes will highlight the respective CT and B nodes that the node is connected to. These nodes are case sensitive. Uniqueness of these nodes are defines by the combination of the name, ontology link and the rdfs label.
