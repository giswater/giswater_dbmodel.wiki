---
## Description:
Catalog of connec type features with its specific characteristics.

## Fields:

| Column name | Data type | Description | Example | 
|:---:|:---:|:---:|:---:|
| id | character varying(30) | Feature id, defined on [cat_feature](https://github.com/Giswater/giswater_dbmodel/wiki/cat_feature) | `FOUNTAIN`||
| type | character varying(30) | Feature name used by the system, non-customizable, defined on [sys_feature_cat ](https://github.com/Giswater/giswater_dbmodel/wiki/sys_feature_cat) |`FOUNTAIN` ||
| double_geom | json | Allows to control the double-geometry of connec elements. Double geometry is the possibility that an object has two geometries, in this case, node and polygon | ||
| epa_default| character varying(30)| Defines by default the EPA type element | `JUNCTION`||