---
## Description:
Traceability table where information about arcs of executed or canceled psectors are stored. In the first rows you can find information from plan_psector_x_arc and after that an exact copy of the arc table. 

Features on that table no longer exists on inventroy tables.

## Node fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|id | serial4 | Id (automatically assigned on insert) | |
|psector_id | int4 | Id of psector | |
|psector_state | int2 | State of the element on the psector (0 or 1)| |
|doable | bool | Copy of the element's doable value from plan_psector_x_arc  | |
|addparam| json | Copy of the element's addparam value from plan_psector_x_arc | |
|audit_tstamp| timestamp |Date and time of audit data insert  | |
|audit_user| text| User that executed the action of change psector status | |
|action|varchar(16)| Establish if the psector was Executed or Canceled | |
|arc_id|varchar(16)| Id of arc | |
|code|varchar(30)| Internal code of a type | |
|node_1|varchar(16)| Id of arc's initial node | |	
|node_2|varchar(16)| Id of arc's final node | |	
|arccat_id|varchar(30)| Id of arccatalog, defined on [cat_arc](https://github.com/Giswater/giswater_dbmodel/wiki/cat_arc) | |
|epa_type | character varying(16) | Arc type related to EPA classification, defined on [sys_feature_epa_type](https://github.com/Giswater/giswater_dbmodel/wiki/sys_feature_epa_type) | | | |
|  sector_id | integer | Id of a hydraulic sector, defined on [sector](https://github.com/Giswater/giswater_dbmodel/wiki/sector) | |  
|  state | smallint | Main state of element, defined on [value_state](https://github.com/Giswater/giswater_dbmodel/wiki/value_state) | |  
|  state_type | smallint | Substate of element, defined on [value_state_type](https://github.com/Giswater/giswater_dbmodel/wiki/value_state_type)| |  
|  annotation | text | Description | |
|  observ | text | Description | |
|  comment | text | Description | |
|  custom_length | numeric(12,2) | Custom length of an arc| |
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
|  the_geom | geometry(LineString,SRID) | Line geometry of element | | | |
|  undelete | boolean | If true, element can't be deleted | |
|  label_x | character varying(30) | Coordinate x of label location | |
|  label_y | character varying(30) | Coordinate y of label location| |
|  label_rotation | numeric(6,3) | Rotation of element's label | |
|  publish | boolean | If true, element is being published | |
|  inventory | boolean | If true, element is a part of company's inventory  | | 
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
 | depth | numeric(12,3) |Depth of the element | | |
|  adate | text | Amortitation date| |
|  adescript | text |Amortitation descript| | 	
|  workcat_id_plan | text || | 	
  asset_id| character varying(50)| Id of a financial asset | |
|  pavcat_id| varchar(30) | Id of pavement catalog, defined on [cat_pavement](https://github.com/Giswater/giswater_dbmodel/wiki/cat_pavement)| |
|  node_type_1| character varying(30) | Node type 1| |
|  elevation1| numeric(12,4) | | |
|  depth1| numeric(12,4) | | |
|  staticpress1| numeric(12,4) |Static pressure 1 | |
|  nodetype_2| character varying(30) |Node type 2 | |
|  elevation2| numeric(12,4) | | |
|  depth2| numeric(12,4) | | |
|  staticpress2| numeric(12,4) | Static pressure 2| |
|  om_state| text | | |
|  conserv_state| text | | |
|  parent_id | varchar(16)| | |
|  expl_id2| integer|Id of a second exploitation, defined on [exploitation](https://github.com/Giswater/giswater_dbmodel/wiki/exploitation) | |