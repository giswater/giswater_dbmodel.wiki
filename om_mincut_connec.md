---
## Description:
Table that stores information of mincut results related to connecs.

## Fields:

| Column name | Data type | Description | 
|:---:|:---:|:---:|
id | serial | Id| | |  
result_id | integer |Id of related mincut, defined on [om_mincut](https://github.com/Giswater/giswater_dbmodel/wiki/om_mincut) | | | 
connec_id | character varying(16) |  Id of connecs involved in the process| | |  
the_geom | geometry(Point,SRID) | Geometry of connecs involved in the process | | |
