---
## Description:
Table that stores information of mincut results related to arcs.

## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
id | serial | Id| | | 
result_id | integer |Id of related mincut, defined on [om_mincut](https://github.com/Giswater/giswater_dbmodel/wiki/om_mincut) | | | 
arc_id | character varying(16)| Id of arcs involved in the process | | |  
the_geom | geometry(LineString,SRIF) |Geometry of arcs involved in the process  | | | 