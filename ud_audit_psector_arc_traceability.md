---
## Description:
Data of all node features of inventory is stored on two main tables - **node** and it's corresponing **man** table (listed below), which depends on feature's definition on [cat_feature_node](https://github.com/Giswater/giswater_dbmodel/wiki/cat_feature_node). Fields of **node** table are common for all types of nodes. In **man** table the specific information, related with the most common characteristics of the equipment is stored.<br>
Inserting, updating and deleting data using views (parent view - **ve_node** or child views defined on [cat_feature](https://github.com/Giswater/giswater_dbmodel/wiki/cat_feature)) automatically performs data procedures on the correct tables and captures default values.

## Node fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
|id | serial4 | Id (automatically assigned on insert) | |
|psector_id | int4 | Id of psector | |
|psector_state | int2 | State of psector | |
|doable | bool | If true, feature value enters into calculation of psector budget | |
|addparam| json | Additional parameters | |
|audit_tstamp| timestamp |Date and time of audit data insert  | |
|audit_user| text| | |
|action|varchar(16)| | |
|arc_id|varchar(16)| Id of arc | |
|code|varchar(30)| Internal code of a type | |
|node_1|varchar(16)| Id of arc's initial node | |	
|node_2|varchar(16)| Id of arc's final node | |		
|y1|numeric(12, 3)| Depth of the pipe exit from initial node | |
|y2|numeric(12, 3)| Depth of the pipe enter into final node | |	
|elev1|numeric(12, 3)| Elevation of the pipe exit from initial node | |		
|elev2|numeric(12, 3)| Elevation of the pipe exit from final node | |	
|custom_y1|numeric(12, 3)| Personalized depth of the pipe exit from initial node. Prevails in the calculation over value of y1 | |		
|custom_y2|numeric(12, 3)| Personalized depth of the pipe enter into final node. Prevails in the calculation over value of y2 | |
|custom_elev1|numeric(12, 3)| Personalized elevation of the pipe exit from initial node. Prevails in the calculation over value of elev1 | |
|custom_elev2|numeric(12, 3)| Personalized elevation of the pipe enter into final node. Prevails in the calculation over value of elev2 | |
|sys_elev1|numeric(12, 3)| System elevation of the pipe exit from initial node. Calculated automatically as (top_elev - y1) | |
|sys_elev2|numeric(12, 3)| System elevation of the pipe enter into final node. Calculated automatically as (top_elev - y2) | |
|arc_type|varchar(18)| Arc type, defined on [cat_feature_arc](https://github.com/Giswater/giswater_dbmodel/wiki/cat_feature_arc) | |	
|arccat_id|varchar(30)| Id of arccatalog, defined on [cat_arc](https://github.com/Giswater/giswater_dbmodel/wiki/cat_arc) | |		
|matcat_id|varchar(30)| Id of material, used in case when material is not specified on arc catalog, defined on [cat_mat_node](https://github.com/Giswater/giswater_dbmodel/wiki/cat_mat_node) | |	
|epa_type|varchar(16)| Arc type related to EPA classification, defined on [sys_feature_epa_type](https://github.com/Giswater/giswater_dbmodel/wiki/sys_feature_epa_type) | |
|sector_id|int4| Id of a hydraulic sector, defined on [sector](https://github.com/Giswater/giswater_dbmodel/wiki/sector) | |
|state|int2| Main state of element, defined on [value_state](https://github.com/Giswater/giswater_dbmodel/wiki/value_state) | |
|state_type|int2| Substate of element, defined on [value_state_type](https://github.com/Giswater/giswater_dbmodel/wiki/value_state_type) | |	
|annotation|text| Description | |
|observ |text| Description | |
|"comment"|text| Description | |
|sys_slope|numeric(12, 4)| System slope of arc. Calculated automatically | |
|inverted_slope|bool| If true, arc has an inverted slope | |
|custom_length |numeric(12, 2)| Custom length of an arc | |
|dma_id |int4| Id of a district management area, defined on [dma](https://github.com/Giswater/giswater_dbmodel/wiki/dma)| |
|soilcat_id  |varchar(16)| Soil on which the element is located, defined on [cat_soil](https://github.com/Giswater/giswater_dbmodel/wiki/cat_soil)| |
|function_type  |varchar(50)| Function of the element, defined on [man_type_function](https://github.com/Giswater/giswater_dbmodel/wiki/man_type_function)| |
|category_type |varchar(50)| Function of the element, defined on [man_type_category](https://github.com/Giswater/giswater_dbmodel/wiki/man_type_category) | |
|fluid_type|text| Function of the element, defined on [man_type_fluid](https://github.com/Giswater/giswater_dbmodel/wiki/man_type_fluid) | |
|location_type|varchar(50)| Function of the element, defined on [man_type_location](https://github.com/Giswater/giswater_dbmodel/wiki/man_type_location)| |	
|workcat_id |varchar(255)| Work code related to construction of the element, defined on [cat_work](https://github.com/Giswater/giswater_dbmodel/wiki/cat_work)| |	
|buildercat_id |varchar(30)| Constructor of element, defined on [cat_builder](https://github.com/Giswater/giswater_dbmodel/wiki/cat_builder) | |
|builtdate|date| Data of construction| |	
|enddate|date| Data of disassemble| |	
|enddate|date| Data of disassemble| |		
|ownercat_id|varchar(30)| Owner of the element, defined on [cat_owner](https://github.com/Giswater/giswater_dbmodel/wiki/cat_owner)| |	
|muni_id |int4 | Municipality in which element is located, defined on [ext_municipality](https://github.com/Giswater/giswater_dbmodel/wiki/ext_municipality)| |		
|postcode|varchar(16)| Postcode of element's location| |
|streetaxis_id |varchar(16)| Street in which element is located, defined on [ext_streetaxis](https://github.com/Giswater/giswater_dbmodel/wiki/ext_streetaxis)| |
|postnumber |int4 | Post number of the element's location, defined on [ext_address](https://github.com/Giswater/giswater_dbmodel/wiki/ext_address)| |	
|postcomplement |varchar(100)| Additional number of the element's location| |
|streetaxis2_id|varchar(16)| Street in which element is located, defined on [ext_streetaxis](https://github.com/Giswater/giswater_dbmodel/wiki/ext_streetaxis) (used in to define location as from street to street| |		
|postnumber2 |int4 | Post number of the element's location, situated on the second street, defined on [ext_address](https://github.com/Giswater/giswater_dbmodel/wiki/ext_address)| |
|postcomplement2 |varchar(100)| Additional number of the element's location, situated on the second street| |
|descript |text| Description| |	
|link |varchar(512)| Link| |		
|verified |varchar(20)| Level of data verification, define [edit_typevalue](https://github.com/Giswater/giswater_dbmodel/wiki/edit_typevalue) (value_verified)| |	
|the_geom |public.geometry(linestring, SRID_VALUE)| Geometry of element| |
|undelete |bool | If true, element can't be deleted| |
|label_x|varchar(30)|Coordinate x of label location | |	
|label_y|varchar(30)|Coordinate y of label location | |	
|label_rotation |numeric(6, 3)|Rotation of element's label | |
|publish |bool|If true, element is being published | |
|inventory |bool|If true, element is a part of company's inventory | |
|uncertain |bool|If true, element has data with little reliability | |	
|expl_id |int4 |Id of an exploitation, defined on [exploitation](https://github.com/Giswater/giswater_dbmodel/wiki/exploitation) | |		
|num_value|numeric(12, 3)|Additional numeric field | |	
|feature_type |varchar(16)|Type of feature (automatically assigned on insert) | |
|tstamp |timestamp |Date and time of data insert | |	
|lastupdate |timestamp |Date and time of last data update | |		
|lastupdate_user |varchar(50)|User that executed last update | |	
|insert_user |varchar(50)|User that inserted data | |	
|district_id |int4 |District in which element is located, defined on [ext_district](https://github.com/Giswater/giswater_dbmodel/wiki/ext_district) | |	
|workcat_id_plan |varchar(255)| | |	
|asset_id |varchar(50)|Id of a financial asset | |	
|pavcat_id |varchar(30)|Pavement catalog | |		
|drainzone_id |int4 |Id of drainzone | |	
|nodetype_1|varchar(30)|Node type 1 | |	
|node_sys_top_elev_1|numeric(12, 3)| | |	
|node_sys_elev_1 |numeric(12, 3)| | |	
|nodetype_2 |varchar(30)|Node type 2 | |	
|node_sys_top_elev_2|numeric(12, 3)|| |		
|node_sys_elev_2 |numeric(12, 3)|| |	
|parent_id |numeric(12, 3)|Id of parent| |		
|expl_id2 |int4 |Id of a second exploitation, defined on [exploitation](https://github.com/Giswater/giswater_dbmodel/wiki/exploitation)| |	