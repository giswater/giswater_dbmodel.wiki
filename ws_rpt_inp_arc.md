---
## Description:

## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
id |serial4 |Id|
|result_id| varchar(30)  |Id result||
arc_id| varchar(16) |Id of arc||
node_1 |varchar(16)|Id of arc's initial node||
|node_2| varchar(16)|Id of arc's final node||
|arc_type| varchar(30)|Id of arc type||
|arccat_id| varchar(30)|Id of arc catalog, defined on [cat_arc](https://github.com/Giswater/giswater_dbmodel/wiki/cat_arc)||
|epa_type| varchar(16)|Arc type related to EPA classification, defined on [sys_feature_epa_type](https://github.com/Giswater/giswater_dbmodel/wiki/sys_feature_epa_type)||
|sector_id| int4|Id of a hydraulic sector, defined on [sector](https://github.com/Giswater/giswater_dbmodel/wiki/sector)||
|state| int2|Main state of element, defined on [value_state](https://github.com/Giswater/giswater_dbmodel/wiki/value_state)||
|state_type| int2|Substate of element, defined on [value_state_type](https://github.com/Giswater/giswater_dbmodel/wiki/value_state_type)||
|annotation| varchar(254)|||
|diameter| numeric(12, 3)||| 
|roughness| numeric(12, 6)|||
|length| numeric(12, 3)||| 
|status| varchar(18)||| 
|the_geom| (linestring, 25831)||| 
|expl_id| int4|||
|flw_code| text||| 
|minorloss| numeric(12, 6)||| 
|addparam |text |||
|arcparent| varchar(16)||| 
|dma_id| int4|DMA Id|| 
|presszone_id| text|Presszone Id|| 
|dqa_id| int4|DQA Id|| 
|minsector_id| int4|Minsector Id|| 
|age| int4 |||
|culvert| character varying(10)  |||