---
## Description:
Data of all node features of inventory is stored on two main tables - **node** and it's corresponing **man** table (listed below), which depends on feature's definition on [cat_feature_node](https://github.com/Giswater/giswater_dbmodel/wiki/cat_feature_node). Fields of **node** table are common for all types of nodes. In **man** table the specific information, related with the most common characteristics of the equipment is stored.<br>
Inserting, updating and deleting data using views (parent view - **ve_node** or child views defined on [cat_feature](https://github.com/Giswater/giswater_dbmodel/wiki/cat_feature)) automatically performs data procedures on the correct tables and captures default values.

## Node fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|node_id | character varying(16) | Id (automatically assigned on insert) | |
| code | character varying(30) | Element code from previous system | |
| elevation | numeric(12,4) | Elevation at which the element is located| |
|  depth | numeric(12,4) | Depth of the element | | |
|  nodecat_id | character varying(30) |  Id of node catalog, defined on [cat_node](https://github.com/Giswater/giswater_dbmodel/wiki/cat_node)| |,
|  epa_type | character varying(16) | Node type related to EPA classification, defined on [sys_feature_epa_type](https://github.com/Giswater/giswater_dbmodel/wiki/sys_feature_epa_type)  | | ,
|  sector_id | integer | Id of a hydraulic sector, defined on [sector](https://github.com/Giswater/giswater_dbmodel/wiki/sector) | |  
|  arc_id | character varying(16) | Id of arc with which element is related (In case of topologically disconected nodes)| | 
|  parent_id | character varying(16) | Id of another node with which element is related (In case of topologically disconected nodes)| | 
|  state | smallint | Main state of element, defined on [value_state](https://github.com/Giswater/giswater_dbmodel/wiki/value_state) | |  
|  state_type | smallint | Substate of element, defined on [value_state_type](https://github.com/Giswater/giswater_dbmodel/wiki/value_state_type)| |  
|  annotation | text | Description | |
|  observ | text | Description | |
|  comment | text | Description | |
|  dma_id | integer | Id of a district metering area, defined on [dma](https://github.com/Giswater/giswater_dbmodel/wiki/dma) | |
|  presszone_id | character varying(30) | Id of a pressure zone, defined on [presszone](https://github.com/Giswater/giswater_dbmodel/wiki/presszone) | | 
|  soilcat_id | character varying(30) | Soil on which the element is located, defined on [cat_soil](https://github.com/Giswater/giswater_dbmodel/wiki/cat_soil) | | 
|  function_type | character varying(50) | Function of the element, defined on [man_type_function](https://github.com/Giswater/giswater_dbmodel/wiki/man_type_function) | | 
|  category_type | character varying(50) | Function of the element, defined on [man_type_category](https://github.com/Giswater/giswater_dbmodel/wiki/man_type_category)| | 
|  fluid_type | character varying(50) | Function of the element, defined on [man_type_fluid](https://github.com/Giswater/giswater_dbmodel/wiki/man_type_fluid) | | 
|  location_type | character varying(50) |Function of the element, defined on [man_type_location](https://github.com/Giswater/giswater_dbmodel/wiki/man_type_location) | | 
|  workcat_id | character varying(255) | Work code related to construction of the element, defined on [cat_work](https://github.com/Giswater/giswater_dbmodel/wiki/cat_work)  | |
|  workcat_id_end | character varying(255) | Work code related to disassemble of the element, defined on [cat_work](https://github.com/Giswater/giswater_dbmodel/wiki/cat_work)| |
|  buildercat_id | character varying(30) | Constructor of element, defined on [cat_builder](https://github.com/Giswater/giswater_dbmodel/wiki/cat_builder) | | 
|  builtdate | date | Data of construction | |
|  enddate | date | Data of disassemble | |
|  ownercat_id | character varying(30) | Owner of the element, defined on [cat_owner](https://github.com/Giswater/giswater_dbmodel/wiki/cat_owner)  | | 
|  muni_id | integer | Municipality in which element is located, defined on [ext_municipality](https://github.com/Giswater/giswater_dbmodel/wiki/ext_municipality) | |
|  postcode | character varying(16) | Postcode of element's location | | 
|  streetaxis_id | character varying(16) | Street in which element is located, defined on [ext_streetaxis](https://github.com/Giswater/giswater_dbmodel/wiki/ext_streetaxis)| | 
|  postnumber | integer |  Post number of the element's location, defined on [ext_address](https://github.com/Giswater/giswater_dbmodel/wiki/ext_address)| |
|  postcomplement | character varying(100) | Additional number of the element's location | |  
|  streetaxis2_id | character varying(16) | Street in which element is located, defined on [ext_streetaxis](https://github.com/Giswater/giswater_dbmodel/wiki/ext_streetaxis) (used in to define location as from street to street| | 
|  postnumber2 | integer | Post number of the element's location, situated on the second street, defined on [ext_address](https://github.com/Giswater/giswater_dbmodel/wiki/ext_address) | |
|  postcomplement2 | character varying(100) | Additional number of the element's location, situated on the second street| |  
|  descript | character varying(254) | Description | |  
|  link | character varying(512) | Link | |
|  verified | character varying(30) | Level of data verification, defined on [edit_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/edit_typevalue) (value_verified) | | 
|  rotation | numeric(6,3) | Rotation of element's symbol | |
|  the_geom | geometry(Point,SRID) | Point geometry of element | |
|  undelete | boolean | If true, element can't be deleted | |
|  label_x | character varying(30) | Coordinate x of label location | |
|  label_y | character varying(30) | Coordinate y of label location| |
|  label_rotation | numeric(6,3) | Rotation of element's label | |
|  publish | boolean | If true, element is being published | |
|  inventory | boolean | If true, element is a part of company's inventory  | | 
|  hemisphere | double precision | Value that defined dual orientation symbology | |
|  expl_id | integer | Id of an exploitation, defined on [exploitation](https://github.com/Giswater/giswater_dbmodel/wiki/exploitation)| |  
|  num_value | numeric(12,3) | Additional numeric field | |
|  feature_type | character varying(16) | Type of feature (automatically assigned on insert)| |  
|  tstamp | timestamp without time zone | Date and time of data insert | |  
|  lastupdate | timestamp without time zone |Date and time of last data update| | 
|  lastupdate_user | character varying(50) | User that executed last update | | 
|  insert_user | character varying(50) | User that inserted data | |  
|  minsector_id | integer | Id of a minimum sector| |
|  dqa_id | integer |Id of a quality sector, defined on [dqa](https://github.com/Giswater/giswater_dbmodel/wiki/dqa) | |
|  staticpressure | numeric(12,3) | Static pressure| |
|  district_id | integer | District in which element is located, defined on [ext_district](https://github.com/Giswater/giswater_dbmodel/wiki/ext_district) | |
|  adate | text | Amortitation date| |
|  adescript | text |Amortitation descript| |
|  accessibility | smallint | Accessibility of an element| | 
|  om_state| text | | |
|  conserv_state| text | | |
|  access_type| text | | |
|  placement_type| text | | |
|  expl_id2| integer|Id of a second exploitation, defined on [exploitation](https://github.com/Giswater/giswater_dbmodel/wiki/exploitation) | |

## Man tables:

* [man_expansiontank](https://github.com/Giswater/giswater_dbmodel/wiki/man_expansiontank)
* [man_filter](https://github.com/Giswater/giswater_dbmodel/wiki/man_filter)
* [man_flexunion](https://github.com/Giswater/giswater_dbmodel/wiki/man_flexunion)
* [man_hydrant](https://github.com/Giswater/giswater_dbmodel/wiki/man_hydrant)
* [man_junction](https://github.com/Giswater/giswater_dbmodel/wiki/ws_man_junction)
* [man_manhole](https://github.com/Giswater/giswater_dbmodel/wiki/ws_man_manhole)
* [man_meter](https://github.com/Giswater/giswater_dbmodel/wiki/man_meter)
* [man_netelement](https://github.com/Giswater/giswater_dbmodel/wiki/ws_man_netelement)
* [man_netsamplepoint](https://github.com/Giswater/giswater_dbmodel/wiki/man_netsamplepoint)
* [man_netwjoin](https://github.com/Giswater/giswater_dbmodel/wiki/man_netwjoin)
* [man_pump](https://github.com/Giswater/giswater_dbmodel/wiki/man_pump)
* [man_reduction](https://github.com/Giswater/giswater_dbmodel/wiki/man_reduction)
* [man_register](https://github.com/Giswater/giswater_dbmodel/wiki/man_register)
* [man_source](https://github.com/Giswater/giswater_dbmodel/wiki/man_source)
* [man_tank](https://github.com/Giswater/giswater_dbmodel/wiki/man_tank)
* [man_valve](https://github.com/Giswater/giswater_dbmodel/wiki/ws_man_valve)
* [man_waterwell](https://github.com/Giswater/giswater_dbmodel/wiki/man_waterwell)
* [man_wtp](https://github.com/Giswater/giswater_dbmodel/wiki/man_wtp)

## Add table:
* [node_add](https://github.com/Giswater/giswater_dbmodel/wiki/ws_node_add)